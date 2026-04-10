# EmpathAR × ARTEX — Porting Assessment

> Prepared for Monday's call with Bruno.
> Goal: port the full EmpathAR experience 1:1 into ARTEX as a native interactive artwork.
> Do not start building until open questions below are resolved.

---

## System by System Breakdown

### 1. Landing Screen

**What it does:** Full-screen title/feature panel with an animated battery canvas and a single "[ Initialize Scan ]" CTA button.

**How it's implemented:** Static HTML + inline CSS, with a self-contained canvas animation (IIFE, ~90 lines) that runs a charging cycle loop via `requestAnimationFrame`. No libraries — pure Canvas 2D.

**Dependencies:** Canvas 2D API, `requestAnimationFrame`, Google Fonts (Orbitron + Space Mono) loaded from CDN via `<link>`.

**Porting concerns:**
- Google Fonts CDN hit at load time — needs to be self-hosted or substituted if ARTEX sandbox blocks external `<link>` resources.
- The battery animation is entirely self-contained and straightforward to lift as-is.
- The HTML structure (`.sys-bar`, `.feat-row`, `.bracketed` CSS class) uses custom `background` gradient tricks for corner brackets — no library required, but the rendering depends on CSS `::before` pseudo-elements, which require a standard DOM.

**Complexity: LOW**

---

### 2. Camera Initialization

**What it does:** Requests the rear camera via `getUserMedia`, locks focus if the device supports it, and pipes the stream into a full-viewport `<video>` element.

**How it's implemented:** Standard Web API. `getUserMedia` with `{ facingMode: 'environment', width: 1280, height: 720 }`. Manual focus lock via `applyConstraints({ advanced: [{ focusMode: 'manual' }] })` — silently skipped if unsupported.

**Dependencies:** `navigator.mediaDevices.getUserMedia`, `MediaStreamTrack.applyConstraints` (optional), `DeviceOrientationEvent.requestPermission` (iOS only, optional).

**Porting concerns:**
- ARTEX must allow `getUserMedia` — this is a hard requirement. Some sandboxed/iframe environments block it entirely.
- `autostart=1` query param support in the current build allows bypassing the landing screen — useful for installation mode if ARTEX can pass URL params.
- `playsinline` attribute on the `<video>` tag is critical for iOS not to go fullscreen.

**Complexity: LOW** (assuming ARTEX grants camera access)

---

### 3. MediaPipe — Pose + Face Landmarker

**What it does:** Loads `PoseLandmarker` (33 keypoints, up to 3 people) and `FaceLandmarker` (468 landmarks + 52 blendshapes, up to 3 faces) and runs both on every video frame.

**How it's implemented:** ES module import from `/vendor/vision_bundle.mjs` (136KB, self-hosted). WASM runtime loaded from `/models/wasm/`. Models from `/models/pose_landmarker_lite.task` and `/models/face_landmarker.task`. Pose loads synchronously (blocks detection start), Face loads async (graceful degradation if fails).

**Dependencies:** `FilesetResolver`, `PoseLandmarker`, `FaceLandmarker` from MediaPipe Vision Tasks. WASM support required. GPU delegation attempted (`delegate: 'GPU'`), falls back to CPU.

**Porting concerns:**
- ARTEX must support ES module `import` syntax (`type="module"` script) — this is the most critical unknown.
- WASM must be executable in the ARTEX environment. Some sandboxes block WASM.
- All model files (~10–20MB) need to be hosted somewhere ARTEX can reach — either bundled with the artwork or served from empathar.com.
- `delegate: 'GPU'` uses WebGL under the hood. If ARTEX uses an existing WebGL context, there could be context conflicts.
- Face landmarker is optional (graceful fallback to pose-only), which helps resilience.

**Complexity: HIGH**

---

### 4. Signal Computation

