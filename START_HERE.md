# START HERE — WALL OF SHAME V2.2.1 (IYC developer)

This is the **complete dynamic application**: public website, Owner Control Centre, Cloudflare Worker API, database migrations, artwork, soundtrack, animations, fonts, tests and deployment scripts. It is not a static export. It contains **no credentials, keys or private evidence**.

## What you are deploying
One Cloudflare Worker serves both the public website and the Owner Control Centre (`/admin/`) from **one** D1 database and **one** private R2 bucket. When the owner uploads, approves, publishes, features or removes a screenshot in the Control Centre, the website updates itself within ~15 seconds (Real Wall, moving hero screenshots, 54-lakh formation, featured row). You never deploy anything for evidence changes.

The reference installation is the owner's private staging: `https://wall-of-shame-staging.iycsmapp.workers.dev` (Control Centre: `/admin/`).

## Steps
1. **Read** `DEPLOYMENT.md` (deployment + domain) and `SECURITY.md`.
2. **Install and test** (Node 22+): `npm ci`, `./scripts/make-dev-vars.sh`, then `npx tsc --noEmit -p tsconfig.json` and `npx tsx --test test/*.test.ts` (48 pass). Optional: `node test/e2e/run.mjs` (137, needs Chrome).
3. **Cloudflare (organisation-owned account)**: owner = Super Administrator; you = scoped member with 2FA. Create D1 `wos-production`, private R2 `wos-media-production`, a Turnstile widget, and an Access application covering the **whole domain** (private until launch). Fill `[env.production]` in `wrangler.toml`.
4. **Encryption key**: generate a new `PII_KEY`, store it in the organisation's password manager **first**, set it as a secret, and **verify** it with `scripts/key-fingerprint.sh` against `/api/admin/key-check` (`DEPLOYMENT.md` §5).
5. **Deploy privately** on the IYC domain; insert the owner as `owner`; the owner signs in at `https://<domain>/admin/` with their own email and adds the team in **Team**.
6. **Migrate evidence** with `EVIDENCE_MIGRATION.md` (`scripts/migrate-r2.mjs` copies and SHA-256-verifies every image).
7. **Mandatory synchronisation check on the final domain**: `node scripts/prod-verify.mjs https://<domain> --env production --phase private --sync`, plus the owner publishing or featuring one case and watching an open page update without reloading.
8. **Do not make anything public** until the owner signs `LAUNCH_CHECKLIST.md`. Launch = narrow Access to `/admin` + `/api/admin`, re-run the check with `--phase public --sync`; submissions are switched on separately with the owner's authorisation.

## Do not
- Run `scripts/provision-staging.mjs` (staging is already set up) or touch the unrelated BanDar resources in the owner's account.
- Roll back below V2.2 except with `scripts/rollback-below-v22.sh`.
- Generate the production key straight into Cloudflare, or store keys/exports in the repository, chat or email.

## Documents
| | |
|---|---|
| Deployment and domain | `DEPLOYMENT.md` |
| Owner's day-to-day guide | `ADMIN_GUIDE.md` |
| Evidence migration | `EVIDENCE_MIGRATION.md` |
| Security / privacy / configuration and database / API | `SECURITY.md`, `PRIVACY_ARCHITECTURE.md`, `CONFIGURATION_AND_DATABASE.md`, `API_DOCUMENTATION.md` |
| Backup and rollback | `BACKUP_RESTORE.md`, `ROLLBACK.md` |
| Tests and audit | `TEST_RESULTS.md`, `AUDIT_REPORT.md` (independent V2.2 audit), `AUDIT_CORRECTIONS_V2.2.1.md` |
| Launch | `LAUNCH_CHECKLIST.md`, `KNOWN_ISSUES.md` |
