# WALL OF SHAME
### The Modi Censorship Files: Documenting India's Digital Silence

An editorial documentary and citizen record of Facebook and Instagram content restrictions in India, operated by the **Indian Youth Congress** as part of the **Digital Azaadi Campaign**. It has a public website and a private **Control Centre** where the owner reviews, redacts, publishes and features evidence. Everything runs on Cloudflare Workers + D1 + private R2, with Turnstile and Access.

**Version 2.2.1 (28 Nov 2026)** · private staging: `https://wall-of-shame-staging.iycsmapp.workers.dev` (Cloudflare Access) · Control Centre: `/admin/`

![Production architecture](docs/architecture.svg)

## What it does
| Visitors | Owner and team |
|---|---|
| One continuous story: dancing artwork over a moving field of real screenshots → restriction illustration → "every 3 seconds" → 54,38,958 built from screenshot tiles → 2025 vs 2026 comparison (78×) → the Real Wall → check your account → add your story → Digital Azaadi | Live dashboard (totals, today, 24 h, pending, approved, published, featured, rejected, duplicates, platform and state); new uploads appear within ~10 s with an optional device alert; review, redact, classify, record consent, approve, publish, unpublish, feature and reorder, import single or bulk screenshots, search and filter, export CSV, handle privacy requests, manage the team and roles; full audit log; works on a phone |
| Soundtrack with a mute button (config switch) | Every publish/unpublish/feature reaches the public website automatically (manifest + polling, ~15 s), with no rebuild or redeploy |

## Repository map
| Area | Where |
|---|---|
| Public site | `public/index.html`, `public/css/app.css`, `public/js/*.js`, `public/i18n/{en,hi}.json` |
| Evidence engine (screenshot field, 54-lakh formation) | `public/js/tiles.js` (WebGL instancing), `public/js/evidence.js` (live evidence pool + manifest sync) |
| Hero artwork rig | `public/js/hero.js`, assets in `public/assets/hero/`, build tool `tools/hero-rig/` |
| Artwork, fonts, soundtrack | `public/assets/characters/`, `public/assets/fonts/` (OFL), `public/assets/audio/saheb.m4a` |
| Config without code changes | `public/config/assets.json` (operator, artwork, **soundtrack on/off**), `public/config/stats.json` (Meta figures + verification) |
| Control Centre | `public/admin/*` (served only after the Access JWT check) |
| Worker API | `src/worker.ts`, `src/routes/{public,admin}.ts`, `src/lib/*.ts` |
| Database migrations | `migrations/0001…0004` |
| Local harness (D1 on node:sqlite, R2 on disk) | `dev/*` |
| Tests | `test/api.test.ts`, `test/e2e/run.mjs`, `test/e2e/admin-smoke.mjs`, `test/runtime/blackbox.mjs`, `scripts/runtime-local.sh` |
| Cloudflare config | `wrangler.toml` (dev / staging / production blocks; production values are `REPLACE_*` templates) |
| Env template | `.dev.vars.example` (no secrets) · `scripts/make-dev-vars.sh` generates real local values |

## Quick start (local)
```bash
npm ci
./scripts/make-dev-vars.sh                 # local secrets (random, never printed)
npx tsx dev/server.ts --fresh              # http://localhost:8787 · admin /admin/ (dev owner on localhost only)
```

## Tests
```bash
npx tsc --noEmit -p tsconfig.json          # type check
npx tsx --test test/*.test.ts              # 48 API/unit tests
node test/e2e/run.mjs                      # 137 browser checks (needs Google Chrome)
node test/e2e/admin-smoke.mjs              # 33 Control Centre checks (mock backend, desktop + mobile)
./scripts/runtime-local.sh                 # 36 checks on the real workerd runtime
node test/runtime/blackbox.mjs <url>       # 39 live checks on STAGING (needs .staging.env service token)
node scripts/prod-verify.mjs <url> --env production --phase private --sync   # production-safe check incl. auto-sync
```

## Documentation
| Document | For |
|---|---|
| [HANDOFF.md](HANDOFF.md) | IYC developer and independent auditor — start here |
| [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) | Remaining audit items accepted for handover |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Production setup on an org-owned Cloudflare account, custom domain, updates |
| [docs/ADMIN_GUIDE.md](docs/ADMIN_GUIDE.md) | Owner: everyday evidence management without a developer |
| [docs/API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md) | Every endpoint, role and response |
| [docs/SECURITY.md](docs/SECURITY.md) | Threat model, controls, roles, headers, secrets |
| [docs/PRIVACY_ARCHITECTURE.md](docs/PRIVACY_ARCHITECTURE.md) | Data map, redaction policy, retention, operator disclosure |
| [docs/EVIDENCE_MIGRATION.md](docs/EVIDENCE_MIGRATION.md) | Moving the evidence and encrypted data to production securely |
| [docs/BACKUP_RESTORE.md](docs/BACKUP_RESTORE.md) | Backups, restore drill |
| [docs/ROLLBACK.md](docs/ROLLBACK.md) | Version history and how to roll back |
| [docs/TEST_RESULTS.md](docs/TEST_RESULTS.md) | Results of every suite |
| [docs/LAUNCH_CHECKLIST.md](docs/LAUNCH_CHECKLIST.md) | What still needs a human decision before public launch |
| [CONTRACT.md](CONTRACT.md) | Original interface contract (kept for history; API_DOCUMENTATION is current) |
| [CLAUDE.md](CLAUDE.md) | Rules for AI coding sessions on this project |

## Non-negotiables
Public submissions and public hosting stay **off** until the owner authorises them (`SUBMISSIONS_ENABLED`). Nothing is ever published automatically. Originals and contact details never leave private storage. Historical Meta figures are static and never change when evidence is added.
