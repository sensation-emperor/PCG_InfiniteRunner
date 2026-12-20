# Security (`security.md`)

> Threat review of `PCG_InfiniteRunner`. A client-only web game: no server, no accounts, no backend data — but it **loads third-party code from CDNs without integrity protection**, ships **third-party model binaries**, and had **flaky CI** that could mask regressions. SECURITY.md exists with private disclosure guidance ✅.

## 1. Findings (ranked)

### S1 — No backend surface (strength)
- No server code, no APIs, no storage, no accounts → the classic web-attack classes (authn/z, injection into a backend, data at rest) do not apply.

### S2 — Third-party JS from CDNs, no SRI — Medium
- `three@0.128.0` loaded from **jsdelivr without `integrity`/`crossorigin`**; Google Fonts stylesheets likewise. A compromised CDN (or man-in-the-middle on plain HTTP hosting) can inject arbitrary script into the game page. Also: game dead-offline (availability attack by CDN outage) — this is the top fix (roadmap #1).
- Mitigation today: HTTPS hosting assumption; SRI or vendoring removes the trust anchor entirely.

### S3 — Aged engine (three r128, 2021) — Low–Medium
- r128 predates ~60 releases of fixes (WebGL2 defaults, security-hardening, performance). Nothing in the game needs the removal risk; upgrade is low-risk (roadmap #1).

### S4 — Third-party model binaries without attribution — Low–Medium (license/hygiene)
- 3 GLB files (robot/soldier/xbot, ~5.6 MB) with **no ATTRIBUTION file**; Mixamo-style rigs may carry their own terms under the repo's MIT license. Consumers could unknowingly violate the models' license. (roadmap #5.)

### S5 — Double-committed assets — Low
- Duplicated trees double the supply-chain surface to review and bloat the repo (~11 MB).

### S6 — No test/lint gate — Medium (process)
- CI only builds; no lint, no smoke test; flaky runs (`a44bd57` ❌❌✅) mean regressions can slip in green runs ([spec-ci.md](spec-ci.md)).

### S7 — privacy egress — See [privacy-policy.md](privacy-policy.md) §2
- IP disclosure to jsdelivr/fonts providers per player; no data collected beyond that.

## 2. Strengths

- MIT LICENSE + SECURITY.md + CONTRIBUTING + issue template ✅ (rare completeness in this portfolio).
- No telemetry, no analytics, no cookies, no storage.
- Deterministic seeded generation = auditable gameplay logic.
- Graceful no-model/no-audio fallbacks (E2/E3) — good failure ergonomics.

## 3. Posture summary

| Scenario | Posture |
| --- | --- |
| Local dev | Acceptable; S2 is the only active risk |
| Public static hosting | Acceptable **after** S2 (SRI/vendor) since no backend exists |
| UE5 port distribution | Epic EULA rules apply; separate review at release time |

## 4. Prioritized actions (roadmap Phase 1)

1. Vendor three.js (or SRI) + font self-hosting (S2/S3)
2. Dedupe assets (S5)
3. Attribution file (S4)
4. CI: frozen lockfile + lint + smoke, then stabilize (S6)

## 5. Reporting

Per SECURITY.md: private report via **GitHub Security Advisories**; do not open public issues for vulnerabilities.

## Related
- Privacy: [privacy-policy.md](privacy-policy.md) · Errors: [spec-errors.md](spec-errors.md) · CI: [spec-ci.md](spec-ci.md)