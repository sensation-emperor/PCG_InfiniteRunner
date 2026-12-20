# Spec — CI (`spec-ci.md`)

> CI for `PCG_InfiniteRunner`: a single build workflow with **documented flakiness** on main (verified run data) and one failing Dependabot PR. The UE5 track has no CI.

## 1. The workflow (`.github/workflows/ci.yml`)

```yaml
on: push/PR to main
jobs.build: ubuntu-latest
  checkout@v4 → pnpm/action-setup@v4 → setup-node@v4 (node 20, cache pnpm)
  run: pnpm install && pnpm build
```

Single job, no tests (the project has no test suite), no lint job, no `--frozen-lockfile`.

## 2. Run evidence (fetched 2026-12-20)

| Run | Head | Branch | Result |
| --- | --- | --- | --- |
| 50333710312 | `a44bd57` | main | ✅ (latest) |
| 50292124681 | `a44bd57` | main | ❌ |
| 50292109710 | `a44bd57` | main | ❌ |
| 50292095956 | `3bc321a` | main | ✅ |
| 50291859313 | `0609c71` | main | ✅ |
| 50291852585 | `0609c71` | main | ❌ |
| 50291852413 | `0609c71` | main | ✅ |
| 50292258355 | `242694d` | dependabot/npm_and_yarn/vite-8.4.4 | ❌ |

**Finding:** same commit → mixed results (`a44bd57`: ❌❌ then ✅; `0609c71`: ✅❌✅). Flakiness on main is verified; the *cause* is not (log text not retrievable for this workflow under the current token — zip 415 issue, same as repo 21). Hypotheses ranked: (a) pnpm install variability (no frozen lockfile → mutable resolution), (b) CDN-dependent build steps if `vite build` inlines nothing but fetches (three is CDN-at-runtime, build shouldn't fetch — so (a) leads), (c) runner resource limits on big GLB copying.

## 3. What CI should become (roadmap #3)

1. `pnpm install --frozen-lockfile` — deterministic installs.
2. Add `pnpm lint` (eslint) + a **smoke test** — import `game.js` modules under Node with mocked THREE, or a Playwright canvas-open check (proposed; adds value against E1/E2 regressions).
3. Pin node via `.nvmrc`/`engines`; keep pnpm/action-setup pinned.
4. Investigate the vite-8.4.4 Dependabot failure and set compatible range or update.

## 4. UE5 CI (roadmap Phase 3)

Not feasible on hosted runners (Unreal licensing + build farm). Minimal: JSON-schema lint the `.uproject` on PRs (cheap, catches hand-edit breakage); full compile only on an owner machine.

## 5. Success criteria

3 consecutive green runs on the same commit; Dependabot PRs green on sound bumps; `pnpm install --frozen-lockfile && pnpm build` reproduces locally and in CI.

## Related
- Build failures: [spec-errors.md](spec-errors.md) §2 · Delivery: [spec-delivery.md](spec-delivery.md) · Roadmap: [roadmap.md](roadmap.md) #3