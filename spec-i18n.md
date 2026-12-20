# Spec — i18n (`spec-i18n.md`)

> Localization posture for `PCG_InfiniteRunner`: English-only UI, no i18n framework — with one notable nuance: procedural **audio and shaders are language-independent by construction**, so the "content" is inherently neutral.

## 1. String inventory

- UI text in `index.html` (title "Math Runner — Procedural 3D Infinite Runner", HUD labels, buttons, character names) — hard-coded English.
- In-game text (score/coin labels, mode names) — English.
- `FEATURE_PLAN.md`/README/docs — English.
- Assets: GLB models have no text; shaders and audio are numeric/domain — **no translation needed** for the procedural layer.

## 2. Locale-sensitive behavior

- **Numbers:** HUD uses raw numbers (no `toLocaleString` verified); no date/time display. Score formatting is locale-neutral; an `en-IN`/`de-DE` grouping preference is a no-op today.
- **Fonts:** Outfit/JetBrains Mono are Latin-focused; CJK/cyrillic fall back to system fonts (acceptable).
- **RTL:** not considered; single-run layout may need a direction pass if ever localized (out of scope).
- **Touch/keys:** gesture labels are universal; keys shown as symbols.

## 3. Recommendation

English-only is right for an arcade prototype. If localization ever matters: extract HUD strings to a small JSON catalog (no framework needed at this scale), and add `toLocaleString` with a locale setting only if scores become a leaderboard feature (roadmap #6 territory).

## Related
- HUD strings: [spec-ux.md](spec-ux.md) · Visual: [spec-visual.md](spec-visual.md)