# Air Strings & Hand Globe

Two real-time browser-based hand-tracking experiments powered by **MediaPipe Hand Landmarker** (running off the main thread in a Web Worker for smooth mobile & desktop performance), **Canvas 2D**, **Three.js**, and **Web Audio API**.

Switch directly between both apps from either the start screen or the in-app HUD!

| App | Live Link | File | Description |
| :--- | :--- | :--- | :--- |
| **Air Strings** | [Launch Air Strings](https://samaed-samee.github.io/Air-Strings/) | `index.html` | Virtual neon air harp — pinch both hands to stretch glowing strings and flick across them to play Karplus-Strong plucked notes. |
| **Hand Globe** | [Launch Hand Globe](https://samaed-samee.github.io/Air-Strings/hand-globe.html) | `hand-globe.html` | Interactive 3D Earth globe — pinch close & pull apart to spawn, pinch both hands to move/resize, and make a peace sign + swipe to spin. |

---

## High-FPS Performance Engine (Shared by Both Apps)

- **Off-Main-Thread Web Worker Tracking** — Runs MediaPipe `HandLandmarker` inside a classic Web Worker using zero-copy `ImageBitmap` transfers (1 frame in flight, automatic main-thread fallback). Even on mobile phones where ML inference is heavier, rendering stays smooth at **60 FPS** instead of stalling the screen.
- **Zero `backdrop-filter` & Zero `shadowBlur`** — Removed costly per-frame Gaussian blurs over live `<video>`. Air Strings uses layered translucent glow strokes and pre-rendered `64×64` radial glow sprites.
- **Adaptive Mobile Scaling & Auto Delegate Fallback** — Starts mobile directly at `256p` (`192p` fallback, up to `384p` on fast GPUs) with automatic `GPU → CPU (XNNPACK)` switching if a mobile WebGL delegate is slow or errors.
- **Batched Drawing & DPR Cap** — Capped DPR (`≤ 1.25` mobile / `≤ 1.5` desktop) and single-path batched landmark dots minimize draw calls and fill-rate.
- **Low-Lag Controls** — Air Strings features single-stage snappy smoothing with fast-flick snap and a **`2H` / `1H`** fast play toggle (press `H`).

---

## Controls

### Air Strings (`index.html`)
1. Click **Start Camera** and allow webcam access.
2. **Create a string:** Keep tracking in **`2H`** mode, pinch thumb and index finger on **both hands**, stretch to tune the pitch (**E2–E5**), and release to lock (up to **6 strings**).
3. **Play:** Flick quickly across any string with any fingertip. *(Tip on mobile: switch **`2H` → `1H`** or press **`H`** after placing strings for up to 2× faster single-hand tracking!)*
4. **Reset:** Click **Clear** or press **`C`**.
5. **Switch App:** Tap **Globe** in the HUD or **Hand Globe** on the start screen.

### Hand Globe (`hand-globe.html`)
1. Click **Start Camera** and allow webcam access.
2. **Spawn:** Pinch thumb and index finger on both hands close together, then pull them apart.
3. **Move & Resize:** Pinch with both hands to position and scale the 3D Earth globe.
4. **Spin:** Make a peace sign with one hand and swipe left or right.
5. **Reset:** Click **Reset** or press **`R`**.
6. **Switch App:** Tap **Air Strings** in the HUD or on the start screen.

---

## Run Locally

Because webcam access (`getUserMedia`) requires HTTPS or `localhost`, serve the folder locally:

```bash
git clone https://github.com/samaed-samee/Air-Strings.git
cd Air-Strings
python3 -m http.server 8000
```

- Air Strings: `http://localhost:8000/index.html`
- Hand Globe: `http://localhost:8000/hand-globe.html`

---

## Tech Stack

- **Hand Tracking:** [@mediapipe/tasks-vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) (`HandLandmarker`, `float16`, classic Web Worker CJS bundle)
- **3D Rendering (Hand Globe):** [Three.js](https://threejs.org/) (WebGL, custom GLSL atmospheric glow shader)
- **2D Rendering:** HTML5 Canvas 2D (sprite-based glow + batched skeleton drawing)
- **Audio (Air Strings):** Web Audio API (pre-cached Karplus-Strong plucked string synthesis)
- **Runtime:** Pure Vanilla HTML / CSS / JavaScript (zero build step)

---

## Privacy

All video frames and hand-tracking inference run locally inside your browser. No camera feed, audio, or personal data ever leaves your device.