**What it does:** Computes posture score (wrist openness, head lift, shoulder tension), face score (blendshape smile/frown with geometric fallback), and movement score (7-joint velocity average). Combines into a Social Battery value (0–1) via a weighted formula with behavioral triggers (clap, sustained frown, yawn, head prop).

**How it's implemented:** Pure JavaScript math — no external dependencies. All functions (`computePostureScore`, `computeFaceScore`, `computeMovementScore`) are self-contained and only operate on the landmark arrays returned by MediaPipe. Battery smoothing uses asymmetric EMA (α=0.04 charge, α=0.05 drain).

**Dependencies:** None beyond MediaPipe landmark output.

**Porting concerns:**
- Zero DOM dependencies. This is the most portable piece of the entire codebase — it's just functions that take arrays and return numbers.
- The clap detection has a leftover `console.log('[clap] TRIGGERED!')` — minor cleanup needed before any demo.
- Behavioral trigger timers (`frownStart`, `yawnStart`, `clapTimes`) use `performance.now()` timestamps — should work in any standard browser context.

**Complexity: LOW**

---

### 5. Person Tracking & Identity

**What it does:** Matches newly detected poses across frames using a two-pass system: primary match by shirt color (RGB distance < 110), fallback by centroid position (< 500px). Assigns persistent IDs and maintains per-person state objects.

**How it's implemented:** Pure JS. Torso color is sampled by drawing a region of the `<video>` element to a hidden 8×8 `<canvas>` and calling `getImageData`. Color signature drifts slowly via EMA (α=0.08) to handle lighting shifts.

**Dependencies:** Canvas 2D `getImageData`, access to the `<video>` element's pixel data (`cam.videoWidth`, `cam.videoHeight`).

**Porting concerns:**
- `getImageData` requires the canvas and video to be same-origin or CORS-unblocked. In ARTEX, if the video element isn't directly accessible as a DOM node, this could break.
- The color sampling canvas (`colorCanvas`) is a hidden off-screen element created in the DOM — needs standard DOM availability.
- If ARTEX renders video differently (e.g., as a WebGL texture instead of a `<video>` element), `drawImage(cam, ...)` won't work.

**Complexity: MEDIUM**

---

### 6. Canvas 2D Drawing Overlay

**What it does:** Renders per-person AR overlays on every frame: focus brackets (corner L-shapes with sine pulse), aura rings (ellipse + radial gradient), floating battery indicator (pill label + shell + animated fill), face signal callouts (SMILE/FROWN/TALKING with leader lines), and optional skeleton.

**How it's implemented:** All Canvas 2D API (`strokeStyle`, `fillStyle`, `shadowBlur`, `globalAlpha`, `ctx.roundRect`, `ctx.ellipse`, `createRadialGradient`, `createLinearGradient`, `setLineDash`). A full-viewport `<canvas id="overlay">` sits at z-index 1 above the video at z-index 0.

**Dependencies:** Canvas 2D API. Uses `ctx.roundRect` (requires Chrome 99+/Safari 15.4+ — no polyfill in current build). Video coordinate mapping via `getVideoMapping()` handles `object-fit: cover` offset math.

**Porting concerns:**
- If ARTEX has its own canvas or compositing system, the z-index layering (video → canvas overlay → HUD DOM) may need to be rebuilt.
- `ctx.roundRect` is relatively modern — confirm ARTEX's rendering environment supports it.
- Landmark-to-canvas coordinate conversion (`lmToCanvas`) assumes a specific relationship between video intrinsic size and canvas size. If ARTEX controls canvas sizing differently, this mapping breaks.
- The drawing code is tightly coupled to the detection loop structure (`detect()`) — porting is "all or nothing" for this layer.

**Complexity: HIGH**

---

### 7. HUD — Legend, Toasts, Drawer, Skeleton Toggle

**What it does:**
- **Legend panel:** Five battery state rows (Energized → Needs Space) with colors, labels, and action prompts. Collapses on mobile.
- **Toast notifications:** Slide-in bubbles (bottom-right) with swipe-to-dismiss, auto-dismiss timer, and per-person labels.
- **Side drawer:** Persistent notification history, slides in from right, dark overlay backdrop.
- **Skeleton toggle:** Debug button to show/hide pose skeleton.

