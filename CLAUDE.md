# WALL OF SHAME — instructions for Claude Code

V2.2.1 (28 Nov 2026) is the final production candidate on private staging, with the independent audit corrections applied. Production is created by the IYC developer (docs/DEPLOYMENT.md). Read `HANDOFF.md` first. Do not start a new development cycle while an audit is underway, and never let two sessions edit the same working directory at once.

## Non-negotiable rules
- **Isolation:** the Cloudflare account also hosts the **BanDar** project. Never modify, rename, redeploy or delete any resource that isn't one of these:
  - Worker `wall-of-shame-staging`
  - D1 `wos-staging`
  - R2 `wos-media-staging`
  - Turnstile `wos-staging`
  - Access app "WALL OF SHAME staging"
  - policies `wos-staging-admins` / `wos-staging-tests`
  - service token `wos-staging-tests`

  Also:
  - Never enable account-wide "Protect all Workers".
  - Never run `wrangler deploy` without `--env staging` (or `--env production` once production exists and the owner has authorised it).
- **Do not re-run `scripts/provision-staging.mjs`** on the existing staging. It can overwrite the working Access configuration and break owner sign-in. Deploy code with `npx wrangler deploy --env staging`; apply migrations with `npx wrangler d1 migrations apply wos-staging --remote --env staging` after taking a D1 export.
- **Secrets:** never print, echo, `cat`, log or paste these:
  - `.cloudflare.env`, `.staging.env`, `.dev.vars`
  - `PII_KEY`, `HASH_SALT`, `TURNSTILE_SECRET`
  - any API token or service-token secret

  Pass them to tools only through files or stdin. Never ask the owner to paste a secret into chat. They paste the API token only at the hidden prompt of `scripts/set-cloudflare-token.sh`.
- **Staging must stay private:** behind Cloudflare Access with `SUBMISSIONS_ENABLED="false"`. The workers.dev route may only be on while Access blocks anonymous requests. Never activate public hosting or submissions without the owner's explicit authorisation.
- **Test data:** only synthetic data (`source=test_fixture`). Never upload the organiser screenshots during automated tests. Remove synthetic cases afterwards and restore the featured order.
- **Evidence:** never alter originals or consent records; never restore redacted personal details without authorisation and consent. Historical Meta figures are static (`public/config/stats.json`) and never change with the evidence count.
- **Creative:** the V2.1/V2.2 design, artwork, palette, typography and animations are owner-approved. No redesigns or unsolicited creative changes; flag legal concerns instead.
- **Preserve behaviour:** run all suites before and after any change, and fix any compatibility problem without weakening a test or a security control:
  - `npx tsc --noEmit -p tsconfig.json`
  - `npx tsx --test test/*.test.ts` (48)
  - `node test/e2e/run.mjs` (137; needs Chrome)
  - `node test/e2e/admin-smoke.mjs` (33)
  - `./scripts/runtime-local.sh` (36)
- **Honesty:** don't report staging as deployed until `node test/runtime/blackbox.mjs <staging-url>` (39) has passed against the real URL. Report any failed or skipped check exactly.

## Commands
- Local Node harness: `npx tsx dev/server.ts --fresh` → http://localhost:8787 (admin at /admin/, dev owner on localhost only)
- Real workerd runtime: `./scripts/runtime-local.sh`
- Production-safe check: `node scripts/prod-verify.mjs <url> --env <env> --phase private|public --sync`
- Rollback below V2.2: only `scripts/rollback-below-v22.sh`
- Deploy staging: `( set -a; . ./.cloudflare.env; set +a; npx wrangler deploy --env staging )`
- Staging tests: `node test/runtime/blackbox.mjs https://wall-of-shame-staging.iycsmapp.workers.dev`
- BanDar check: compare a read-only worker snapshot before and after any Cloudflare change

## Key docs
- `README.md`
- `HANDOFF.md`
- `docs/DEPLOYMENT.md`
- `docs/ADMIN_GUIDE.md`
- `docs/API_DOCUMENTATION.md`
- `docs/SECURITY.md`
- `docs/PRIVACY_ARCHITECTURE.md`
- `docs/EVIDENCE_MIGRATION.md`
- `docs/BACKUP_RESTORE.md`
- `docs/ROLLBACK.md`
- `docs/TEST_RESULTS.md`
- `docs/LAUNCH_CHECKLIST.md`
