# PCG_InfiniteRunner (Math Runner)

**A procedural 3D infinite-runner web game** where track geometry, GLSL shaders, particle effects, biomes, and a 4-genre soundtrack are generated mathematically at runtime — with a secondary **Unreal Engine 5 C++ prototype** (`MathRunner/`).

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Status: Functional prototype with a green-on-latest CI — and a few documented caveats.** Verified by source inspection (2026-12-20): the web game is substantial (game.js ≈ 3,464 lines), deterministic (seeded LCG + Perlin), and feature-complete per its own plan except high-score persistence and shareable seed codes. Caveats: Three.js is pinned via CDN to **r128 (2021)** without SRI; `assets/` and `public/` **duplicate** ~5.6 MB of files; CI has been **flaky on main** (latest run green); the UE5 port is source-only and not buildable without the Unreal Editor.

## Architecture (web game — the primary build)

```mermaid
flowchart TB
    Input["Keyboard / Touch Swipe"] --> Engine["Game Loop & Physics (game.js)"]
    Engine --> Gen["Procedural Track & Obstacles (LCG SeedEngine + Perlin)"]
    Engine --> Shaders["Biomes + Post-Processing (UnrealBloom, shaders)"]
    Engine --> Audio["4-Genre Web Audio Synth + 3D panning"]
    Engine --> HUD["Glassmorphism HUD & character selector (index.html)"]
    Engine --> CDN["three.js r128 (jsdelivr CDN) — no SRI"]
```

## Key capabilities (verified in source)

- **Seeded deterministic generation** — `SeedEngine` (classic LCG: `x = (x·1103515245 + 12345) & 0x7fffffff`) + `MathUtils.perlinNoise` drive 3-lane tracks, 5 obstacle types, collectible patterns.
- **4 dynamic biomes** — `THEME_KEYS = ['cyberpunk', 'synthwave', 'matrix', 'void']` (Neon Cyberpunk, Synthwave Sunset, Matrix Wireframe, Deep Void) with palette/light transitions.
- **4-genre procedural audio** — Web Audio synthesis with per-genre note tables (synthwave, darksynth with sub-bass F1/G1 figures, chiptune arpeggios, zen pentatonic pads), all synthesized — no audio files.
- **Power-ups & modes** — shield/coin-magnet/2X/hyperdrive and Classic/Time-Attack/Zen mode framing documented in FEATURE_PLAN.md; mode/audio wiring present in source.
- **3 animated characters** — `robot.glb`, `soldier.glb`, `xbot.glb` (Mixamo-style rigs; the only non-procedural assets) loaded via vendored `GLTFLoader`, with graceful fallback when the loader is unavailable.
- **Post-processing** — vendored UnrealBloomPass + EffectComposer pipeline.
- **HUD & controls** — floating glassmorphism top bar, keyboard + 4-way swipe controls, pause pill.

## Honest caveats (verified)

| # | Caveat | Detail |
| --- | --- | --- |
| C1 | **Three.js r128 via CDN, no SRI** | `index.html` loads `https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js` — a 2021 release (current ≈ r18x), unpinned in `package.json`, no `integrity` hash, and the game **requires internet** to run the main engine ([security.md](security.md) S3) |
| C2 | **Duplicated asset trees** | `assets/js/`, `assets/models/` are copied verbatim into `public/js/`, `public/models/` — the 3 GLBs (≈5.6 MB) exist twice in the repo (~11 MB waste) ([roadmap.md](roadmap.md) #4) |
| C3 | **CI flaky on main** | commit `a44bd57` → runs 50292124681 ❌, 50292109710 ❌, 50333710312 ✅ (latest green); Dependabot `vite-8.4.4` PR failed ([spec-ci.md](spec-ci.md)) |
| C4 | **localStorage high scores not implemented** | FEATURE_PLAN lists it as a checkbox item; no `localStorage` usage in game.js — the checkbox is stale ([spec-data.md](spec-data.md), [roadmap.md](roadmap.md) #8) |
| C5 | **"Zero asset pipeline" is overstated** | True for geometry/shaders/audio; **false for characters** — 3 external GLB models ship in-repo (Mixamo-style; license to confirm) ([spec-data.md](spec-data.md)) |
| C6 | **UE5 port is source-only, not buildable here** | `MathRunner/` C++ compiles only inside Unreal Engine 5 (Epic EULA applies); build not verifiable remotely ([spec-delivery.md](spec-delivery.md)) |

## Quickstart (web game)

```bash
git clone https://github.com/sensation-emperor/PCG_InfiniteRunner.git
cd PCG_InfiniteRunner
pnpm install        # vite only; three.js comes from the CDN at runtime
pnpm dev            # Vite dev server; open the printed URL
# production: pnpm build && pnpm preview
```

> Requires **internet** (three.js CDN + Google Fonts). Then use the controls in the README top table: SPACE/W/↑ jump, S/↓ slide, A/← and D/→ dodge, P/ESC pause; swipe gestures on mobile.

## Controls

| Action | Desktop | Mobile | | Action | Desktop | Mobile |
| --- | --- | --- | --- | --- | --- | --- |
| Jump | SPACE / W / ↑ | Swipe Up | | Dodge left | A / ← | Swipe Left |
| Slide | S / ↓ | Swipe Down | | Dodge right | D / → | Swipe Right |
| Pause | P / ESC | Pause pill | | | | |

## Repository layout

```
index.html          # Glassmorphism HUD, script tags (CDN three r128 + vendored passes)
game.js             # Engine, shaders, synth, physics (≈3,464 lines)
assets/ + public/   # DUPLICATED: GLTFLoader, postprocessing, 3 GLB models
MathRunner/         # UE5 C++ prototype (source only) + build instructions
FEATURE_PLAN.md     # Procedural design & feature plan (some checkboxes stale)
LICENSE             # MIT (sensation-emperor, 2026)
SECURITY.md / CONTRIBUTING.md / .github/  # Policy + CI + dependabot + issue template
```

## Documentation Index

README · [plan](plan.md) · [roadmap](roadmap.md) · [changelog](changelog.md) · [play-listing](play-listing.md) · [spec-start](spec-start.md) · [spec-data](spec-data.md) · [spec-ux](spec-ux.md) · [spec-delivery](spec-delivery.md) · [spec-visual](spec-visual.md) · [spec-errors](spec-errors.md) · [spec-i18n](spec-i18n.md) · [spec-backend](spec-backend.md) · [spec-ci](spec-ci.md) · [spec-engine](spec-engine.md) · [security](security.md) · [privacy-policy](privacy-policy.md) · [terms-of-service](terms-of-service.md) · [research-log](research-log.md) · [glossary](glossary.md) · [decisions](decisions.md) · [commits](commits.md)

## License

**MIT License** (© 2026 sensation-emperor) — see [LICENSE](LICENSE). Note: character GLB models are third-party assets with their own terms; the UE5 port is subject to Epic's EULA ([terms-of-service.md](terms-of-service.md) §3).