**How it's implemented:** Standard DOM — `createElement`, `classList`, CSS transitions (`transform: translateX`, `opacity`). Toast swipe uses `touchstart/move/end` with passive listeners. All positioned via `position: fixed`.

**Dependencies:** DOM APIs, CSS transitions. No JS libraries.

**Porting concerns:**
- All four HUD components are fully DOM-dependent (`position: fixed`, z-index stacking). If ARTEX renders into an `<iframe>` or a shadow DOM, fixed positioning may be scoped to the iframe viewport rather than the full screen.
- If ARTEX is kiosk/installation mode (no touch input), the swipe-to-dismiss gesture is irrelevant — the auto-dismiss timer handles it anyway.
- The drawer and toast container assume a standard browser viewport and event model.

**Complexity: MEDIUM** (low if ARTEX is a full-page browser context, high if iframe/sandboxed DOM)

---

### 8. About & Roadmap Pages

**What it does:** Two static informational pages (`about.html`, `roadmap.html`) accessible via nav links on the landing screen.

**How it's implemented:** Static HTML + inline CSS. No JavaScript.

**Porting concerns:**
- ARTEX likely won't support multi-page navigation. These should be treated as out-of-scope for the ported installation — or converted to modals/drawers within the single-page experience.

**Complexity: LOW** (likely N/A for installation context)

---

## Full Dependency List

### External Libraries

| Library | Version | How Used | Currently Loaded |
|---|---|---|---|
| `@mediapipe/tasks-vision` | ^0.10.14 | Pose + face detection | Self-hosted `/vendor/vision_bundle.mjs` |
| WASM runtime | (bundled with tasks-vision) | MediaPipe execution | Self-hosted `/models/wasm/` |
| Orbitron (font) | n/a | Display/title text | Google Fonts CDN |
| Space Mono (font) | n/a | Monospace UI labels | Google Fonts CDN |
| `three.min.js` | unknown | Present in repo but **not actively used** | Local file |

### Browser APIs Required

| API | Required? | Notes |
|---|---|---|
| `navigator.mediaDevices.getUserMedia` | **Hard requirement** | Camera stream |
| Canvas 2D Context (`getContext('2d')`) | **Hard requirement** | All AR drawing |
| `ctx.roundRect` | **Hard requirement** | Chrome 99+ / Safari 15.4+ |
| `ctx.ellipse` | **Hard requirement** | Aura rings |
| `ctx.createRadialGradient` | Hard requirement | Aura fill |
| `requestAnimationFrame` | Hard requirement | Detection + render loop |
| `getImageData` | Hard requirement | Torso color sampling |
| `drawImage` (video source) | Hard requirement | Color sampling + lighting compensation |
| WebAssembly | Hard requirement | MediaPipe WASM runtime |
| ES Modules (`import`) | Hard requirement | `vision_bundle.mjs` |
| CSS `backdrop-filter: blur` | Soft | HUD panels — degrades gracefully |
| `DeviceOrientationEvent.requestPermission` | Optional | iOS only, silently skipped |
| `MediaStreamTrack.applyConstraints` | Optional | Focus lock, silently skipped |
| `performance.now` | Hard requirement | Frame timestamps for MediaPipe |
| Touch events (`touchstart/move/end`) | Optional | Swipe-to-dismiss toasts |

### Model Files

| File | Size (approx) | Purpose |
|---|---|---|
| `/models/pose_landmarker_lite.task` | ~4MB | 33-keypoint pose detection |
| `/models/face_landmarker.task` | ~3MB | 468-landmark face + 52 blendshapes |
| `/models/wasm/*.wasm` | ~8MB | MediaPipe WASM runtime |
| `/vendor/vision_bundle.mjs` | 136KB | MediaPipe JS module |

