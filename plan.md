# Plan — `PCG_InfiniteRunner`

> Scope, objectives, boundaries, and per-requirement status for the procedural infinite-runner. The repo has two tracks: **web game (primary)** and **UE5 C++ port (secondary prototype)** — the plan treats them as separate deliverables with separate statuses.

## 1. Original vision

From `FEATURE_PLAN.md`: "ALL assets, geometry, shaders, biomes, sound effects, and music are procedurally generated in real-time using mathematical algorithms" — a browser infinite-runner with zero external modeling/texture/audio pipeline. The repo then added a secondary ambition: porting the runner to Unreal Engine 5 in C++.

## 2. Objectives

1. Deterministic, seeded procedural generation (track, obstacles, items).
2. Real-time GLSL materials/biomes + post-processing, all procedural.
3. Full Web Audio synthesis (SFX + 4-genre adaptive soundtrack), no audio files.
4. Tight arcade loop: 3 lanes, jump/slide/dodge, power-ups, modes.
5. Polished HUD (glassmorphism) + mobile touch + desktop keyboard.
6. Secondary: functional UE5 C++ port skeleton.

## 3. Boundaries

**In scope:** web game systems, UE5 prototype source, docs.

**Out of scope:** multiplayer, cloud saves/accounts, monetization, native app packaging, full UE5 production game, licensed commercial asset pipelines (the 3 GLB characters already shipped are an acknowledged exception).

## 4. Requirements & status

Legend: ✅ works · ⚠️ partial/defective · ❌ absent · 🔬 proposed. All claims source-verified unless marked.

| # | Requirement | Web game | UE5 port |
| --- | --- | --- | --- |
| R1 | Seeded deterministic generator (LCG + Perlin) | ✅ `SeedEngine` (LCG 1103515245/12345 mod 2³¹) + `perlinNoise` | ⚠️ skeleton only |
| R2 | 3-lane track + obstacles (5 types) + items | ✅ obstacle/type + item-pattern generators seeded | ⚠️ platform code present (`MathRunnerPlatform.cpp`) |
| R3 | Biomes: 4 themes with palette transitions | ✅ `THEME_KEYS`, palette objects, 500m transitions | ❌ |
| R4 | Post-processing (UnrealBloom + composer) | ✅ vendored passes wired in index.html | ❌ |
| R5 | Procedural audio: 4 genres, synthesized | ✅ synthwave/darksynth/chiptune/zen note tables + BPM logic | ❌ |
| R6 | Power-ups (shield/magnet/2X/hyperdrive) | ⚠️ documented in FEATURE_PLAN; power-up state wiring present in game.js (20K+ refs) | ❌ |
| R7 | Game modes (Classic/Time Attack/Zen) | ⚠️ mode state + zen track switching present; Time-Attack countdown not fully verified | ❌ |
| R8 | Controls: desktop keys + mobile swipes | ✅ key map + gesture handling in HUD | ❌ |
| R9 | Character selection with 3 GLB models | ✅ loader + fallback path | ❌ |
| R10 | Shareable seed codes | ❌ (FEATURE_PLAN unchecked) | ❌ |
| R11 | localStorage high-score persistence | ❌ (no localStorage in game.js; checkbox stale) | ❌ |
| R12 | Parametric player avatars | ❌ (FEATURE_PLAN unchecked) | ❌ |
| R13 | MIT LICENSE | ✅ | ✅ (repo-wide) |
| R14 | CI build | ⚠️ exists (`pnpm install && pnpm build`), **flaky on main**, latest green | ❌ no UE build job |
| R15 | Dependency hygiene | ⚠️ vite only in package.json; **three r128 via CDN, unpinned, no SRI**; assets duplicated in public/ | ❌ n/a |
| R16 | Security policy + CONTRIBUTING | ✅ SECURITY.md, CONTRIBUTING.md, issue template | ✅ |
| R17 | Buildable/verifiable by others | ✅ `pnpm dev` (needs internet for CDN/fonts) | ❌ requires UE5 editor (Epic EULA) |
| R18 | Docs accurate (FEATURE_PLAN checkboxes) | ⚠️ two stale checkboxes (Bloom is actually wired; localStorage is not) | ⚠️ BUILD_INSTRUCTIONS present |

## 5. Functional summary

**Web (primary):** shipped and feature-dense — seeded generation, shaders, synth audio, HUD, touch, characters. Two FEATURE_PLAN gaps (seed codes, high scores) + one stale checkbox (Bloom) — the rest of the plan is implemented.

**UE5 (secondary):** source-only skeleton — character/game-mode/platform C++ committed; requires the Unreal editor to build; not verifiable here ([spec-delivery.md](spec-delivery.md) C6).

## 6. Success criteria for "complete documentation"

All 22 files on `main`; web-vs-UE5 status separation explicit; CDN/duplication/flaky-CI caveats evidenced; FEATURE_PLAN checkboxes corrected; nothing claimed beyond source inspection.

## 7. Related

- [roadmap.md](roadmap.md) · [spec-engine.md](spec-engine.md) (generation/synth) · [spec-ci.md](spec-ci.md) (run evidence) · [security.md](security.md) (CDN)