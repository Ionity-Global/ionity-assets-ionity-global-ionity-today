# IONITY OFFICIAL — Security, POPIA & Data De-identification Policy

**Brand:** Ionity Global (Pty) Ltd · POLICY 986 AED · License AED 900
**Applies to:** `text.ionity.co.za` (SPLITZ v0.5), `mcp.ionity.co.za`, `www.ionity.co.za`, `index.ionity.co.za`
**Privacy posture:** POPIA (ZA) + GDPR (EU/UK) by design · Data minimisation · De-identified by default
**DPO / Privacy Contact:** `ai@ionity.today` · +27 646 999 877 (Centurion, Gauteng, ZA)

## 1. Data handled and minimisation
- **Public content only**: SPLITZ text, glyphs, 5-set coordinates, manifests, fonts.
- **No PII collected on `/` or `/wiki/`**. No accounts required to read or encode.
- **Telemetry** (if enabled): route, status, coarse country/colo, user-agent family. **No IP storage, no cookies for tracking, no request bodies.**
- **De-identification (legally stripping data)**: any access event is hashed with a rotating daily salt (SHA-256) so records are non-reversible; raw IPs are dropped at the edge before logging (Cloudflare "No IP in logs" — request body never read for static routes).

## 2. Access control (behind Auth2 / SSO by default)
- **Default allow-list of identities** for any admin or private surface: `@ionity.digital`, `@ionity.today`, `@ionity.co.za` only. *(Not displayed publicly anywhere.)*
- Login via **Auth0 / Firebase Auth (Google OAuth2)**; no password database on `text.ionity.co.za`.
- **MCP relay** is semi-hidden (`/api/mcp` + manifest) and stateless read tools are public; any write tool requires `Authorization: Bearer <Firebase ID token>` or `mpk_` key, validated against JWKS (`https://www.googleapis.com/service_accounts/v1/jwk/securetoken@system.gserviceaccount.com`).
- Cloudflare **WAF managed rules + Bot Fight Mode + rate limiting** on `/api/*`; static routes skipped.

## 3. Transport & headers
- TLS 1.2+ enforced at Cloudflare, HSTS preload (`max-age=31536000; includeSubDomains; preload`).
- `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- No inline third-party trackers; only self-hosted fonts (`SPLITZ-v0.5.ttf`) and `index.ionity.co.za` official SVG assets.

## 4. Legal & licensing
- Original code: **Ionity Global (Pty) Ltd**, all rights reserved, **POLICY 986 AED** / **License AED 900 / AED 990**.
- Third-party components retain their own licence and are listed in `NOTICE.md` (e.g. MIT for fontTools-derived build tooling).
- Independent of **IONITY GmbH** (European EV charging) — no affiliation.

## 5. Incident & DPO process
- Report security issues to `ai@ionity.today` (acknowledged ≤ 24h).
- POPIA breach notification (s72) + GDPR Art. 33 handled by the DPO within 72h of discovery.
- Data-subject requests (access/deletion) accepted from the three allow-listed domains; processed via de-identified records only.

## 6. AI/ML compliance
- **Knowledge Distillation (SFT + LoRA/QLoRA)** runs only on de-identified corpora stored separately from production (`RAG` / `training` namespaces, never co-mingled with API logs).
- No customer text is used to train models without explicit opt-in.
- EU AI Act / ISO 42001 alignment: model cards in `final/ml/`; human-in-the-loop for any write action.
