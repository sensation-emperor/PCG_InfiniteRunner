# Glossary (`glossary.md`)

> Terms used across the `PCG_InfiniteRunner` documentation, defined as used here.

## Generation & engine

- **PCG (procedural content generation)** — runtime generation of content by algorithm; this project's thesis ([plan.md](plan.md) §1).
- **Seed / SeedEngine** — a number seeding the deterministic LCG (`x = (x·1103515245+12345) & 0x7fffffff`); default `123456`; no UI yet (R10) ([spec-engine.md](spec-engine.md) §2).
- **LCG (linear congruential generator)** — the minimal-standard PRNG class used; deterministic, not cryptographic ([spec-engine.md](spec-engine.md) §2).
- **Perlin noise** — gradient-noise function in `MathUtils` used for terrain/organic variety ([spec-engine.md](spec-engine.md) §1).
- **Biome / THEME_KEYS** — one of cyberpunk/synthwave/matrix/void color-and-fog themes, transitioned every 500 m ([spec-engine.md](spec-engine.md) §4).
- **GLSL shader** — GPU program; fresnel rim (1−N·V)^p and UV-grid materials used ([spec-visual.md](spec-visual.md) §2).
- **UnrealBloomPass / EffectComposer** — vendored post-processing modules giving the neon glow; implemented despite the stale FEATURE_PLAN checkbox ([spec-data.md](spec-data.md) §3).
- **Web Audio API / synth** — browser audio synthesis; 4 tracks with note tables (synthwave, darksynth, chiptune, zen) ([spec-engine.md](spec-engine.md) §6).

## Gameplay

- **3-lane runner** — lane-based jump/slide/dodge arcade loop ([spec-ux.md](spec-ux.md) §1).
- **Power-ups** — shield (15 s), coin magnet (12 s), 2× multiplier (12 s), hyperdrive (6 s, 2.2×) ([spec-engine.md](spec-engine.md) §8).
- **Modes** — classic/time-attack/zen; zen swaps music to pads ([spec-engine.md](spec-engine.md) §8).
- **GLB** — glTF binary model format; the 3 character files are the non-procedural exceptions ([spec-data.md](spec-data.md) §2).
- **Glassmorphism** — the HUD's translucent-blur aesthetic ([spec-visual.md](spec-visual.md) §1).

## Project status

- **MathRunner/** — the UE5 C++ prototype track (source-only; Epic EULA) ([spec-delivery.md](spec-delivery.md) §2).
- **Stale checkbox** — FEATURE_PLAN items whose checked state doesn't match code (Bloom ✅ actually implemented; localStorage ❌ genuinely absent) ([spec-data.md](spec-data.md) §3).
- **Duplicated asset trees** — `assets/` ≡ `public/` (~11 MB) ([spec-data.md](spec-data.md) §2).
- **Flaky CI** — same commit → mixed results (verified run data) ([spec-ci.md](spec-ci.md) §2).
- **SRI** — subresource integrity hash; absent on the three.js CDN tag ([security.md](security.md) S2).
- **Implemented / Defective / Absent / Proposed** — shared status vocabulary ([plan.md](plan.md) §4).

## Related
- Deep dives: [spec-engine.md](spec-engine.md), [spec-ci.md](spec-ci.md), [security.md](security.md)
- Evidence: [research-log.md](research-log.md) · Decisions: [decisions.md](decisions.md)