# Changelog — `PCG_InfiniteRunner`

> Keep a Changelog format, commit-dated. "Unreleased" = this documentation restoration.

## [Unreleased] — Documentation restoration + verification (2026-12)

### Added
- Full **22-file documentation system** (README expanded, plan, roadmap, 11 specs, security/privacy/terms, research-log, glossary, decisions, commits, play-listing, changelog).
- **Verification records:** CI run data (flaky on `main`), asset-duplication inventory (~11 MB), CDN/no-SRI finding (three r128), FEATURE_PLAN checkbox audit (Bloom stale-✅, high-scores genuinely ❌), UE5 source-only status.

### Changed
- **README** — preserved the (accurate) architecture/capabilities; added verified-caveats table (C1–C6), corrected quickstart notes (internet required), docs index, and clarified the "zero-asset pipeline" scope (characters are the exception).
- **FEATURE_PLAN.md** — **not modified** (docs-only policy); its stale checkbox is flagged in [spec-data.md](spec-data.md) and scheduled in [roadmap.md](roadmap.md) #4 instead.

### Notes
- No source code modified.
- The December 2026 commits (PR #4 + CONTRIBUTING/SECURITY/template/dependabot/CI) predate this restoration and remain as committed, flakiness and all ([spec-ci.md](spec-ci.md)).

---

## [2026-12-18] — Portfolio grooming

- PR #4: README showcase (MIT badge, architecture, controls). Added CONTRIBUTING.md, SECURITY.md, bug-report template, dependabot.yml, CI (pnpm build).

## [2026-08-17/22] — Web game maturity & UE port

- PR #2 `e2c803b`: "Implement Math-Based 3D Infinite Runner with Procedural Assets" (web core).
- PR #3 `f6f514d`: "Convert web runner to Unreal Engine infinite runner…" (MathRunner/).
- `993293c`/`db91be4` (2026-08-22): "updates" — last code movement; web game frozen thereafter.

## [2026-06-28] — Inception

- `d49f82f` skeleton; PR #1 `c6a0d4a` "Seed-Based Unreal Engine Endless Runner Generator Core" — note: **the repo began as a UE generator** before the web game existed.

## History summary

| Date | Theme |
| --- | --- |
| 2026-06-28 | UE-seed generator core (repo origin) |
| 2026-08-17 | Web game implementation + UE5 port |
| 2026-08-22 | Last code updates (web frozen) |
| 2026-12-18 | Grooming: README/CI/security/contributing |
| 2026-12 | *(this)* 22-file documentation system |

For commit-level detail: [commits.md](commits.md). Forward plan: [roadmap.md](roadmap.md).