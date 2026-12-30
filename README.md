# Air Strings

**Air Strings** is a real-time browser-based virtual air harp powered by **MediaPipe Hand Landmarker**, **HTML5 Canvas**, and **Web Audio API (Karplus-Strong plucked string synthesis)**.

Pinch your thumb and index finger on both hands to stretch a glowing neon string in mid-air, release to lock its pitch, and flick across any string with your fingertips to play!

> **Live Demo:** https://samaed-samee.github.io/Air-Strings/

---

## Features

- **Two-Hand Pinch Creation** — Pinch both hands together to preview and stretch a string between your fingers. String length automatically maps to musical pitch (from **E2** to **E5**).
- **Realistic Karplus-Strong Audio** — Plucked-string physical modeling synthesized in the browser with velocity-mapped brightness/volume, stereo-style feedback delay, and dynamics compression. Pre-cached per-string buffers ensure zero audio stutter during rapid strumming.
- **High-FPS Mobile & Desktop Engine**
  - **Off-Main-Thread Web Worker Tracking** — Runs MediaPipe `HandLandmarker` inside a classic Web Worker using zero-copy `ImageBitmap` transfers (1 frame in flight, auto main-thread fallback). Even on mobile phones where ML inference is heavier, overlay drawing (strings, vibrations, particles) stays locked at **60 FPS** instead of stalling with the video!
  - **Zero `shadowBlur` & Zero `backdrop-filter`** — Replaced expensive Gaussian blur passes over live `<video>` with multi-layer translucent glow strokes and pre-rendered radial glow sprites.
  - **Snappy Low-Lag Tracking** — Single-stage responsive smoothing with fast-flick snap prevents the hand skeleton from trailing behind live video movement.
  - **Adaptive Mobile Scaling & Auto Delegate Fallback** — Starts mobile directly at `256p` (`192p` fallback, up to `384p` on fast GPUs) with automatic `GPU → CPU (XNNPACK)` switching if a mobile WebGL delegate is slow or errors.
  - **1-Hand Fast Mode (`1H` / `2H` Toggle)** — Switch to `1H` after creating your strings to cut unnecessary 2nd-hand palm detection (up to **2× faster tracking** on mobile).
  - **Batched Canvas Drawing & DPR Cap** — Capped DPR (`≤ 1.25` mobile / `≤ 1.5` desktop) and batched landmark drawing minimize fill-rate and draw calls.
  - **Accurate Flick Physics** — Velocity is measured using true hand-detection delta time (`detectDtSec`) so pluck sensitivity stays consistent at any FPS.
- **Single-File & Zero Build** — Runs directly from a single `index.html` with no bundler, backend, or server storage. All webcam processing stays 100% on-device.

---

## How to Play

1. Open the live demo or serve `index.html` over HTTPS / `localhost`.
2. Click **Start Camera** and grant webcam permission.
3. **Create a string:** Keep tracking in **`2H`** mode, pinch thumb and index finger on **both hands** at the same time. Move your hands apart/closer to tune the note, then release to lock it (up to **6 strings**).
4. **Play:** Flick quickly across any glowing string with any fingertip. Faster flicks produce louder, brighter plucks and bigger particle bursts. *(Tip on mobile: tap **`2H`** → **`1H`** or press **`H`** after placing strings for faster single-hand tracking!)*
5. **Clear:** Click **Clear Strings** or press **`C`** on your keyboard to reset.

---

## Performance Diagnostics HUD

The bottom-right debug panel shows live metrics:

```text
60 fps | track 24 | W·GPU 256p | 2H | s3
```

- **`fps`** — Overlay rendering frame rate (smooth strings, vibrations, particles).
- **`track`** — MediaPipe hand-tracking inference rate per second.
- **`W` / `M`** — **`W`** = Web Worker (non-blocking), **`M`** = Main-thread fallback.
- **`GPU` / `CPU` + scale** — Active delegate and current capture size (`192p`–`384p`).
- **`2H` / `1H`** — Tracking mode (2 hands for creating strings, 1 hand for faster playing).
- **`sN`** — Number of locked strings (max 6).

---

## Run Locally

Because webcam access (`getUserMedia`) requires a secure context (`https://` or `http://localhost`), run a simple local static server:

```bash
git clone https://github.com/samaed-samee/Air-Strings.git
cd Air-Strings
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in Chrome, Edge, Safari, or Firefox.

---

## Tech Stack

- **Hand Tracking:** [@mediapipe/tasks-vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) (`HandLandmarker`, `float16`)
- **Graphics:** HTML5 Canvas 2D (sprite-based glow + layered strokes)
- **Audio:** Web Audio API (Karplus-Strong plucked string synthesis)
- **Runtime:** Pure Vanilla HTML / CSS / JavaScript (ES Modules, zero build step)

---

## Privacy

All video frames and hand-tracking inference run locally inside your browser. No camera feed, audio, or personal data ever leaves your device.
