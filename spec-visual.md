# Spec — Visual (`spec-visual.md`)

> The visual design of `PCG_InfiniteRunner` — CSS glassmorphism system, biome palettes, GLSL materials, and rendering pipeline. This game's visual identity IS its core feature set, so the spec is concrete.

## 1. HUD design system (`index.html`)

- **Glassmorphism tokens** (CSS custom properties): `--glass-bg: rgba(14,10,30,.72)`, `--glass-border`, `--glass-highlight`, blur 20px + inset highlight shadows.
- **Palette roots:** `--primary-gradient: linear-gradient(135deg, #FF6B9D, #FF9A56)` (synthwave coral→orange), plus cyber-cyan `#00F5FF`, cyber-magenta `#FF007F`, gold `#FFD700`, green `#00FF88`.
- **Layout:** floating top-island pill (max 980px, 64px, radius 9999px), character selector, HUD islands with `backdrop-filter`; `overflow:hidden` body; fixed `#gameCanvas`.
- **Type:** Outfit (display) + JetBrains Mono (numeric/HUD) from Google Fonts.

## 2. In-game visuals (game.js + shaders)

- **4 biomes** with distinct palettes: Neon Cyberpunk (cyan/magenta emissive + dark floor grid), Synthwave Sunset (coral/orange gradient), Matrix Wireframe (emerald holographic grid), Deep Void (obsidian + gold accents); interpolated transitions every 500 m.
- **Shaders:** fresnel rim (`(1 − N·V)^p`), procedural UV step grids/coordinate lines, time-modulated trig — GLSL in `game.js`.
- **Post:** vendored EffectComposer + **UnrealBloomPass** (plus passthrough passes) — the FEATURE_PLAN "bloom" checkbox is stale (it IS implemented, [spec-data.md](spec-data.md) §3).
- **Geometry:** parametric primitives + mathematical surfaces (toroids, helices, extruded stars per FEATURE_PLAN §1.1).

## 3. Characters

- 3 rigged GLB characters (robot/soldier/xbot) — the only non-procedural visuals; stylistically they're the "real asset" exception to the 100%-procedural claim.

## 4. Accessibility & performance

- `user-select:none`, locked viewport zoom — deliberate game ergonomics, hurts a11y slightly.
- No reduced-motion handling; no captions; fonts cause CLS risk.
- Rendering: single WebGL canvas, full-window; bloom is GPU-costly on low-end mobile (no quality ladder verified).

## 5. Visual debt (roadmap-adjacent)

| # | Debt |
| --- | --- |
| V1 | Two copies of all asset JS/models (assets/ + public/) |
| V2 | Season-2021 three.js (r128) rendering pipeline vs current r18x |
| V3 | No performance/quality settings (bloom toggle absent) |
| V4 | No in-game instructions/onboarding art |

## Related
- Engine: [spec-engine.md](spec-engine.md) · UX: [spec-ux.md](spec-ux.md) · Data: [spec-data.md](spec-data.md)