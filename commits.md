# Commits (`commits.md`)

> History of `PCG_InfiniteRunner`, grounded in commit data. Use with [changelog.md](changelog.md) and [roadmap.md](roadmap.md).

## Headline

Two development waves: the **web game wave (2026-06~08)** and the **UE5 port wave (2026-08-17)**, plus **portfolio grooming (2026-12-18)**. The web game code has been frozen since ~2026-08-22; all of December's activity was docs/CI/policy.

## Commit-by-commit (visible history)

| Commit | Date | Theme |
| --- | --- | --- |
| `d49f82f` | 2026-06-28 | Initial commit (repo skeleton) |
| `c6a0d4a` | 2026-06-28 | PR #1 — "Seed-Based Unreal Engine Endless Runner Generator Core" (initially UE-centric!) |
| `e2c803b` | 2026-08-17 | PR #2 — "Implement Math-Based 3D Infinite Runner with Procedural Assets" (web game core) |
| `f6f514d` | 2026-08-17 | PR #3 — "Convert web runner to Unreal Engine infinite runner by implementing core UE5 framework" (the MathRunner/ port — note the repo evolved UE-first → web → UE again) |
| `993293c` / `db91be4` | 2026-08-22 | "updates" / merge — last code movement |
| `0609c71` | 2026-12-18 | PR #4 — README showcase (badge, architecture, controls) |
| `bbada7f`, `fa29f2d`, `8304224`, `3bc321a`, `a44bd57` | 2026-12-18 | CONTRIBUTING.md, SECURITY.md, issue template, dependabot.yml, CI (pnpm build) |

## Interesting narrative details

1. **The repo started UE-first** (`c6a0d4a`: "Seed-Based **Unreal Engine** Endless Runner…") then gained the web implementation (`e2c803b`) and then **re-added the UE port** (`f6f514d`) — so `MathRunner/` is both the origin story and a later port of the web game. The README treats the web build as primary; history shows the UE thread never left.
2. **December commits are infra-only** — the engine (game.js) is untouched since 2026-08-22; the CI added December 18 is the flaky one ([spec-ci.md](spec-ci.md)).
3. **FEATURE_PLAN.md date/author** — committed with the web implementation era; its stale Bloom checkbox ([spec-data.md](spec-data.md) §3) dates from before the post-processing pass landed.

## Observations for maintainers

1. **Two tracks, one repo** — web (frozen) and UE (skeleton, unverifiable remotely). Decide the UE track's fate (ADR-003).
2. **CI/Dependabot added one day, still unstable** — stabilize before trusting badges ([spec-ci.md](spec-ci.md)).
3. **Asset duplication** predates the December grooming — the dedupe is a clean, low-risk first PR (roadmap #2).

## Related
- What changed: [changelog.md](changelog.md) · Why it looks this way: [decisions.md](decisions.md) · Evidence: [research-log.md](research-log.md)