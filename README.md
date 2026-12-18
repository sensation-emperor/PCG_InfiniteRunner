# PCG_InfiniteRunner (MathRunner)

**A procedural 3D infinite runner web game where geometry, GLSL shaders, animations, and 4-genre dynamic soundtracks are generated mathematically at runtime.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Primary Build:** Three.js + Web Audio API + Vite (`game.js`, `index.html`) · **Secondary Prototype:** Unreal Engine C++ (`MathRunner/`)

---

## Overview

**PCG_InfiniteRunner** explores zero-asset-pipeline procedural game development in the browser. Beyond the 3D character `.glb` meshes (`assets/models/`), tracks, obstacles, neon shaders, post-processing, particle effects, and multi-genre adaptive music are synthesized procedurally in [`game.js`](game.js).

## Architecture

```mermaid
flowchart TB
    Input["Keyboard / Touch Swipe Input"] --> Engine["Game Loop & Physics (game.js)"]
    Engine --> Gen["Procedural Track & Obstacle Generator (LCG + Perlin)"]
    Engine --> Shaders["Biomes & Post-Processing (UnrealBloom, Warp, Chromatic Aberration)"]
    Engine --> Audio["4-Genre Web Audio Synthesizer + 3D Spatial Panning"]
    Engine --> HUD["Glassmorphism HUD & Character Selector (index.html)"]
```

## What's New

- Added 4-genre procedural Web Audio synthesizer (Horizon Synthwave, Darksynth, 8-Bit Chiptune, Ambient) with 3D stereo panning.
- Added Selective Unreal Bloom, speed warp tunnel shader, and chromatic aberration impact bursts.
- Added 3 selectable animated 3D characters (`robot.glb`, `soldier.glb`, `xbot.glb`) and floating glassmorphism HUD (`index.html`).

## Key Capabilities

- **Seeded Procedural Track & Obstacles**: Deterministic LCG / 3D Perlin-driven 3-lane track generation with sliding gates, laser gantries, and escalating speed.
- **4 Dynamic Visual Biomes**: Neon Cyberpunk, Synthwave Sunset, Matrix Wireframe, and Deep Void — transitioning every 500 meters.
- **Power-Up System**: Shield (15s), Coin Magnet (12s), 2X Multiplier (12s), and Hyperdrive Boost (6s).
- **4-Genre Procedural Audio**: Real-time Web Audio synthesis synced to runner velocity, with no external `.mp3`/`.wav` music files.
- **Unreal Engine C++ Prototype (`MathRunner/`)**: Separate C++ source prototype (`MathRunner.uproject`, `MathRunner/Source/MathRunner/`).

## Quickstart (Web Game)

### Prerequisites
- Node.js 18+
- `pnpm` (recommended, lockfile is `pnpm-lock.yaml`) or `npm`

```bash
git clone https://github.com/sensation-emperor/PCG_InfiniteRunner.git
cd PCG_InfiniteRunner
pnpm install
pnpm dev
```

Build for production:

```bash
pnpm build
pnpm preview
```

## Controls

| Action | Desktop Key | Mobile Gesture |
|---|---|---|
| **Jump** | `SPACE` / `W` / `↑` | Swipe Up |
| **Slide** | `S` / `↓` | Swipe Down |
| **Dodge Left** | `A` / `←` | Swipe Left |
| **Dodge Right** | `D` / `→` | Swipe Right |
| **Pause / Resume** | `P` / `ESC` | Pause Pill |

## Project Structure

```text
├── index.html          # Floating glassmorphism HUD & character selector
├── game.js             # Three.js engine, shaders, physics, & Web Audio synth
├── assets/             # GLTF loader, post-processing shaders, & 3D .glb models
├── public/             # Static assets served by Vite
├── MathRunner/         # Unreal Engine C++ prototype & build instructions
├── FEATURE_PLAN.md     # Procedural algorithm & feature design notes
├── package.json        # Vite scripts (dev, build, preview)
└── LICENSE             # MIT License
```

## License

MIT License — see [`LICENSE`](LICENSE) for details.