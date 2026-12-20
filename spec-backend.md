# Spec — Backend (`spec-backend.md`)

> Server-side aspects of `PCG_InfiniteRunner`. Short answer: **a pure client-side game — no backend exists.** This spec documents the boundary and the (near-zero) integration surfaces.

## 1. No backend, and why

| Aspect | State |
| --- | --- |
| Server | ❌ None — Vite dev server only (`pnpm dev`), static hosting afterwards |
| API / database | ❌ None |
| Accounts / sessions | ❌ None |
| Persistence | ❌ None (refresh resets; proposed localStorage is roadmap #6) |
| Netcode / multiplayer | ❌ Out of scope |

Everything runs in the browser tab: game loop, physics, generation, synthesis, HUD. `package.json` has exactly one devDependency (`vite ^5.4.14`).

## 2. The "backend-ish" surfaces that DO exist

1. **CDN dependencies at page load** — `three@0.128.0` (jsdelivr), Google Fonts (Outfit, JetBrains Mono). These are the only external services the game touches ([security.md](security.md) S3, [privacy-policy.md](privacy-policy.md) §2).
2. **UE5 C++ prototype** (`MathRunner/`) — a *compile-time* backend of sorts: C++ gameplay code (character, game-mode, platform) targeting Unreal Engine 5. It is **not** a server; it's a separate engine port with no shared code with the web game ([spec-delivery.md](spec-delivery.md) C6).

## 3. Future integration surfaces (proposed-only)

If the game ever needs persistence/leaderboards (roadmap #6/#7 are client-side-first):

- localStorage (offline, per-browser) — recommended first step, no backend.
- A tiny server (or static host + external leaderboard API) — **scope decision required**; would introduce accounts/privacy obligations ([privacy-policy.md](privacy-policy.md) §5).

## 4. Build tooling (the closest thing to a pipeline)

- `pnpm install && pnpm build` (Vite) → `dist/`; `pnpm preview` serves it.
- CI replicates exactly this ([spec-ci.md](spec-ci.md)); no deployment job exists (no hosting target).

## Related
- Delivery: [spec-delivery.md](spec-delivery.md) · CI: [spec-ci.md](spec-ci.md) · Privacy: [privacy-policy.md](privacy-policy.md)