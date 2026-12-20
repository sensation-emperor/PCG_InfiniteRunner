# Spec — Getting Started (`spec-start.md`)

> Run `PCG_InfiniteRunner` and get playing. Requires Node 18+ and internet (CDN deps); the UE5 side-track is documented separately.

## 1. Prerequisites

| Requirement | Detail |
| --- | --- |
| Node.js 18+ | Vite 5 requires Node 18+ |
| pnpm | Recommended (lockfile `pnpm-lock.yaml`); npm also works |
| **Internet** | **Required** — three.js r128 loads from jsdelivr and fonts from Google at runtime (roadmap #1 will vendor them) |
| Browser | WebGL-capable (any modern browser) |

## 2. Run (web game)

```bash
git clone https://github.com/sensation-emperor/PCG_InfiniteRunner.git
cd PCG_InfiniteRunner
pnpm install        # installs vite only — three.js is NOT in package.json (CDN at runtime!)
pnpm dev            # Vite dev server → open the printed http://localhost:5173/ URL
```

Production build:

```bash
pnpm build          # → dist/
pnpm preview        # serve the build locally
```

## 3. Play

| Action | Keys | Mobile |
| --- | --- | --- |
| Jump | SPACE / W / ↑ | Swipe up |
| Slide | S / ↓ | Swipe down |
| Dodge | A/← · D/→ | Swipe left/right |
| Pause | P / ESC | Pause pill |

Expected: immediate runway, first obstacle within seconds, biome change every 500 m, music track adjusts with speed/mode.

## 4. The UE5 side-track (`MathRunner/`)

Not runnable without the **Unreal Engine 5 editor**:

1. Open `MathRunner/MathRunner.uproject` in UE5 (install via Epic Launcher; EULA applies).
2. Follow `MathRunner/BUILD_INSTRUCTIONS.md` (committed) for the C++ module setup.
3. Compile status is **unverified** in this restoration (no UE environment; remote-first) — treat as a prototype skeleton.

## 5. Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Blank canvas, console `THREE is not defined` | CDN blocked/offline — need internet, or apply roadmap #1 (vendor three.js) |
| Game runs but no characters | GLTFLoader fallback engaged (models skipped) — expected degradation (E2) |
| No sound | AudioContext blocked by browser policy — expected degradation, no crash (E3) |
| `ERR_PNPM...` on install | pnpm/node version mismatch — use Node 18+ and current pnpm |
| CI-style failures locally on `pnpm build` | Check for the flaky-build condition ([spec-ci.md](spec-ci.md)) |

## 6. First reads after playing

[README.md](README.md) → [spec-engine.md](spec-engine.md) (why it's deterministic + how the synth works) → [roadmap.md](roadmap.md) (what's next) → [security.md](security.md) (CDN caveat).