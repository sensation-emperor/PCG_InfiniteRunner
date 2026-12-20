# Spec — Data (`spec-data.md`)

> Data model of `PCG_InfiniteRunner`: generation state, in-repo assets, runtime persistence (none yet), and privacy classification.

## 1. Runtime state

| State | Type | Notes |
| --- | --- | --- |
| Seed | number (default `123456`) | Owned by `SeedEngine`; `reset()` restores; no UI persistence |
| Theme | string key | `THEME_KEYS` (cyberpunk/synthwave/matrix/void), transitions every 500 m |
| Audio track | string key | synthwave/darksynth/chiptune/zen; `selectedTrack` init `'synthwave'` |
| Mode | 'classic'/'timeattack'/'zen' | `mode === 'zen'` switches track + pads |
| Score/run state | in-memory | No persistence (no `localStorage` anywhere in game.js) |

## 2. In-repo assets (the non-procedural exceptions)

| Asset | Size | Copies | Purpose |
| --- | --- | --- | --- |
| `robot.glb` | 464 KB | 2 (assets/ + public/) | Character A |
| `soldier.glb` | 2.16 MB | 2 | Character B |
| `xbot.glb` | 2.93 MB | 2 | Character C |
| `GLTFLoader.js` + 6 postprocessing JS | ~120 KB total | 2 (assets/ + public/) | Loader + Bloom/composer passes |

≈ **11.2 MB duplicated** across the two trees (C2). Provenance: Mixamo-style rigged characters (names match Mixamo catalog conventions) — **third-party license terms apply**; attribution recommended under the repo's MIT license (roadmap #5). They contradict the "zero asset pipeline" claim for characters (C5).

## 3. FEATURE_PLAN data commitments vs reality

| FEATURE_PLAN item | Checkbox | Reality (source) |
| --- | --- | --- |
| Web-based pure procedural pipeline | [x] | ✅ |
| Multi-mode runner (Classic/Time Attack/Zen) | [x] | ⚠️ plumbing verified; time-attack countdown not verified end-to-end |
| Power-up suite | [x] | ⚠️ state wiring present |
| 4-biome transitions | [x] | ✅ |
| Web Audio polyphonic synth | [x] | ✅ (4 tracks, note tables) |
| Glassmorphism HUD + touch | [x] | ✅ |
| Shareable seed codes | [ ] | ❌ absent |
| localStorage high scores | [ ] | ❌ absent (checkbox genuinely unchecked — consistent) |
| Parametric avatars | [ ] | ❌ absent |
| WebGL Bloom | [ ] | ✅ **actually implemented** (UnrealBloomPass wired) — stale checkbox |

## 4. Persistence & privacy

- **No persistence**: nothing written to disk/browsers; runs are ephemeral (refresh = reset, same seed → same world).
- **No personal data** collected; no accounts; no analytics.
- **Network egress**: three.js r128 from jsdelivr + Google Fonts (`fonts.googleapis.com`/`gstatic`) at page load — reveals IP to CDNs; game **requires internet** ([privacy-policy.md](privacy-policy.md), C1).

## 5. Data-quality notes

- LCG quality: minimal-standard LCG suffices for game variety, not for cryptography/statistics — fine (and deterministic by design).
- Perlin numerics are hand-rolled; visual quality target, not scientific.
- No save/settings schema exists; adding high scores (#6) introduces the first persistent schema — keep it versioned (`mathrunner.save.v1`).

## Related
- Engine: [spec-engine.md](spec-engine.md) · Privacy: [privacy-policy.md](privacy-policy.md) · Assets fix: [roadmap.md](roadmap.md) #2/#5