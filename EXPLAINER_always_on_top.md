# Explainer: Creating Always-On-Top Windows

## 1. Introduction & Abstract

Currently, web applications cannot create standalone, independent windows that stay above other desktop applications, often forcing developers to bundle dedicated desktop runtimes like Electron solely for this capability. While the `Document Picture-in-Picture API` does allow for always-on-top windows, they are strictly tied to the lifecycle of the initiating tab and close automatically if that tab navigates or closes. This explainer explores user benefits and web application requirements for always-on-top windows, proposing a simple enhancement to enable fully standalone, always-on-top utility windows.

---

## 2. Use Cases & User Motivation

There are several key productivity and utility use cases where users benefit from persistent, always-on-top windows:

* **Meeting Note-Taking & Reference Companions:** A persistent companion window opened by a dedicated note-taking web app to take notes alongside a separate meeting application (e.g., Google Meet, Zoom, Microsoft Teams) or presentation, ensuring the notepad stays visible above other active windows without getting lost when switching focus.
* **Developer Tools & Live Telemetry:** Live-reloading logs, debug dashboards, or performance monitors that developers want visible on-screen while coding inside an IDE or interacting with terminal sessions.
* **Persistent Utilities & Scratchpads:** Standalone calculators, timers, quick-translators, or reference widgets that users need pinned above other desktop apps.

### The User-Facing Problem with Opener-Coupled Windows

Existing web platform capabilities (such as Document Picture-in-Picture) require an always-on-top view to remain strictly bound to the lifecycle of the opener tab. In real-world workflows, this creates distinct user-facing friction:

1. **Inability to "Launch and Close" (The Hostage Opener Tab):**
   When launching a standalone companion window (such as a meeting note-taking companion or persistent scratchpad), users naturally want to close or navigate away from the launching tab or primary browser window to declutter their workspace, reduce visual distraction, and free system memory. With opener-bound windows, closing or navigating the opener tab immediately terminates the always-on-top window. This creates anxiety during critical workflows (e.g., inadvertently closing a companion notes window during a meeting by closing an unrelated browser tab) and forces users to keep a "dead" or unnecessary tab open simply to act as a lifecycle anchor.

2. **Tab Clutter & Hidden Resource Overhead:**
   Users are forced to keep tabs buried across windows solely to preserve the floating window. This not only clutters the tab strip, but also maintains unwanted background connections and heavyweight document memory overhead for the opener tab when the user only intended to run a lightweight companion.

3. **Mental Model Mismatch (Opener vs. Standalone Tool):**
   Users conceptualize a pinned utility as an independent desktop tool rather than a child view of a specific browser tab. Forcing a dual-entity relationship (controller tab + floating view) violates user expectations and complicates window management.

---

## 3. Proposed API

We propose adding `alwaysOnTop` to the `windowFeatures` parameter of `window.open()`, as well as introducing a corresponding read-only boolean `alwaysOnTopPopup` property directly onto the `Window` interface.

```javascript
// Proposed syntax using the traditional comma-separated string
const utilityWindow = window.open(
  'https://example.com/controls', 
  'Controls', 
  'width=300,height=200,alwaysOnTop=true'
);

// Read-only boolean property reflection
console.log(utilityWindow.alwaysOnTopPopup); // true (if successfully opened as always-on-top)
```

### Expected Behavior

* **Permission Requirement:** This capability is gated behind the `window-management` permission. If this permission has not been granted by the user, the `alwaysOnTop` request is silently ignored, and a standard popup window is created instead.
* If `true` and the required permission is granted, the OS-level window manager is instructed to keep this window pinned above other non-always-on-top windows.
* **Z-Ordering of Multiple Windows:** The relative z-ordering between multiple concurrent always-on-top windows is left to the User Agent or the underlying operating system. For example, UAs may order them based on which window was most recently focused.
* **Interaction with Fullscreen Windows & Virtual Desktops:** Whether an always-on-top window is ordered above OS-level fullscreen windows or moves across virtual desktops/spaces when content enters fullscreen (such as macOS Fullscreen Spaces) is left to the User Agent and underlying operating system window manager.
* **UA-Defined Limits:** To preserve usability, browsers (User Agents) may enforce implementation-specific limits. For example, UAs may restrict origins to a single active `alwaysOnTop` window at a time, or make it mutually exclusive with other types of Picture-in-Picture (PiP) windows. The UA may also restrict the size of the always-on-top window.
* **Popup Window Context Requirement:** The `alwaysOnTop` hint only applies when `window.open()` creates a new, standalone popup window context. If the call results in a new tab within an existing multi-tab browser window, or targets and navigates an existing window (e.g., via a named `target`), the `alwaysOnTop` request is silently ignored.
* **Minimize & Fullscreen:** If the User Agent or operating system exposes a minimize control and the user manually minimizes the window, it should obey. To preserve size-bounds and anti-spoofing guarantees (analogous to Document Picture-in-Picture), always-on-top popups cannot be maximized or enter fullscreen (including via `Element.requestFullscreen()`).
* The `window.alwaysOnTopPopup` property is read-only after creation and reflects whether the popup window is currently pinned above other windows (returning `true`) or running in standard/fallback mode (returning `false`). Note that this property is named `alwaysOnTopPopup` to distinguish always-on-top popups from other always-on-top windows such as Document Picture-in-Picture.

