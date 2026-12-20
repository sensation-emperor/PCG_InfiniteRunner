# Spec — Errors (`spec-errors.md`)

> Failure behavior of `PCG_InfiniteRunner` — a client-side game, so "error handling" is mostly graceful degradation, plus build-time and CI failure modes.

## 1. Runtime failure inventory (source-verified)

| # | Failure | Behavior | Severity |
| --- | --- | --- | --- |
| E1 | Three.js CDN unreachable / blocked | `THREE` undefined → game.js's global-THREE code throws early; no fallback message verified | High — **game won't run offline** (C1) |
| E2 | GLTFLoader file missing | `gltfLoader = null` via the typeof guard → **characters skipped, game continues** ✅ | Low |
| E3 | AudioContext unavailable/blocked | Guarded (`window.AudioContext || webkitAudioContext`); silent no-audio mode | Low ✅ |
| E4 | Model load failure (404/network) | `gltfLoader.load` errors — no visible error UI verified (may console-only) | Low–Med |
| E5 | WebGL context unavailable (old GPU) | Canvas init failure — no fallback message verified | Medium |
| E6 | Font/CDN load failure | Falls back to system fonts (CSS stacks) ✅ | Low |
| E7 | Seed overflow / LCG edge | `& 0x7fffffff` masks — deterministic, safe | None ✅ |

## 2. Build/CI failures

- `pnpm install` fails → lockfile drift (no `--frozen-lockfile` in CI).
- `pnpm build` failures: **CI flakiness observed** — `a44bd57` → ❌❌ then ✅; `0609c71` → mixed; Dependabot `vite-8.4.4` PR ❌ ([spec-ci.md](spec-ci.md)).
- UE5 port: fails to compile without the Unreal editor; BUILD_INSTRUCTIONS.txt actions are manual. Not CI-covered (C6).

## 3. Error-handling gaps

| Gap | Fix (roadmap) |
| --- | --- |
| No visible "engine failed to load" screen (E1/E5) | #1 (vendor three) + add error overlay |
| No error surface for model-load failures (E4) | #5 (attribution + loader error UI) |
| No crash log / diagnostics (no localStorage even for telemetry — by design) | only if persistence lands (#6) |
| CI non-deterministic builds | #3 (`--frozen-lockfile`, pinned node) |

## 4. What "good" looks like here

A client game's error bar: playable offline (vendored deps), graceful no-model/no-audio/no-bloom ladder, visible error overlay with reload button, and deterministic CI. E1/E3/E2 are already partially met; E1 (CDN) is the only hard failure.

## Related
- Engine degradations: [spec-engine.md](spec-engine.md) §7 · CI: [spec-ci.md](spec-ci.md) · UX: [spec-ux.md](spec-ux.md)