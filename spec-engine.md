# Spec — Engine (`spec-engine.md`)

> The procedural systems of `PCG_InfiniteRunner` — generation, synthesis, audio, and modes — traced to `game.js` (≈3,464 lines) and `FEATURE_PLAN.md`. Claims are source-verified unless marked.

## 1. Math utilities & noise (`MathUtils`)

- `lerp`, `clamp`, `smoothstep`, `lerpColor` — standard helpers; `lerpColor` uses `THREE.Color.lerp` (needs the global THREE).
- `perlinNoise(x, y, z)` — a 3D Perlin implementation (source-verified existence; numeric quality not re-tested).

## 2. Seed engine (`SeedEngine`) — determinism core

```js
class SeedEngine {
  constructor(seed = 123456) { … }
  initialize(seed) { … }
  next()  { this.seed = (this.seed * 1103515245 + 12345) & 0x7fffffff; return this.seed / 0x7fffffff; }
  reset() { this.seed = this.initialSeed; }
}
```

- Classic **LCG** (minimal standard generator constants) → deterministic runs for a given seed. `randRange`, `randRangeFloat` built on `next()`.
- Default seed `123456`; no UI for entering seeds yet (R10 — shareable seed codes ❌).

## 3. Track & obstacle generation

- 3-lane geometry with `SeedEngine.randRange(0, 2)` lanes and `randRangeFloat(-6, 6)` z-offsets for obstacles; **5 obstacle types** switch on `randRange(0, 5)` (source-verified).
- Collectibles: `randRange(3, 5)` items per pattern, 3 pattern types, lane offsets.
- Sliding gates, laser gantries, helix gates, ramps per FEATURE_PLAN §1.2 (mesh-level behaviors not all individually re-verified).

## 4. Biomes (`THEME_KEYS = cyberpunk | synthwave | matrix | void`)

- Palette objects in `game.js` (e.g. synthwave: coral `#FF6B9D` → orange `#FF9A56`, per FEATURE_PLAN); 500m-based transitions with continuous fog/light/palette interpolation (source markers at l.134–169).
- Shader materials: fresnel rim (`(1 − N·V)^p`), procedural UV grid, time-modulated trig — per FEATURE_PLAN §2.1.

## 5. Post-processing

- Vendored `EffectComposer` + `UnrealBloomPass` + `RenderPass`/`ShaderPass`/`CopyShader`/`LuminosityHighPassShader` loaded from `assets/js/postprocessing/` (duplicated in `public/js/`); wired before `game.js` in `index.html` script order.
- ⚠️ FEATURE_PLAN still shows "WebGL Bloom post-processing pipeline" as an unchecked roadmap item — **stale checkbox**; Bloom is implemented (roadmap #4).

## 6. Procedural audio (Web Audio API)

- `window.AudioContext || window.webkitAudioContext` guard (l.653).
- **4 tracks** (l.634–642): `synthwave`, `darksynth` (sub-bass figures incl. F1/G1/‑#1 43.65–51.91 Hz), `chiptune` (C-major arpeggios at 138 BPM), `zen` (C-pentatonic pads, 261.63→523.25 Hz); base BPMs: chiptune 138, darksynth 128, others 124.
- Ambience per mode: `mode === 'zen'` → lush chord pads (l.739).
- Velocity-synced elements (bass arp per FEATURE_PLAN §3.2); SFX list (jump sweep, pentatonic coin chime, shield shockwave, filter sweeps, noise burst) per §3.1.

## 7. Characters & loading

- `gltfLoader = (typeof THREE !== 'undefined' && THREE.GLTFLoader) ? new THREE.GLTFLoader() : null` — **graceful fallback** if the vendored loader isn't loaded (l.1315).
- `load` at l.1435 for `robot.glb`/`soldier.glb`/`xbot.glb`; models are the only non-procedural assets (C5).

## 8. Modes & power-ups

- Mode plumbing: `mode === 'zen'` selects the zen track (l.698–699); power-up suite (Shield 15s, Magnet 12s, 2X 12s, Hyperdrive 6s w/ 2.2× speed + invulnerability) per FEATURE_PLAN §5 — state wiring present; full end-to-end behavior (e.g. Time-Attack countdown) not re-verified at runtime (remote-first).

## 9. Known engine gaps (mapped to roadmap)

| Gap | Roadmap |
| --- | --- |
| No seed input/share UI (default 123456 only) | #7 |
| No localStorage persistence | #6 |
| Time Attack countdown path unverified | #8 |
| GLBs are the only external assets | #5, #9 |

## Related
- Audio/visual layers: [spec-visual.md](spec-visual.md) · Data: [spec-data.md](spec-data.md) · Failures: [spec-errors.md](spec-errors.md)