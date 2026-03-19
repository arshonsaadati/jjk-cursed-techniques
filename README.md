# 呪術 Cursed Techniques — Real-Time Hand-Tracking Jujutsu Kaisen Visualizer

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-r160-black?logo=threedotjs" />
  <img src="https://img.shields.io/badge/MediaPipe-Hands-4285F4?logo=google" />
  <img src="https://img.shields.io/badge/WebGL-Particle_System-red?logo=webgl" />
  <img src="https://img.shields.io/badge/Zero-Dependencies-brightgreen" />
</p>

Cast cursed techniques from **Jujutsu Kaisen** using your hands — in real time, in your browser. No installs, no backend, no frameworks. Just raw WebGL particle physics driven by computer vision.

## ✦ Demo

> Point your webcam at your hands. Make the gestures. Feel the cursed energy.

**[Live Demo →](https://arshonsaadati.github.io/jjk-cursed-techniques/)**

## ✦ Techniques

| Gesture | Technique | Visual |
|---------|-----------|--------|
| ☝️ Index finger up | **Reverse Cursed Technique: Red** | Spiraling red vortex with dense cursed energy core |
| ✌️ Two fingers up (ring/pinky down) | **Domain Expansion: Infinite Void** | Event horizon ring with infinite blue particle field |
| 🤏 Pinch (thumb + index) | **Secret Technique: Hollow Purple** | Imploding purple sphere — matter erasure |
| ✌️ Two fingers touching | **Innate Technique: Cleave** | Diagonal slash with scattering dark fragments |
| 🤙 Pinky up only | **Cursed Technique Lapse: Blue** | Converging singularity with inward-spiraling arms |
| 🖐️ All fingers up | **Domain Expansion: Malevolent Shrine** | Shrine architecture with blood-red dome ceiling |

## ✦ Tech Stack

### 🎨 Rendering — Three.js + WebGL

- **20,000-particle system** with per-particle position, color, and size interpolation
- **Unreal Bloom post-processing** with dynamic intensity per technique (1.0x → 4.0x)
- **Additive blending** for energy glow effects
- **Screen shake** system tied to cursed energy activation
- Film grain overlay via inline SVG noise filter
- Runs at 60fps with `devicePixelRatio`-aware rendering

### 👁️ Computer Vision — MediaPipe Hands

- Real-time hand landmark detection (21 keypoints per hand)
- Multi-hand support (up to 2 hands simultaneously)
- Gesture classification via landmark topology:
  - Fingertip-to-PIP joint Y-axis comparison for extension detection
  - Euclidean distance calculation for pinch detection (`threshold < 0.04`)
  - Finger proximity checks for combined gestures
- Runs entirely client-side — no data leaves the browser

### 🏗️ Architecture

```
┌─────────────┐    ┌──────────────┐    ┌────────────────┐
│  Webcam Feed │───▶│  MediaPipe   │───▶│  Gesture State │
│  (getUserMedia)   │  Hands ML    │    │  Machine       │
└─────────────┘    └──────────────┘    └───────┬────────┘
                                               │
                   ┌──────────────┐    ┌───────▼────────┐
                   │  Three.js    │◀───│  Particle      │
                   │  Bloom Post  │    │  Target Gen    │
                   │  Processing  │    │  (per-technique)│
                   └──────┬───────┘    └────────────────┘
                          │
                   ┌──────▼───────┐
                   │  Canvas      │
                   │  Output      │
                   └──────────────┘
```

- **Zero-dependency** — no npm, no bundler, no build step
- Single `index.html` file (~300 lines)
- ES module imports via `importmap` (Three.js from CDN)
- Smooth state transitions via per-frame lerp interpolation

### 🎭 Visual Design

- Cinematic dark aesthetic with film grain overlay
- Mirrored webcam feed with skeletal hand overlay
- Technique-specific glow colors rendered on hand connections
- Collapsible camera toggle for clean fullscreen mode
- Typography: monospace with gradient text and cyan glow

## ✦ Getting Started

```bash
# Clone
git clone https://github.com/arshonsaadati/jjk-cursed-techniques.git
cd jjk-cursed-techniques

# Serve (any static server works)
npx serve .
# or
python3 -m http.server 8000
```

Open `http://localhost:8000` and allow camera access. That's it.

> ⚠️ Requires a webcam and a browser with WebGL2 support (Chrome/Edge/Firefox).

## ✦ Performance

| Metric | Value |
|--------|-------|
| Particles | 20,000 |
| Target FPS | 60 |
| Hand detection | ~30ms/frame |
| Bundle size | **0 KB** (no build) |
| Total file size | ~12 KB |

## ✦ License

MIT

---

<p align="center">
  <sub>領域展開 — Domain Expansion</sub>
</p>