---

## 4. Feature & Permission Detection

Exposing the read-only `alwaysOnTopPopup` property on the `Window` interface addresses two critical detection challenges for developers:

1. **Feature Detection:** Developers can synchronously check for browser API support by verifying the existence of `'alwaysOnTopPopup' in Window.prototype`.
2. **State Verification:** A script running inside the new popup (or the opening application holding a reference to it) can confidently determine if the window was successfully opened with the always-on-top capability by checking the `window.alwaysOnTopPopup` boolean.

```javascript
async function openUtilityWindow() {
  let canUseAlwaysOnTop = false;

  // 1. Feature Detection
  if ('alwaysOnTopPopup' in Window.prototype) {
    // 2. Permission Detection & Request
    try {
      let permissionStatus = await navigator.permissions.query({ name: 'window-management' });

      if (permissionStatus.state === 'prompt') {
        // Explicitly request the permission (requires user gesture)
        await window.getScreenDetails();
        permissionStatus = await navigator.permissions.query({ name: 'window-management' });
      }

      canUseAlwaysOnTop = permissionStatus.state === 'granted';
    } catch (e) {
      // Keep false if query or prompt is not supported/denied
    }
  }

  if (canUseAlwaysOnTop) {
    // Open as an always-on-top window
    const win = window.open('/tool', 'Tool', 'width=300,height=200,alwaysOnTop=true');
    console.log("Is always-on-top:", win.alwaysOnTopPopup); // true
    return;
  }

  // Fallback 1: Document Picture-in-Picture
  if ('documentPictureInPicture' in window) {
    const pipWin = await documentPictureInPicture.requestWindow({
      width: 300,
      height: 200,
    });
    // Load content into the PiP window (e.g., via iframe)
    const iframe = pipWin.document.createElement('iframe');
    iframe.src = '/tool';
    iframe.style.width = '100%';
    iframe.style.height = '100%';
    iframe.style.border = 'none';
    pipWin.document.body.appendChild(iframe);
    return;
  }

  // Fallback 2: Standard Window
  const win = window.open('/tool', 'Tool', 'width=300,height=200');
  console.log("Is always-on-top:", Boolean(win?.alwaysOnTopPopup)); // false
}
```

---

## 5. Security & Privacy Considerations

Because an "always on top" window can be abused for disruptive purposes (e.g., spoofing system UI, creating un-dismissible advertisements, phishing, or screen obscuration), strict mitigations are required:

* **Dual Gating (Permission + Popup Blocker / User Activation):**
  * **Permission Gating:** The `alwaysOnTop` capability is gated behind the `window-management` permission. If this permission is not granted, `window.open(..., 'alwaysOnTop=true')` degrades gracefully to a regular popup window without always-on-top elevation.
  * **Transient User Activation & Popup Policy:** Opening an always-on-top window requires transient user activation (e.g., a direct user gesture) and adheres to standard browser "Popups and Redirects" enforcement (`chrome://settings/content/popups`).
  * Note: User Agents may respect user or enterprise settings (e.g., `chrome://settings/content/popups`) that waive transient user activation requirements for `window.open()`, whether or not the window will be always-on-top, as the `window-management` permission requirement still gates always-on-top elevation.
  * Requiring both the requestable `window-management` permission and explicit user activation constitutes a very high bar that prevents untrusted or malicious sites from spamming pinned windows.