---

## Biggest Risks

### Risk 1 — ES Module + WASM execution in ARTEX sandbox

**What breaks:** The entire MediaPipe stack. The app's script tag reads:
```html
<script type="module">
  import { PoseLandmarker, FaceLandmarker, FilesetResolver }
    from '/vendor/vision_bundle.mjs';
```
This is a top-level ES module `import`. If ARTEX injects artwork JS into a non-module context — e.g., concatenating scripts, wrapping in an eval, or using a `<script>` tag without `type="module"` — the `import` statement throws a syntax error immediately and nothing else runs. There's no graceful fallback: the page loads, the landing screen renders, and clicking Initialize Scan does nothing.

The second half of this risk is WASM. MediaPipe's runtime is compiled WebAssembly. Browsers require `Content-Security-Policy: script-src 'wasm-unsafe-eval'` (or the older `'unsafe-eval'`) to execute WASM. If ARTEX sets a restrictive CSP — which is common in sandboxed platforms — the WASM module will fail to instantiate with a console error like `"WebAssembly.instantiate() not allowed by CSP"`. Again, silent failure from the user's perspective.

**Why it's the biggest risk:** Everything downstream — pose detection, face detection, signal computation, AR overlays, battery scores, HUD — depends on MediaPipe running. If this doesn't work, the ported piece is a landing screen with a broken button.

**What we need to know:** Does ARTEX use `type="module"` for artwork scripts? Does their CSP include `wasm-unsafe-eval`?

**Mitigation path if ES modules are blocked:** Bundle the entire app with `esbuild` to produce a single IIFE or CommonJS file. The `import` statement gets compiled away. Adds ~1 day of build setup work. MediaPipe's `vision_bundle.mjs` would need to be included as a dependency in the bundle entry point.

**Mitigation path if WASM is blocked:** There is no pure-JS fallback for MediaPipe's WASM runtime. We would need to switch to a different pose detection library entirely (e.g., TensorFlow.js PoseNet, which has a JS-only mode). That's a significant rewrite of the detection layer — weeks, not days.

---

### Risk 2 — Model file hosting and the ~15MB asset problem

**What breaks:** Model loading at runtime. After MediaPipe initializes, it fetches the model files via these calls:
```js
const vision = await FilesetResolver.forVisionTasks('/models/wasm');

poseLandmarker = await PoseLandmarker.createFromOptions(vision, {
  baseOptions: { modelAssetPath: '/models/pose_landmarker_lite.task' },
});

FaceLandmarker.createFromOptions(vision, {
  baseOptions: { modelAssetPath: '/models/face_landmarker.task' },
});
```
These are relative URLs. They resolve against whatever domain is serving the page. In ARTEX, the serving origin is almost certainly not `empathar.com` — it's probably something like `artex.io/artwork/abc123`. That means `/models/wasm` and `/models/pose_landmarker_lite.task` resolve to paths on ARTEX's own servers, where those files don't exist. The fetch returns 404, MediaPipe throws, and detection never starts.

**Total asset weight:** ~15MB
- `/models/wasm/` (WASM runtime) — ~8MB across several `.wasm` files
- `/models/pose_landmarker_lite.task` — ~4MB
- `/models/face_landmarker.task` — ~3MB

This isn't just a URL problem — it's a question of whether ARTEX can even host binary files of this size alongside an artwork.

**Mitigation option A — Absolute URLs pointing to `empathar.com`:**
Update paths to `https://empathar.com/models/...`. This works as long as: (1) the venue has internet access, (2) empathar.com is reachable, (3) CORS headers on `empathar.com` include `Access-Control-Allow-Origin: *`. This is the lowest-effort fix but creates a dependency on live internet at the event — a known risk (we flagged this in Step 2 for CODAME; same risk applies here).

