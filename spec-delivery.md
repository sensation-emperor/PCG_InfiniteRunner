# Spec — Delivery (`spec-delivery.md`)

> How `PCG_InfiniteRunner` is delivered: a **static web game** (any static host) plus a **source-only UE5 prototype**. Both paths documented with their real constraints.

## 1. Web delivery model

| Aspect | State |
| --- | --- |
| Distribution | GitHub source (`sensation-emperor/PCG_InfiniteRunner`, public, `main`) |
| Run | `pnpm install && pnpm dev` (dev) / `pnpm build && pnpm preview` (prod) |
| Hosting | None configured — **any static host** can serve `dist/` (no server code) |
| Releases/tags | None yet (no tags; `package.json` version 1.0.0) |
| Runtime constraints | **Internet required** (three.js CDN + Google Fonts) until roadmap #1 vendors deps |

## 2. UE5 port delivery

- `MathRunner/` is **C++ source only**: `.uproject`, config INIs, `Source/` (Build.cs/Target.cs, Character 7 KB, GameMode 7.7 KB, Platform 9.5 KB), README + BUILD_INSTRUCTIONS.
- Building requires the **Unreal Engine 5 editor** (Epic EULA applies, incl. source-deep terms); compiled binaries are gitignored (`Binaries/`, `Build/`, `Intermediate/`).
- **Not buildable/verifiable in this restoration** (no UE install; remote-first) — the port is a *prototype skeleton* whose compile status is unverified ([plan.md](plan.md) R17).
- Note: `MathRunner/Config/` has only DefaultEngine.ini + DefaultGame.ini and a `Content/Core/PlatformTypes.txt` — no game content beyond C++.

## 3. Distribution options (proposed)

| Route | When | Notes |
| --- | --- | --- |
| GitHub Pages / static host for `dist/` | Any time after roadmap #1 (offline-capable build) | Simplest; no backend ([spec-backend.md](spec-backend.md)) |
| itch.io / game portals | After seed codes + high scores (roadmap #6–7) | Static export works |
| UE5 packaged build | Only if the port matures (decision, roadmap #10) | Epic's distribution rules apply |

## 4. Reproducibility

- `pnpm-lock.yaml` committed ✅; but CI doesn't use `--frozen-lockfile` → drift risk ([spec-ci.md](spec-ci.md)).
- `assets/` duplication doubles repo size without build value (roadmap #2).
- Runtime deps unpinned (CDN URL-pinned three r128 — pinned but ancient; no SRI).

## 5. Delivery checklist (future release)

- [ ] Vendor three.js + fonts or add SRI (roadmap #1)
- [ ] Dedupe assets; attribute GLBs (roadmap #2/#5)
- [ ] CI stable + `--frozen-lockfile` (roadmap #3)
- [ ] Seed codes + high scores (roadmap #6–7)
- [ ] Tag v1.1.0 + release notes with `dist/` uploaded (or Pages deploy)

## Related
- Run: [spec-start.md](spec-start.md) · CI: [spec-ci.md](spec-ci.md) · Security of CDN: [security.md](security.md) S3