* **Concurrency, Size & Fullscreen Limits:** To prevent screen exhaustion, obscuration of critical OS interface elements, or coordinated multi-window spoofing, User Agents may enforce strict limits on the number and dimensions of active always-on-top windows. For example, a UA may restrict each origin to a single active `alwaysOnTop` window at a time, make always-on-top popups mutually exclusive with Document or Video Picture-in-Picture windows, and clamp minimum and maximum window dimensions to a safe fraction of the available display work area. For the same reasons, always-on-top popups are disallowed from maximizing or entering fullscreen (including via `Element.requestFullscreen()`, where `Document.fullscreenEnabled` returns `false`), analogous to Document Picture-in-Picture.
* **Move & Resize Restrictions:** To prevent abuse scenarios like a window programmatically tracking the cursor or expanding to obscure critical OS interface elements, synchronous APIs that manipulate window bounds (`moveTo`, `moveBy`, `resizeTo`, `resizeBy`) are subject to strict UA restrictions and transient user activation checks, analogous to the [mitigations applied to Document Picture-in-Picture windows](https://wicg.github.io/document-picture-in-picture/#spoofing).
* **Explicit User Affordance & Easy Dismissal:** The browser and operating system window frames must provide clear, un-spoofable user controls (such as an origin indicator and close button) to dismiss the window at any time. In standard web contexts, always-on-top windows cannot be unframed; capabilities for unframed windows (such as in Isolated Web Apps) apply only to higher-trust isolated contexts with distinct security models.
* **Cross-Origin Content & Navigation:** Showing cross-origin content in an always-on-top popup (either by passing a cross-origin URL to `window.open()` or via subsequent navigation inside the popup) is supported, consistent with regular `window.open()` popups and multi-screen window placement. This enables legitimate workflows such as opening a companion tool hosted on a related origin, completing SSO/OAuth sign-in redirects, or following links inside a standalone window. To mitigate abuse by malicious scripts:
  * **Third-party iframes** are blocked by default via the `window-management` Permissions Policy unless the embedding first-party document explicitly delegates `allow="window-management"`.
  * **Malicious or compromised scripts executing in a granted first-party origin** operate within the same trust boundary as any other capability granted to that origin (including multi-screen `window.open()`), and still require transient user activation to open a popup.
  * **Non-spoofable origin chrome & isolation:** The popup always displays non-spoofable browser chrome showing the active document's origin (updated on every navigation), and standard cross-origin isolation applies (the loaded third-party document does not inherit the opener's `window-management` permission or script access).
  * **Persistent window-level safeguards:** All floating-window restrictions (clamped size bounds, `moveTo`/`moveBy` disabled, `resizeTo`/`resizeBy` gated on transient user activation, fullscreen and maximize disabled, occlusion and clickjacking protections, and an always-visible close control) remain bound to the popup window across navigations, including cross-origin navigations. User Agents may also allow users to un-pin the window or choose to decline or drop always-on-top elevation.

---

## 6. Alternatives Considered

### Document Picture-in-Picture API