**Mitigation option B — Bundle models into the ARTEX asset package:**
If ARTEX lets us upload arbitrary binary files alongside JS, we keep relative paths and upload models as part of the artwork package. Need to confirm with Bruno: does ARTEX have a 15MB+ asset size limit? Can we upload `.wasm` and `.task` binary files, or only JS/CSS/images?

**Mitigation option C — Base64 inline (last resort):**
Encode model files as base64 data URIs embedded in the JS. Eliminates all network fetches. Downside: the JS bundle becomes ~20MB, initial parse time is very slow, and some environments have JS string size limits. Not recommended unless options A and B both fail.

---

### Risk 3 — Camera access, video element ownership, and pixel sampling

**What breaks:** Two separate subsystems fail if ARTEX doesn't give us direct ownership of the `<video>` element.

**Part A — getUserMedia permissions.** Camera access requires a secure context (HTTPS or `localhost`) and a user permission grant. If ARTEX renders the artwork in an `<iframe>`, the iframe must explicitly have `allow="camera"` in its HTML attributes — a parent-level setting that ARTEX controls, not us. Without it, `getUserMedia` throws `NotAllowedError` regardless of whether the user accepts the browser permission dialog.

**Part B — Pixel sampling for person tracking.** The person identity system works by sampling the torso region of the camera image on every frame:
```js
colorCtx.drawImage(cam, sx, sy, sw2, sh2, 0, 0, 8, 8);
const d = colorCtx.getImageData(0, 0, 8, 8).data;
```
`cam` is the `<video>` DOM element. `drawImage` from a video element to a canvas is only allowed when the video's source (the MediaStream) is same-origin or has explicit CORS permission. More critically: if ARTEX gives us access to the camera stream via a different mechanism (e.g., as a WebGL texture, or as a MediaStream that it owns and passes to us rather than one we created), `drawImage(cam, ...)` may fail with a security error even if detection works fine.

**What breaks if pixel sampling fails:** Person identity matching falls back to position-only (Pass 2 of the matching algorithm). That still works for single-person sessions, but for multi-person tracking — which is the primary use case for an installation — people will lose their identity labels every time they move significantly, and battery scores will reset. The experience still runs, but the "P1 / P2 / P3" persistent identity across the session is gone.

**Mitigation:** Ask Bruno whether we call `getUserMedia` ourselves or whether ARTEX passes us a stream. If we own the stream and the `<video>` element, this is a non-issue. If ARTEX owns the camera, we need to understand what interface they expose.

---

### Risk 4 — GPU / WebGL context conflict with MediaPipe

**What breaks:** Performance, or in edge cases, model initialization. MediaPipe's `delegate: 'GPU'` flag uses WebGL internally to run the neural network inference on the GPU. The relevant code:
```js
poseLandmarker = await PoseLandmarker.createFromOptions(vision, {
  baseOptions: {
    modelAssetPath: '/models/pose_landmarker_lite.task',
    delegate: 'GPU',
  },
  runningMode: 'VIDEO',
  numPoses: 3,
});
```
Most browsers cap WebGL contexts per page at 8–16. If ARTEX is a creative coding platform (likely built on top of p5.js, Three.js, or a custom WebGL renderer), it may already have 1–3 active WebGL contexts. MediaPipe's GPU delegate creates its own WebGL context internally. When that limit is hit, `getContext('webgl')` returns `null`, MediaPipe falls back to CPU automatically — but the CPU path runs pose detection at roughly half the frame rate (15fps vs 30fps on comparable hardware). For 3-person real-time tracking at a busy installation, 15fps detection makes the overlay feel laggy and the battery scores update sluggishly.

On lower-end hardware (iPad, mid-range Android tablet), CPU-only mode may drop further to 8–10fps. At that rate, the movement score becomes unreliable because the per-frame velocity calculation assumes ~30fps cadence:
```js
// calibrated at ~30fps
return Math.min(0.25 + (avg / 0.04) * 0.75, 1.0);
```
At 10fps, movement values will be 3× higher than expected, skewing battery scores upward for everyone regardless of actual movement.

