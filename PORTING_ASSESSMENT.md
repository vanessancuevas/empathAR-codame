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

**What breaks:** The entire MediaPipe stack. Line 768:
```js
import { PoseLandmarker, FaceLandmarker, FilesetResolver }
  from '/vendor/vision_bundle.mjs';
```
This is a top-level ES module `import` inside a `<script type="module">` block. If ARTEX injects artwork code into a context that doesn't support `type="module"` — or if their CSP blocks WASM (`script-src 'wasm-unsafe-eval'`) — MediaPipe simply won't load and the entire experience fails silently.

**Why it's the biggest risk:** Everything else is secondary. Without MediaPipe running, there is no pose or face data, and the app renders nothing meaningful.

**Mitigation:** Ask Bruno directly (see below). If ES modules are blocked, we would need to bundle with a tool like `esbuild` to produce a single CommonJS/IIFE file.

---

### Risk 2 — Model file hosting and network access

**What breaks:** Model loading. Lines 2024–2054:
```js
const vision = await FilesetResolver.forVisionTasks('/models/wasm');
poseLandmarker = await PoseLandmarker.createFromOptions(vision, {
  baseOptions: { modelAssetPath: '/models/pose_landmarker_lite.task' },
  ...
});
```
These are relative URLs — they resolve against whatever origin is serving the artwork. If ARTEX serves artwork files from a different origin than where models live, or if the installation venue has restricted network access (corporate wifi, gallery LAN), model fetches will fail.

**Mitigation options:**
1. Bundle models inline as base64 (increases bundle size significantly — ~15MB).
2. Host at `empathar.com/models/` and update paths to absolute URLs + confirm CORS headers.
3. Ask Bruno if ARTEX has a way to include binary assets alongside JS files.

---

### Risk 3 — Camera access grant and video element access

**What breaks:** Two separate things.
- `getUserMedia` (line 2094) requires a secure context (HTTPS or localhost) and an explicit user permission grant. If ARTEX renders inside an `<iframe>`, the iframe must have `allow="camera"` set by the parent.
- Torso color sampling (lines 1673–1706) calls `colorCtx.drawImage(cam, ...)` where `cam` is the `<video>` DOM element. If ARTEX abstracts the camera differently (e.g., WebGL texture feed), this call fails and person identity tracking breaks.

**Mitigation:** Confirm with Bruno how ARTEX handles camera input — is it a raw `getUserMedia` stream that we own, or does ARTEX manage it and pass us data?

---

### Risk 4 — GPU context conflict

**What breaks:** Drawing performance and potentially MediaPipe itself. Line 2029:
```js
poseLandmarker = await PoseLandmarker.createFromOptions(vision, {
  baseOptions: { modelAssetPath: '...', delegate: 'GPU' },
  ...
});
```
MediaPipe's GPU delegate uses WebGL internally. If ARTEX already owns a WebGL context (common in creative coding platforms), acquiring a second WebGL context can fail or cause severe performance degradation, especially on mobile or lower-end hardware.

**Mitigation:** We can switch `delegate` from `'GPU'` to `'CPU'` as a safe default if ARTEX has an existing WebGL context — at the cost of ~2× lower frame rate for detection.

---

### Risk 5 — Fixed positioning and z-index in iframe or sandboxed context

**What breaks:** HUD layout. The entire visual stack relies on:
```css
#cam    { position: fixed; inset: 0; z-index: 0; }
#overlay { position: fixed; inset: 0; z-index: 1; }
#hud   { position: fixed; ... z-index: 5; }
#landing { position: fixed; inset: 0; z-index: 20; }
```
Inside an `<iframe>`, `position: fixed` is relative to the iframe's viewport, not the browser window. If ARTEX wraps the artwork in an iframe that doesn't fill the full screen, the overlay and HUD will misalign with the video feed.

**Mitigation:** Confirm whether ARTEX renders artwork in a full-page context or an iframe. If iframe, we need to know its exact dimensions and whether we can control them.

---

## What We Need from Bruno on Monday

### Blockers
*Must know before writing a single line of ported code.*

1. **Does ARTEX support ES module scripts?**
   Does `<script type="module">` work inside an ARTEX artwork? Can artwork code use top-level `import` statements?

2. **Is WASM execution allowed?**
   Does ARTEX's Content Security Policy allow `wasm-unsafe-eval`? (Required for MediaPipe's WASM runtime.)

3. **How does ARTEX expose camera input?**
   Do we call `getUserMedia` ourselves and own the `<video>` element, or does ARTEX manage camera access and give us a stream/texture? Can we call `drawImage(videoElement, ...)` on a canvas to sample pixel data?

4. **Does ARTEX render artwork in a full-page context or an `<iframe>`?**
   If iframe: what are the dimensions, and is `allow="camera"` set on the iframe by the parent?

5. **Where do binary assets (model files, ~15MB of WASM + .task files) live?**
   Can we include them in the artwork bundle? Or do they need to be served from an external URL — and if so, does ARTEX's environment allow fetching from `empathar.com`?

---

### Important
*Need to know during the build.*

6. **Does ARTEX already own a WebGL context?**
   If yes, can we safely request a second one, or should we default to `delegate: 'CPU'` for MediaPipe?

7. **What's the target hardware for the installation?**
   Desktop (Mac/PC)? iPad? Android tablet? This determines whether face blendshapes will run reliably or whether we should default to pose-only mode.

8. **Is there a `?autostart=1` equivalent in ARTEX?**
   The current build supports `?autostart=1` to skip the landing screen and go straight to camera. If ARTEX can pass query params to artwork URLs, this makes installation setup much cleaner (no staff needed to click Initialize Scan to start the piece).

9. **What network is available at the venue?**
   Open internet? Restricted corporate wifi? Air-gapped LAN? This determines whether Google Fonts and any remaining CDN deps need to be self-hosted.

---

### Nice to Know
*Helpful but we can figure out ourselves.*

10. **Does ARTEX provide any event hooks for artwork lifecycle?** (e.g., artwork mounted, artwork paused, artwork unmounted) — useful for cleanup (stopping the camera stream, canceling the detection loop).

11. **Is there a way to pass configuration to artwork at runtime?** — e.g., to change `numPoses: 3` to a different limit without editing source, or to toggle skeleton view on without clicking the HUD button.

12. **What's the expected screen size and orientation?** Landscape 1920×1080? Portrait tablet? This affects the coordinate mapping in `getVideoMapping()` and whether the legend panel needs to be redesigned.

---

*Next step: share this doc with Bruno before the call. After the call, update this file with his answers and proceed to Step 5 (build plan).*