The [Document Picture-in-Picture API](https://wicg.github.io/document-picture-in-picture/) enables web developers to open an always-on-top window populated with arbitrary HTML content. While valuable for background media presentation, it is not well-suited for standalone always-on-top utilities for several reasons:

1. **Strict Lifecycle Coupling ("Close-on-Destroy"):**
   Document PiP windows are inherently tied to the lifecycle of the opener page. If the user closes the opener tab, navigates to another page (particularly tough for multi-page applications), or closes the primary browser window, the PiP window is destroyed immediately. This makes it impossible to implement workflows where a user launches a utility window and then closes the initiating browser tab to save resources or declutter.
2. **Mental Model & Opener UX Failure:**
   Document PiP requires the user to mentally manage two separate entities: the opener tab ("controller") and the PiP window ("view"). For applications that function as standalone tools or meeting note-taking companions, users expect the window to behave as an independent entity rather than a tethered child view.
3. **Semantic & Architectural Alignment:**
   Document PiP was intentionally specified for transient, secondary views of an active tab while that tab is backgrounded. Stretching PiP to emulate standalone, persistent applications violates its intended design model and adds architectural complexity for both developers and User Agents.

### Native Packaging (Electron / NW.js)

Currently, web developers building tools requiring persistent always-on-top capabilities (such as companion note-taking apps, trading dashboards, or screen annotation widgets) are forced to wrap their applications in desktop runtimes like Electron just to access APIs like `BrowserWindow.setAlwaysOnTop()`. Providing this capability natively on the web platform bridges a critical capabilities gap, eliminating the need to bundle dedicated native runtime binaries.

### A Narrower, Always-On-Top-Specific Permission

We considered introducing a dedicated, narrower permission solely for opening always-on-top popups, rather than reusing the existing `window-management` permission (which also gates `window.getScreenDetails()`). While a narrower permission would avoid granting access to multi-screen metadata for apps that only want a floating popup, we chose to reuse `window-management` for several reasons:

1. **Avoiding Permission Proliferation & Prompt Fatigue:**
   The `window-management` permission was intentionally broadened (and renamed from `window-placement`) to serve as a single, user-understandable umbrella for advanced desktop windowing capabilities beyond standard browser defaults, including multi-screen `window.open()`, `requestFullscreen({screen})`, and [Additional Windowing Controls](EXPLAINER_additional_windowing_controls.md) (`window.minimize()`, `maximize()`, `setResizable()`, etc.). Splitting every windowing feature into its own bespoke permission creates prompts that users struggle to distinguish and forces multi-window applications (e.g., conferencing or productivity suites that both position windows and open floating companions) to stack multiple sequential prompts.
2. **Matching User Mental Models:**
   From an end-user perspective, granting a trusted web app permission to "manage windows on your desktop" aligns naturally with allowing it to pin a standalone companion window above other windows.
3. **Security & Privacy Balance:**
   Because standalone always-on-top popups outlive their opener tab and navigate independently, gating them on an explicit, revocable per-origin permission (never auto-granted to drive-by sites, and silently falling back to a regular popup when ungranted) is a key security requirement. While reusing `window-management` means an origin granted permission for always-on-top popups is also permitted to call `window.getScreenDetails()`, users only grant this permission to sites they already trust to manage desktop windows (and `alwaysOnTop=true` itself does not expose screen metadata), making bundling under `window-management` a better overall tradeoff than fragmenting windowing permissions.

### Browser-UI "Keep-on-Top" Control (Without a Web API)

We also considered relying solely on a user-driven browser-chrome control (such as a "keep on top" pin button in a popup’s title bar or window menu) instead of adding an API surface to `window.open()`. While user-level pin/un-pin controls are useful and complementary, a browser-UI-only approach does not meet the needs of these workflows:

1. **Discoverability & Workflow Friction:**
   In target workflows (such as clicking "Pop out meeting notes" or launching a floating timer), users expect a single in-app action to open the companion window already pinned, analogous to how sites invoke Fullscreen or Document Picture-in-Picture on a user gesture even though browsers also provide manual window controls. Requiring users to open a normal popup and then locate and click a browser-chrome pin control every time creates substantial friction and low discoverability.
2. **Feature Detection & Graceful Fallback:**
   Without an API (`window.open(..., '', 'alwaysOnTop=true')` and `window.alwaysOnTopPopup`), applications cannot feature-detect support, tailor their companion window UI accordingly, or fall back cleanly (for example, to Document Picture-in-Picture) when always-on-top is unavailable or unpermitted.
3. **Security-Hardened Chrome from Creation:**
   Always-on-top windows require specialized anti-spoofing and clickjacking protections (such as always-visible origin chrome, size bounds clamping, move/resize restrictions, and occlusion protections). Creating the popup explicitly in floating mode ensures those invariants are established cleanly at window creation rather than transitioning arbitrary tabbed browser windows in and out of always-on-top state.

Nothing in this proposal prevents User Agents from also exposing browser-chrome controls, for instance allowing a user to un-pin an always-on-top popup without closing it, or to manually pin other windows.

---

## 7. Accessibility Considerations

Because always-on-top popup windows remain elevated above other browser and operating system windows, they introduce distinct accessibility considerations beyond regular popups and multi-screen window placement:

* **Occlusion of Content & Assistive Technology UI:** A floating window can obscure underlying page content, visible focus indicators, live captions, or assistive technology overlays (such as screen magnifiers or on-screen keyboards), particularly on smaller displays or at high zoom levels. User Agents should clamp always-on-top window dimensions to a safe fraction of the work area, avoid allowing always-on-top popups to cover critical browser or OS accessibility surfaces (where supported by the platform window manager), and retain discretion to decline or disable always-on-top elevation based on user or platform accessibility settings.
* **Keyboard Navigation & Focus Management:** Always-on-top popups must not create keyboard traps or repeatedly steal focus from the user's active window. Users must be able to reach, activate, and dismiss the window and its browser chrome (including origin/site information, close, move, resize, and any UA-provided minimize or un-pin controls) using keyboard-only navigation and standard OS window-switching shortcuts. When an always-on-top popup closes, focus should return predictably without stranding keyboard or screen reader users.
* **Screen Readers & Assistive Technology Exposure:** User Agents should expose an always-on-top popup to platform accessibility APIs as a distinct top-level window with an appropriate accessible name and visible origin (and communicate its pinned/always-on-top window state where supported by the platform). Because the window is independent of its opener tab's lifecycle, assistive technology users benefit from clear window titles and framing that distinguish the companion window from an in-page modal or opener-bound PiP view.
* **Zoom, Text Scaling, Reflow & Contrast:** Always-on-top popups should respect user text scaling, page zoom, forced colors, and high-contrast modes, and browser window chrome should maintain sufficient color contrast. Because floating windows have constrained maximum dimensions and cannot programmatically resize without user activation or enter fullscreen, web authors should design compact, responsive layouts that reflow cleanly at high zoom without clipping controls or requiring horizontal scrolling.
* **Cognitive Load, Distraction & User Control:** Persistent floating UI can distract or overwhelm users with attention or cognitive disabilities. Gating always-on-top elevation on transient user activation and an explicit, revocable `window-management` permission ensures floating windows do not appear unexpectedly. Providing an obvious, always-accessible close control (and UA-provided controls to minimize or un-pin the window, or a setting to disable always-on-top elevation globally) keeps the user in control of their workspace.