**Mitigation:** We can set `delegate: 'CPU'` proactively if we know ARTEX has an active WebGL context. We should also recalibrate the movement threshold from `0.04` to roughly `0.12` if running at 10fps. This is a two-line code change once we know the target framerate.

---

### Risk 5 — Coordinate system: video-to-canvas mapping assumes direct DOM control

**What breaks:** All AR overlays misalign with the people in the video feed. The entire drawing layer depends on this mapping function:
```js
function getVideoMapping() {
  const vw = cam.videoWidth || W;
  const vh = cam.videoHeight || H;
  const vAspect = vw / vh;
  const cAspect = W / H;

  if (vAspect > cAspect) {
    scaleY = H;
    scaleX = H * vAspect;
    offX = (W - scaleX) / 2;
  } else {
    scaleX = W;
    scaleY = W / vAspect;
    offY = (H - scaleY) / 2;
  }
}
```
This function compensates for `object-fit: cover` on the `<video>` element — when the video's native aspect ratio (usually 16:9 at 1280×720) doesn't match the viewport, the video gets cropped and the canvas needs to apply the same crop offset so that skeleton lines and battery indicators land on top of actual people, not offset by hundreds of pixels.

`W` and `H` are set once at startup from `window.innerWidth / window.innerHeight`. If ARTEX controls the viewport size — or if the canvas size ARTEX gives us differs from the viewport size displayed to the visitor — every landmark position will be scaled and offset incorrectly. The brackets will draw in the right general area but drift visually from the actual person as they move.

A secondary issue: if ARTEX uses a device pixel ratio (`window.devicePixelRatio`) scaling approach (common on Retina/HiDPI displays), the canvas physical pixel dimensions may be 2× the CSS dimensions. The current code does not account for `devicePixelRatio`. On a 2× Retina screen, all drawing operations will appear blurry because the canvas is being stretched to double size.

**Mitigation:** Before porting, confirm what dimensions ARTEX provides for the artwork canvas. Add `devicePixelRatio` handling to the canvas setup (a ~5-line change). Once we know the exact canvas size, `getVideoMapping()` can be updated accordingly.

---

### Risk 6 — `position: fixed` layout inside an iframe or composited layer

**What breaks:** The entire visual layering of the app. The current stacking order is:
```
z-index 0  → <video id="cam">       live camera feed, full viewport
z-index 1  → <canvas id="overlay"> AR drawing, full viewport
z-index 5  → <div id="hud">        HUD controls, fixed position
z-index 10 → #toast-container      toast notifications, fixed bottom-right
z-index 20 → <div id="landing">    initial screen, covers everything
z-index 50 → #notif-drawer         side drawer
```
Every element uses `position: fixed; inset: 0` to fill the browser viewport. This works perfectly in a standalone browser tab. In an `<iframe>`, `position: fixed` anchors to the iframe's viewport, not the outer browser window. If ARTEX renders the artwork in an iframe that doesn't fill the full screen — for example, if there's a browser chrome bar, a ARTEX navigation UI, or any padding around the artwork frame — the video fills its container correctly but the canvas overlay and HUD elements offset relative to the iframe, not the screen. The battery indicator floats above the wrong location. The toast notifications appear in the wrong corner.

Additionally, if ARTEX renders multiple artworks in a grid or carousel view (common in gallery platforms), the `position: fixed` elements would bleed outside the intended artwork boundary and overlap other content on the page.

**Mitigation:** If ARTEX uses an iframe, switch all `position: fixed` to `position: absolute` with the root container set to `position: relative; overflow: hidden; width: 100%; height: 100%`. This is a structural CSS refactor — moderate effort, but well-contained.

---

## What We Need from Bruno on Monday

### Blockers
*Must know before writing a single line of ported code. If any of these are "no" or "unknown," we cannot scope the build.*

