# Handoff — WALL OF SHAME V2.2.1 (28 Nov 2026)

## For the IYC developer
**What you are receiving:** the complete, maintainable application in `WALL-OF-SHAME-V2.2.1-PRODUCTION-SOURCE.zip`. It contains:
- the public site
- the Control Centre
- the Worker API
- D1 migrations
- the artwork, fonts and soundtrack
- the WebGL evidence engine
- the tests
- the Cloudflare configuration templates
- the docs

It contains no secrets, no evidence files and no personal data.

**Where things stand:**
- **Staging** runs V2.2 on the owner's Cloudflare account, privately, behind Cloudflare Access:
  - Worker `wall-of-shame-staging`, version `aa9412db`
  - D1 `wos-staging`, private R2 `wos-media-staging`
  - Turnstile, email-OTP login
- **Evidence:** 47 published cases (8 featured) out of 56 originals. 9 are duplicates.
- **Public submissions are off.**
- **Production does not exist yet.** It must be created on an organisation-owned account; follow `docs/DEPLOYMENT.md`.

**Your first steps:**
1. Run `npm ci`, then `./scripts/make-dev-vars.sh`, then all the test suites (see `README.md`). Everything must be green before you change anything.
2. Read these, in order:
   1. `docs/DEPLOYMENT.md`
   2. `docs/SECURITY.md`
   3. `docs/PRIVACY_ARCHITECTURE.md`
   4. `docs/EVIDENCE_MIGRATION.md`
   5. `docs/BACKUP_RESTORE.md`
   6. `docs/ROLLBACK.md`
3. Production:
   - Use an organisation-owned account, with individual member logins and 2FA.
   - Set up a custom domain on a Cloudflare zone.
   - Create production D1 and R2, a Turnstile widget, an Access app for `/admin` and `/api/admin` only, and the Worker secrets.
   - Apply migrations 0001–0004.
   - Make the owner the first `owner`.
   - Deploy.
   - Keep `SUBMISSIONS_ENABLED="false"` until the owner authorises launch.
4. Encryption key: generate a NEW production `PII_KEY`, store it in the organisation's password manager first, set it, and verify it with the fingerprint check (`docs/DEPLOYMENT.md` §5). The staging key has no copy and is not needed (staging holds no encrypted personal data).
5. Evidence: follow `docs/EVIDENCE_MIGRATION.md` (verified copy script); verify integrity before retiring anything.

**Rules:**
- Never re-run `scripts/provision-staging.mjs` on staging.
- Never touch the unrelated BanDar resources in the same account.
- Never publish synthetic data in production. The server refuses it anyway.
- The owner runs evidence day to day through the Control Centre (`docs/ADMIN_GUIDE.md`). Publishing never requires a deploy.

## For the independent auditor
- **Frozen snapshot:** `../releases/WALL-OF-SHAME-V2.2.1-PRODUCTION-SOURCE.zip (frozen)`. Its SHA-256 is recorded in `../releases/SHA256SUMS.txt` and in the final report. It is identical in content to the production source ZIP.
- **Deployed staging version:** `aa9412db-047d-4995-9eac-1f451bb75437`.
- **Evidence:**
  - test results: `docs/TEST_RESULTS.md`
  - acceptance timings: `review-v2.2/acceptance-staging.json` (not in the ZIP)
  - outstanding human decisions: `docs/LAUNCH_CHECKLIST.md`
- **Re-running against staging:** the black-box suite needs an Access service token in `.staging.env`, which is not in the ZIP. Ask the owner for a time-limited token and **never** for their personal login.
- **Do not edit** the development working directory. Audit your own copy.

## What V2.2 added (summary)
- Restriction scene cleaned up.
- A larger, stronger 54,38,958 formation.
- The 2025 vs 2026 comparison with 78×.
- The Digital Azaadi section.
- A soundtrack with a mute control and credit.
- **Control Centre:**
  - live dashboard
  - new uploads visible within about 10 s, with optional device alerts
  - filters
  - team and roles
  - mobile layout
- Automatic public evidence sync through a manifest (no redeploy).
- An audio route that supports byte ranges.
- Handover documentation.
