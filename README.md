# Air Strings

**Air Strings** is a real-time browser-based virtual air harp powered by **MediaPipe Hand Landmarker**, **HTML5 Canvas**, and **Web Audio API (Karplus-Strong plucked string synthesis)**.

Pinch your thumb and index finger on both hands to stretch a glowing neon string in mid-air, release to lock its pitch, and flick across any string with your fingertips to play!

> **Live Demo:** https://samaed-samee.github.io/Air-Strings/

---

## Features

- **Two-Hand Pinch Creation** — Pinch both hands together to preview and stretch a string between your fingers. String length automatically maps to musical pitch (from **E2** to **E5**).
- **Realistic Karplus-Strong Audio** — Plucked-string physical modeling synthesized in the browser with velocity-mapped brightness/volume, stereo-style feedback delay, and dynamics compression. Pre-cached per-string buffers ensure zero audio stutter during rapid strumming.
- **High-FPS Performance Engine**
  - **Decoupled 60+ FPS Render Loop** — Smooth string vibration physics, particles, and interpolated hand skeletons render independently of ML detection rate.
  - **Zero `shadowBlur` & Zero `backdrop-filter`** — Replaced expensive Gaussian blur passes over live `<video>` with multi-layer translucent glow strokes and pre-rendered radial glow sprites.
  - **Adaptive Inference Scaling** — Requests a fast `640×480` camera stream (with fallbacks) and dynamically scales down frames on an offscreen canvas when running on CPU fallback or slower GPUs (`GPU` → `384p` → `320p` → `256p`).
  - **Batched Canvas Drawing & DPR Cap** — Capped DPR (`≤ 1.5`) and batched landmark drawing minimize fill-rate and draw calls.
  - **Accurate Flick Physics** — Velocity is measured using true hand-detection delta time (`detectDtSec`) so pluck sensitivity stays consistent at any FPS.
- **Single-File & Zero Build** — Runs directly from a single `index.html` with no bundler, backend, or server storage. All webcam processing stays 100% on-device.

---

## How to Play

1. Open the live demo or serve `index.html` over HTTPS / `localhost`.
2. Click **Start Camera** and grant webcam permission.
3. **Create a string:** Pinch thumb and index finger on **both hands** at the same time. Move your hands apart/closer to tune the note, then release to lock it (up to **6 strings**).
4. **Play:** Flick quickly across any glowing string with any fingertip. Faster flicks produce louder, brighter plucks and bigger particle bursts.
5. **Clear:** Click **Clear Strings** or press **`C`** on your keyboard to reset.

---

## Performance Diagnostics HUD

The bottom-right debug panel shows live metrics:

```text
live | 60 fps | track 30 | GPU | str 3
```

- **`fps`** — Overlay rendering frame rate (smooth strings, vibrations, particles).
- **`track`** — MediaPipe hand-tracking inference rate per second.
- **`GPU` / `CPU` + scale** — Active delegate and whether adaptive downscaling (`384p`, `320p`, `256p`) is active.
- **`str`** — Number of locked strings (max 6).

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