**1. What does an ARTEX artwork look like structurally?**
Specifically: does Bruno give us an HTML file, a JS entry point, a ZIP with assets, a git repo? Do we have control over the `<html>`, `<head>`, and `<body>` tags — or does ARTEX wrap our code inside its own shell? This matters because our `<link>` tags for fonts, `<meta viewport>`, `<style>` blocks, and `<script type="module">` all live at the document level. If ARTEX only accepts a JS entry point, we lose those and need to inject them programmatically.

**2. Does ARTEX support `<script type="module">` — or any ES module execution?**
MediaPipe's self-hosted bundle (`vision_bundle.mjs`) is an ES module. We load it with a top-level `import` statement inside a `<script type="module">` block. If ARTEX wraps or concatenates scripts in a way that loses `type="module"`, or if there's a bundling step that doesn't preserve ES module semantics, MediaPipe will not load and the app cannot function. This is the single highest-stakes technical question on this list. If the answer is "no," we need to know immediately so we can plan a bundling step with `esbuild` before any other work begins.

**3. What Content Security Policy does ARTEX apply to artwork code?**
We need `wasm-unsafe-eval` (or `unsafe-eval`) in the CSP's `script-src` directive for MediaPipe's WASM runtime to execute. We also need `font-src` for Google Fonts (or we self-host the fonts). We need `connect-src` for any external model fetches. Ask Bruno for the exact CSP header ARTEX applies — or ask if there's a way to add custom CSP directives for a specific artwork.

**4. Does ARTEX render artwork in a full-page browser context or inside an `<iframe>`?**
If iframe: (a) what are the exact pixel dimensions of the iframe, (b) is `allow="camera"` set on the iframe element, and (c) is it possible to request fullscreen (`requestFullscreen()`) from within the iframe? If ARTEX is full-page: does it inject any chrome (nav bars, overlays) that would occlude parts of the artwork?

**5. How does camera access work in ARTEX?**
There are two very different models:
- **Model A — we own the camera:** We call `getUserMedia` ourselves, we get back a `MediaStream`, we attach it to our own `<video>` element. We control `facingMode`, resolution, focus constraints. `drawImage(videoElement)` for pixel sampling works normally.
- **Model B — ARTEX owns the camera:** ARTEX calls `getUserMedia` on our behalf and gives us some interface (a stream, a texture, a callback with frames). We need to know exactly what that interface looks like, because our entire person identity system (`sampleTorsoColor`) reads raw pixels from the video element using `drawImage + getImageData`.

If the answer is Model B, ask: can we still call `drawImage` on whatever ARTEX provides to read pixel data from the camera feed?

**6. Can ARTEX host binary asset files — and what's the size limit?**
We have ~15MB of binary files: WASM files, `.task` model files, and a 136KB JS module. Ask Bruno: (a) can we upload these alongside the artwork, (b) is there a per-file or total size limit, (c) what file types are allowed (specifically `.wasm` and `.task` — the `.task` extension is unusual and some platforms block unknown MIME types). If binary assets cannot be bundled with the artwork, we need to serve them from `empathar.com` — which means asking whether ARTEX's environment can reach external URLs and whether there are CORS restrictions.

---

### Important
*Need to know during the build — not blockers, but answers change implementation decisions.*

**7. Does ARTEX use WebGL for its own rendering?**
If ARTEX's platform is built on Three.js, p5.js (WebGL mode), or any custom WebGL renderer, there may already be one or more active WebGL contexts on the page when our artwork code runs. MediaPipe's GPU delegate (`delegate: 'GPU'`) creates an additional WebGL context internally. Ask Bruno: does ARTEX use WebGL at the platform level? If yes, we'll default to `delegate: 'CPU'` and adjust our movement score calibration accordingly. This is a two-line change, but we need to know in advance so we don't ship `delegate: 'GPU'` to an environment where it either conflicts or silently falls back.

