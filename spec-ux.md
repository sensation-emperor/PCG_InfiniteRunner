# Spec — UX (`spec-ux.md`)

> Player experience of `PCG_InfiniteRunner` — controls, HUD, onboarding, and the gaps between the FEATURE_PLAN vision and playable reality.

## 1. Core loop

```
Start (seed 123456) → run 3 lanes → dodge obstacles / grab coins & power-ups
→ biome changes every 500 m → audio adapts to speed/mode
→ crash or pause → restart (same deterministic world until refresh… which restarts anyway)
```

## 2. Controls (both surfaces, source-verified)

| Action | Desktop | Mobile |
| --- | --- | --- |
| Jump | SPACE / W / ↑ | Swipe up |
| Slide | S / ↓ | Swipe down |
| Dodge | A/← · D/→ | Swipe left/right |
| Pause | P / ESC | Pause pill (HUD) |

`index.html` sets `touch-action: none` and `user-select: none` — mobile gestures own the canvas; viewport locks zoom (`maximum-scale=1.0, user-scalable=no`).

## 3. HUD (glassmorphism)

- Floating island top bar (64px pill, blur 20px, 9999px radius), character selector, score/coin/status elements (source-verified structure in `index.html` 759 lines).
- Theming via CSS custom properties (synthwave `#FF6B9D→#FF9A56` gradient default; cyber-cyan/magenta/gold/green accents).

## 4. UX strengths (source-inferred)

- **Clear** 4-way mobile gestures, prominent pause affordance.
- **Coherent aesthetic** — HUD matches biome palettes conceptually (same accent family).
- **Graceful degradations** — GLTFLoader fallback (no models → still runs); AudioContext guard (no audio → still runs).
- **Deterministic replay** — same seed = same world (nice for speedruns once seed codes land).

## 5. UX gaps

| # | Gap | Impact | Fix |
| --- | --- | --- | --- |
| U1 | **No seed input/share UI** | Can't reproduce a known run or challenge friends (R10) | Roadmap #7 |
| U2 | **No high-score persistence** | Scores vanish on refresh; no "best" motivation (R11) | Roadmap #6 |
| U3 | **No pause menu depth** | Pause pill only; no resume/restart/quit options verified | Minor polish |
| U4 | **No audio mute control** | Web Audio can't be muted by the player (source: no mute button found) | Add HUD mute |
| U5 | **Time-Attack semantics unverified** | Countdown/chrone-shard flow not confirmed end-to-end | Roadmap #8 |
| U6 | **Offline dependency** | Game won't start without CDN/fonts (C1) | Roadmap #1 |
| U7 | **Onboarding** | No tutorial/instructions screen; controls only in README | Optional |

## 6. Accessibility snapshot

- Touch targets are gesture-based (no visible targets); keyboard is fully supported (good).
- No audio-visual alternatives (no captions for synth, no reduced-motion handling).
- Fonts (Outfit/JetBrains Mono) from Google Fonts — external dependency + CLS risk while loading.

## 7. Target UX (roadmap Phase 2)

Seed-code input, high-score table with seed replay, mute button, pause-menu depth, offline story (vendored three.js). All in-scope, none expand the arcade scope.

## Related
- Visual: [spec-visual.md](spec-visual.md) · Errors: [spec-errors.md](spec-errors.md) · Roadmap: [roadmap.md](roadmap.md)