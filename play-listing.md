# Play Listing (`play-listing.md`)

> Showcase listing for `PCG_InfiniteRunner` (Math Runner) — a rare portfolio piece: **MIT-licensed, policy-complete, and genuinely procedural** (geometry, shaders, and music synthesized at runtime).

---

## Catalog entry

| Field | Value |
| --- | --- |
| **Title** | PCG_InfiniteRunner (Math Runner) |
| **Repo** | `sensation-emperor/PCG_InfiniteRunner` (public) |
| **Tagline** | A three.js infinite runner where geometry, shaders, biomes, and a 4-genre soundtrack are all generated mathematically at runtime. |
| **Type** | Web game (primary) + UE5 C++ prototype (side-track) |
| **Stack** | Three.js (r128 CDN) · Web Audio API · Vite + pnpm · vanilla JS · GLSL · UE5 C++ |
| **License** | ✅ MIT (with GLB-asset caveats) |
| **Status** | Feature-complete per plan (except seed codes + persistence); CI green on latest run, flaky historically |
| **Runs** | `pnpm install && pnpm dev` — requires internet (CDN three.js + Google Fonts) |

### Short description (catalog blurb)

> Jump, slide, and dodge through a never-ending procedurally generated world: deterministic LCG + Perlin tracks with 5 obstacle types, four shifting visual biomes (Neon Cyberpunk, Synthwave Sunset, Matrix Wireframe, Deep Void), UnrealBloom post-processing, three selectable rigged characters, and a **fully synthesized 4-genre soundtrack** (synthwave, darksynth, chiptune, zen) with no audio files in the repo. A secondary Unreal Engine 5 C++ port (`MathRunner/`) shows the same ideas in engine form.

### What it demonstrates

- **Real-time procedural EVERYTHING** — track geometry, obstacles, shaders, particles, and adaptive music generated mathematically (the characters are the only shipped assets).
- **Deterministic design** — a seeded LCG + Perlin means identical seeds produce identical worlds (replay/speedrun-ready once seed codes ship).
- **Zero-audio-pipeline music** — note tables + Web Audio synthesis across genres, BPM-synced to gameplay.
- **Full portfolio hygiene** — MIT license, SECURITY.md, CONTRIBUTING, issue template, Dependabot, CI, and now a complete 22-file doc system (rare in this portfolio).

### Honest caveats

- **Requires internet** (three.js r128 from jsdelivr, no SRI; Google Fonts) — fixes planned (roadmap #1).
- **~11 MB of duplicated assets** (`assets/` ≡ `public/`) — roadmap #2.
- **CI flaky on main** (same commit → mixed results; latest green) — roadmap #3.
- **No persistence or seed sharing yet** (localStorage/seed codes are plan items) — roadmap #6–7.
- Character GLBs are third-party models (attribution planned); UE5 port is source-only under Epic's EULA.

### What it is NOT

- Not a multiplayer/online game; not monetized; not a commercial product.

---

## Guided demo (≈5 min)

```bash
git clone https://github.com/sensation-emperor/PCG_InfiniteRunner.git && cd PCG_InfiniteRunner
pnpm install && pnpm dev        # open the printed URL (needs internet)
```

- Play: SPACE jump, S slide, A/D dodge, P pause; swipes on mobile.
- Watch the biome shift every 500 m and the music change with the track/mode.
- Inspect determinism: same default seed `123456` → same world each load (until refresh—which re-rolls nothing since the seed is fixed).
- Open DevTools → Sources → `game.js` to see the synth note tables (l.634–642) and the LCG (`SeedEngine`).

## Talking points

1. **"What is it?"** — A browser game whose entire asset pipeline (except characters) is math: geometry, GLSL, and music.
2. **"What's interesting?"** — Deterministic seeded worlds, 4-genre runtime synth, and a surprising UE5 C++ port in the same repo.
3. **"What's the catch?"** — CDN-bound three.js r128 without SRI, duplicated 11 MB of assets, flaky CI, no persistence — all documented with evidence and fixed in order ([roadmap.md](roadmap.md)).
4. **"What's next?"** — Vendor the engine (offline), dedupe assets, stabilize CI, then ship seed codes + high scores.

## Media & assets

- No screenshots/recordings bundled. The game itself is the media; add a Playable/GIF link to the catalog once hosted (roadmap Phase 2, GitHub Pages option in [spec-delivery.md](spec-delivery.md)).

## Related
- Overview: [README.md](README.md) · Engine: [spec-engine.md](spec-engine.md) · CI: [spec-ci.md](spec-ci.md)
- Caveats: [security.md](security.md), [spec-data.md](spec-data.md)