**8. What is the target hardware for the Milan installation?**
The performance profile is very different across device types:
- **MacBook / desktop GPU:** GPU delegate runs fine, 30fps detection, 3-person mode works well.
- **iPad Pro (M-chip):** GPU delegate works, 25–30fps, face blendshapes are reliable.
- **iPad (non-Pro) / mid-range Android:** CPU only, 10–15fps, may need to disable face landmarker and run pose-only to maintain acceptable framerate.
- **Low-end Android tablet:** Pose-only, possibly capped at 1–2 people.

This determines whether we ship the full experience (pose + face + blendshapes) or a degraded version (pose-only, fewer people). We need to know the hardware to make that call before we finalize the build.

**9. What screen size and orientation is the installation running at?**
The coordinate mapping in `getVideoMapping()` and the HUD layout were designed for a portrait-capable mobile viewport. For a large landscape display (1920×1080 or wider), the legend panel, toast container, and battery indicator positions will need to be redesigned. The battery indicator width (fixed at 130px) looks fine on a phone; on a 4K display it will look tiny. The font sizes use `px` values, not `vw`, so they won't scale with screen size. Ask Bruno: what are the exact display dimensions and the `devicePixelRatio` of the target device? This tells us how much responsive layout work is needed.

**10. Does ARTEX provide lifecycle hooks — and does the artwork stop running when not in focus?**
The current detection loop runs indefinitely via `requestAnimationFrame`. There's no cleanup code: the camera stream is never stopped, the MediaPipe landmarkers are never closed. In a standalone tab, this is fine. In a gallery platform, if ARTEX shows artwork in a gallery view and navigates away, we need to know: (a) does ARTEX call any "unmount" function on the artwork code, and (b) does ARTEX automatically suspend `requestAnimationFrame` when the artwork is not visible? If neither is true, the camera stays on and detection keeps running in the background, wasting battery and CPU even when the visitor has moved to a different piece.

**11. Can ARTEX pass initialization parameters to the artwork at runtime?**
The current build has one hidden param: `?autostart=1` skips the landing screen and goes straight to camera init. This is useful for unattended installation mode (no staff needed to press Initialize Scan). If ARTEX supports query params or a config object passed to the artwork at mount time, we can expose more: `numPoses`, `facingMode` (front vs. rear camera), `skipLanding`, language for notification messages. Ask Bruno whether there's a standard mechanism for this — even a simple JS object passed to an `init(config)` function would work.

---

### Nice to Know
*Helpful context, but we can work around these without answers from Bruno.*

**12. How are other ARTEX artworks structured that use a camera?**
If there are existing camera-based artworks on the platform, ask Bruno to share one as a reference. This gives us a working template for how `getUserMedia` is called, how the video element is structured, and how assets are loaded. Saves us from discovering integration conventions through trial and error.

**13. Is there a local ARTEX development environment we can run?**
If Bruno can give us a local ARTEX sandbox or emulator, we can test the full integration loop without deploying to the live platform for every change. Without this, each test cycle requires an upload + platform render which adds significant friction to debugging.

**14. What's the expected viewer-to-screen distance and camera angle at the installation?**
MediaPipe Pose Lite performs best when the full body (shoulder to hip at minimum) is visible. At very close range (< 1.5m), only the upper body is in frame and posture scores degrade. At very far range (> 4m), the 1280×720 resolution may not have enough detail for accurate face blendshapes, so smile and frown signals become unreliable. The installation's physical setup — screen height, camera position, room depth — determines which detection mode is most reliable and whether we should adjust confidence thresholds.

**15. Will the installation run unattended or with a facilitator present?**
If unattended: we need autostart mode, error recovery (auto-retry on camera failure), and ideally no visible skeleton toggle or debug buttons in the HUD. If facilitated: a staff member can restart if something goes wrong, and it's acceptable to have the Initialize Scan landing screen visible between visitors. This determines how much hardening/kiosk mode work we need to do on top of the core port.

---

*Next step: share this doc with Bruno before the call. After the call, update this file with his answers and proceed to Step 5 (build plan).*
