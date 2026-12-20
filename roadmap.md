# Roadmap — `PCG_InfiniteRunner`

> Sequenced improvements for the web game (primary) and the UE5 port (secondary). Order: reliability & honesty first, features second — the game is feature-complete per its plan; the gaps are mostly hygiene.

## Phase 1 — Web reliability & hygiene (do first)

| # | Item | Plan ref | Notes |
| --- | --- | --- | --- |
| 1 | **Upgrade Three.js off the CDN** — pin `three` (and `@types`) in `package.json` (current r18x) and import it in `game.js` as a module; or keep CDN but add **SRI** (`integrity` + `crossorigin`) and bump off r128 (2021) | R15, C1 | Removes the internet requirement for the engine and the supply-chain risk; r128 predates many fixes |
| 2 | **Vendor or dedupe assets** — delete `assets/` or `public/` duplication (choose one canonical tree) | C2 | ~5.6 MB×2 of identical GLBs/JS currently committed |
| 3 | **Stabilize CI** — investigate main-flakiness (a44bd57 → ❌❌ then ✅) and Dependabot vite PR failure; add `pnpm-lock.yaml` integrity (`--frozen-lockfile`) | R14 | Evidence in [spec-ci.md](spec-ci.md) |
| 4 | **Fix FEATURE_PLAN checkboxes** — mark Bloom ✅ (it IS wired), keep seed-codes/high-scores/avatars ❌, add a "known gaps" section | R18 | Doc accuracy |
| 5 | **Document model provenance** — add an ATTRIBUTIONS note for robot/soldier/xbot GLBs (Mixamo-style rigs; confirm license) | C5 | Legal hygiene under MIT repo license |

## Phase 2 — Gameplay completion (small, in-scope)

| # | Item | Notes |
| --- | --- | --- |
| 6 | **localStorage high scores** — save top-5 + seed per run; “NEW BEST” flash. Matches FEATURE_PLAN intent (R11) |
| 7 | **Shareable seed codes** — encode `SeedEngine` seed → URL/base36 code; input field on HUD (R10) |
| 8 | **Time Attack polish** — verify 30s countdown + Chrono Shards path end-to-end (R7 partial) |
| 9 | **Parametric avatars** — replace GLB dependency with procedural meshes for at least one avatar (R12; reduces third-party surface) |

## Phase 3 — UE5 port (secondary; decision required)

| # | Item | Notes |
| --- | --- | --- |
| 10 | **Declare intent** — decide whether MathRunner is a demo-of-skills or a product track (ADR-003) |
| 11 | **CI for UE** — requires self-hosted/licensed runner; at minimum add a `uproject` JSON lint + header syntax check |
| 12 | **Build instructions accuracy** — validate `BUILD_INSTRUCTIONS.md` against UE5.x versions |

## Deferred (out of scope unless decided)

- Multiplayer, accounts/cloud saves, mobile app packaging, monetization, full UE5 production.

## Dependency view

```
Phase 1 (CDN/dedupe/CI/doc accuracy) ──► Phase 2 (gameplay completion)
        └── (decision) ──► Phase 3 (UE5 track)
```

## Related
- [plan.md](plan.md) R-table · [spec-ci.md](spec-ci.md) · [spec-delivery.md](spec-delivery.md) · [decisions.md](decisions.md)