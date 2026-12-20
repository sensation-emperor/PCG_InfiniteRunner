# Research Log (`research-log.md`)

> Evidence trail for `PCG_InfiniteRunner`. Part A = primary-source audit. Part B = web research. Part C = conclusions; Part D = limits.

## Part A — Primary-source audit (remote, via GitHub API)

### A.1 Repository shape
- Public (`sensation-emperor/PCG_InfiniteRunner`), `main`, created 2026-06-28; languages: JavaScript 365 KB (game.js 124 KB / 3,464 lines; index.html 26 KB / 759 lines), C++ 33 KB (MathRunner/), plus GLBs.
- Assets: `assets/js/GLTFLoader.js` + 6 postprocessing modules; `assets/models/` 3 GLBs (robot 464 KB, soldier 2.16 MB, xbot 2.93 MB) — **duplicated verbatim in `public/`** (~11 MB total duplication).
- MathRunner/: .uproject, Config INIs, `Content/Core/PlatformTypes.txt`, Source/ (Build/Target files, MathRunnerCharacter 7 KB, MathRunnerGameModeBase 7.7 KB, MathRunnerPlatform 9.5 KB), README + BUILD_INSTRUCTIONS.
- Policy: MIT LICENSE (2026 sensation-emperor), SECURITY.md, CONTRIBUTING.md, ISSUE_TEMPLATE/bug_report.yml, dependabot.yml (npm), ci.yml (pnpm build).
- Commits: 13 visible; web code frozen since 2026-08-22; 2026-12-18 = docs/CI/policy only.

### A.2 Verified code facts (game.js / index.html)
- `MathUtils` (lerp/clamp/smoothstep/lerpColor/perlinNoise) + `SeedEngine` LCG (`1103515245`, `+12345`, `& 0x7fffffff`; default seed 123456; `reset()`).
- `THEME_KEYS = ['cyberpunk','synthwave','matrix','void']`; synthwave palette `#FF6B9D`/`#FF9A56`; biome transition at 500 m.
- Audio: `AudioContext || webkitAudioContext`; tracks synthwave/darksynth/chiptune/zen with note tables (darksynth bass 43.65–51.91 Hz; chiptune C-arpeggio at 138 BPM; zen C-pentatonic pads); BPM logic (124/128/138).
- GLTFLoader guard → `gltfLoader = null` fallback; model load at l.1435.
- Obstacles: `randRange(0,5)` → 5 types; lane `randRange(0,2)`; z-offset `randRangeFloat(-6,6)`; items `randRange(3,5)` per pattern, 3 patterns.
- Script tags: `three@0.128.0` from jsdelivr (**no integrity attribute**), then vendored assets/js files, then game.js.
- **No `localStorage` usage anywhere in game.js**; no mute button; no seed UI.
- package.json: only devDependency `vite ^5.4.14`; `"type": "module"`; scripts dev/build/preview; MIT.

### A.3 CI run evidence (2026-12-20)
- `a44bd57` (main): ❌ 50292124681, ❌ 50292109710, ✅ 50333710312 (latest) — **same-head flakiness**.
- `0609c71`: ✅ 50291852413, ❌ 50291852585, ✅ 50291859313.
- `3bc321a`: ✅; Dependabot `vite-8.4.4` PR: ❌ 50292258355.
- Failure text not retrievable (logs endpoint 415 under token) — hypotheses in [spec-ci.md](spec-ci.md).

## Part B — Web research (1 round)

- **three.js releases / current** — https://github.com/mrdoob/three.js/releases and https://threejs.org (current ≈ r187) — r128 is a 2021 line; the repo pins a 5-year-old engine.
- **cdnjs three.js r128** — https://cdnjs.com/libraries/three.js/r128 — community CDN listing confirms r128 vintage.
- **Mixamo** — https://www.mixamo.com/ — the character-catalog ecosystem (robot/soldier/xbot naming matches Mixamo conventions); asset licensing per source: "free for commercial use" per seeles guide (https://www.seeles.ai/resources/blogs/free-3d-game-assets-ai-workflow-2026) — still needs an in-repo attribution record.
- **Unreal Engine licensing** — https://www.unrealengine.com/license — EULA terms (5% royalty over $1M for games; other terms for non-game) — governs the MathRunner/ track.
- Web Audio/game-audio synthesis — GitHub topics context only; implementation verified from source (note tables, BPM logic) rather than tutorials.

## Part C — Conclusions applied

1. The web game is feature-dense and mostly matches its own plan; the two gaps are seed codes + persistence; the Bloom checkbox is stale.
2. CI flakiness is real (same-head mixed results) — stabilize before trusting badges.
3. CDN pins (r128, no SRI) + duplicated assets + unattributed GLBs are the top hygiene items.
4. UE5 track is a source-only skeleton under Epic's EULA; unverifiable here.

## Part D — Limits

- Remote-first: no browser/GPU run; shader/audio/character behavior claims are source-based.
- CI failure text unavailable; flakiness verified, causes hypothesized.
- UE5 build not executable; compile status unknown.

## Related
- Findings land in: [spec-engine.md](spec-engine.md), [spec-ci.md](spec-ci.md), [security.md](security.md), [roadmap.md](roadmap.md)