# Decisions (`decisions.md`)

> Architecture/decision records for `PCG_InfiniteRunner`. Status: ✅ Accepted · ⏳ Pending · 🔬 Proposed.

## ADR-001 — Web build is primary; UE5 is a side-track
- **Status:** ✅ Accepted
- **Context:** History shows the repo started UE-first, then the web game became the primary deliverable, then a UE5 port was re-added (`MathRunner/`).
- **Decision:** Treat the Three.js web game as the primary product; `MathRunner/` as a separate prototype track.
- **Consequences:** Docs/roadmap split the tracks explicitly; UE build CI is deferred (not feasible on hosted runners).

## ADR-002 — Deterministic seeded generation (LCG) over object-oriented randomness
- **Status:** ✅ Accepted
- **Context:** `SeedEngine` uses a minimal-standard LCG + Perlin.
- **Decision:** Keep the deterministic core; add seed-code sharing later (roadmap #7).
- **Consequences:** Reproducible worlds; trivial "replay same run" feature once seeds are exposable.

## ADR-003 — UE5 track intent (pending decision)
- **Status:** ⏳ Pending (roadmap #10)
- **Context:** `MathRunner/` is a source-only skeleton; unverified compile status; Epic EULA governs.
- **Options:** (a) grow it into the product track; (b) keep as a skills-demo; (c) archive it out of the repo (separate repo, or delete + git history reference).
- **Recommendation:** (b) for now — the web game is the story; revisit only with a real UE goal.

## ADR-004 — Third-party characters are an accepted exception to "100% procedural"
- **Status:** ✅ Accepted
- **Context:** 3 GLB rigs ship in-repo; the FEATURE_PLAN claims 0 MB asset overhead.
- **Decision:** Keep the GLBs (they're good demos) but document + attribute; the procedural claim applies to geometry/shaders/audio only.
- **Consequences:** Attribution file needed (roadmap #5); parametric avatars are a future option (roadmap #9).

## ADR-005 — CDN-runtime Three.js (current) → vendor or SRI (proposed)
- **Status:** 🔬 Proposed (roadmap #1)
- **Context:** r128 from jsdelivr, no SRI; game dead-offline; engine 5 years old.
- **Decision (proposed):** pin three in `package.json` and bundle via Vite (or add SRI + bump version).
- **Consequences:** Offline-capable build, current engine, no CDN trust anchor.

## ADR-006 — Persistence stays client-side (localStorage) when it lands
- **Status:** 🔬 Proposed (roadmap #6)
- **Context:** High scores + seed codes planned; no backend exists.
- **Decision (proposed):** localStorage under a versioned key (`mathrunner.save.v1`); no server.
- **Consequences:** No privacy regression; leaderboards would need a new decision.

## ADR-007 — CI truthfulness (frozen lockfile + smoke)
- **Status:** 🔬 Proposed (roadmap #3)
- **Context:** Flaky same-head runs; no frozen install; no tests.
- **Decision (proposed):** `pnpm install --frozen-lockfile`, pinned node, add a smoke/lint job.
- **Consequences:** Deterministic builds and a regression net for the game's bootstrap path.

## Decision index

| ADR | Topic | Status |
| --- | --- | --- |
| 001 | Web primary / UE side-track | ✅ |
| 002 | Deterministic seeded gen | ✅ |
| 003 | UE5 track intent | ⏳ |
| 004 | GLB exception + attribution | ✅ |
| 005 | Vendor/SRI three.js | 🔬 |
| 006 | localStorage persistence | 🔬 |
| 007 | CI truthfulness | 🔬 |

## Related
- [roadmap.md](roadmap.md) · [plan.md](plan.md) · [research-log.md](research-log.md)