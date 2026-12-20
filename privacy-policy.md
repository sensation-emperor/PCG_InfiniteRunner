# Privacy Policy (`privacy-policy.md`)

> Data practices of `PCG_InfiniteRunner`. Facts: **no personal data collected, nothing stored, no telemetry** — but the game depends on **third-party CDNs** whose servers see player IPs, and the UE5 port has no data story by design.

## 1. What the game is

A client-side procedural web game (plus a source-only UE5 prototype). All gameplay happens in the browser tab; nothing is uploaded.

## 2. Data flows

| Data | Destination | Notes |
| --- | --- | --- |
| None personal | — | No accounts, no names, no inputs beyond key/touch events (local) |
| **Player IP + request metadata** | **jsdelivr** (`three@0.128.0`), **Google Fonts** (`fonts.googleapis.com`, `fonts.gstatic.com`) | Standard CDN logs per page load; no game data attached; **required to play** today (C1) |
| Game state (seed, run) | Browser memory only | Lost on refresh; not persisted; no `localStorage` used |
| Telemetry / analytics | **None** | — |
| Cookies / storage | **None** | — |
| UE5 port | Local editor/source only | No network features in committed C++ |

## 3. Third parties

jsdelivr and Google Fonts are the only third parties, and only in the *web* build. Their privacy policies govern their logs; self-hosting (roadmap #1) removes them entirely.

## 4. Retention & deletion

Nothing to retain or delete — no data leaves the device, and no data is stored on it. The UE5 prototype writes only local build artifacts (gitignored).

## 5. Legal framing

- No personal-data processing → no DPDPA/GDPR obligations engage for the app itself.
- Character GLB models: third-party asset licensing (attribution obligation — see [security.md](security.md) S4). No personal data involved.
- If leaderboards/cloud saves were ever added (roadmap #6–7 as client-side only), server-side processing would need a fresh policy and consent analysis.

## 6. Children

A game, but with **zero data collection** — nothing to gate or consent. No ads, no UGC, no chat.

## 7. Changes

Any future persistence, networking, or telemetry requires updating this policy in the same change ([changelog.md](changelog.md), [decisions.md](decisions.md)).

## 8. Contact

Via the repository (`sensation-emperor/PCG_InfiniteRunner`) — issues, or GitHub Security Advisories for vulnerabilities ([SECURITY.md](SECURITY.md)).

## Related
- Security: [security.md](security.md) · Delivery (CDN removal): [spec-delivery.md](spec-delivery.md) · Data: [spec-data.md](spec-data.md)