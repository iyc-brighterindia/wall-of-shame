# Shared interface contract (principal coordinator owns this file)

Every module builds against this file. If something needs to change, the coordinator changes it here first.

## Layout
```
migrations/0001_init.sql      D1 schema (source of truth)
wrangler.toml                 envs: development (local) / staging / production
src/worker.ts                 Worker entry: export default { fetch }
src/lib/*.ts                  http, crypto, validation, images, turnstile, access, ratelimit, ids, db helpers
dev/shims.ts                  D1 shim (node:sqlite), R2 shim (filesystem), ASSETS shim (serves public/)
dev/server.ts                 local server on :8787 with dev env -> `npx tsx dev/server.ts`
test/*.test.ts                node:test integration tests via `npx tsx --test test/*.test.ts`
test/e2e/*.mjs                Playwright (global playwright, /usr/bin/google-chrome)
public/                       static assets (Workers Assets). public/admin/ = admin UI
public/_headers               security headers for static assets
public/config/stats.json      historical figures + verification flags
public/config/assets.json     replaceable asset manifest
tools/import-screenshots.ts   imports organiser-supplied screenshots into the PRIVATE queue
```
Only `/api/*` and `/admin/*` run the Worker first (`run_worker_first`). `/admin/*` is checked by the Worker (Access JWT) and then served with `env.ASSETS.fetch`.

## Env bindings (src/lib/env.ts)
```ts
interface Env {
  DB: D1Database; MEDIA: R2Bucket; ASSETS: Fetcher;
  ENVIRONMENT: 'development'|'staging'|'production';
  SUBMISSIONS_ENABLED: string;        // 'true' to accept submissions (release gate; production default 'false')
  PUBLIC_ORIGIN: string;              // e.g. https://wallofshame.example  (used for Origin checks)
  TURNSTILE_SITE_KEY: string;         // public, exposed via GET /api/public/config
  TURNSTILE_SECRET: string;           // secret
  PII_KEY: string;                    // secret, base64 32 bytes (AES-256-GCM)
  HASH_SALT: string;                  // secret, HMAC key for ip hashing
  ACCESS_TEAM_DOMAIN: string;         // e.g. myteam.cloudflareaccess.com
  ACCESS_AUD: string;                 // Access application AUD tag
  DEV_ADMIN_EMAIL?: string;           // ONLY honoured when ENVIRONMENT==='development'
  MAX_UPLOAD_BYTES?: string;          // default 6291456 (6 MB) per file
}
```
Dev-only Turnstile bypass: when `ENVIRONMENT==='development'` and `TURNSTILE_SECRET==='dev-bypass'`, token `dev-ok` is accepted. Never in staging/production (code must check ENVIRONMENT). In that dev-bypass mode `GET /api/public/config` returns `turnstile_site_key:"dev-bypass"` and the frontend skips the widget and sends `dev-ok`.
The Turnstile verification function must accept an injectable fetch (for tests).

## Enumerations
- PLATFORMS: `facebook`, `instagram`
- RESTRICTION_TYPES (submitter): `post, photo, video, reel, story, comment, account, page, group, other`
- CURRENT_STATUS: `restricted, appealed, restored, unknown`
- STATES: two-letter IN codes: AN AP AR AS BR CH CG DH DL GA GJ HR HP JK JH KA KL LA LD MP MH MN ML MZ NL OD PY PB RJ SK TN TS TR UP UK WB (DH = Dadra & Nagar Haveli and Daman & Diu)
- CATEGORIES (moderator `restriction_category`): `post_unavailable, media_unavailable, account_unavailable, account_suspended, page_or_group, comment, other`
- NOTICE_REASONS (moderator, from the notice text): `local_law_it_rules, local_law_other, legal_request_unspecified, community_standards, intellectual_property, automated_system_local_law, unclear`
- REVIEW_CLASSES: `notice_reviewed_consistent` (screenshot reviewed; notice appears consistent with platform notice formats), `notice_reviewed_partial` (partially legible/incomplete), `testimony_only` (no notice visible; citizen testimony). Reviewing never proves the underlying allegations — the UI must say so.

## Submission status machine
`RECEIVED → UNDER_REVIEW → NOTICE_REVIEWED → REDACTED → APPROVED → PUBLISHED`
Alternatives: `NEEDS_INFO, DUPLICATE, REJECTED, UNPUBLISHED, WITHDRAWN`, plus tombstone `DELETED`.
Allowed transitions (`POST /transition`):
```
RECEIVED        -> UNDER_REVIEW, NEEDS_INFO, DUPLICATE, REJECTED, WITHDRAWN
UNDER_REVIEW    -> NOTICE_REVIEWED, NEEDS_INFO, DUPLICATE, REJECTED, WITHDRAWN
NEEDS_INFO      -> UNDER_REVIEW, REJECTED, WITHDRAWN
NOTICE_REVIEWED -> REDACTED (requires >=1 redacted attachment), NEEDS_INFO, REJECTED, WITHDRAWN
REDACTED        -> APPROVED (requires notice_reason+restriction_category+review_classification), NOTICE_REVIEWED, REJECTED, WITHDRAWN
APPROVED        -> REDACTED, REJECTED, WITHDRAWN          (PUBLISHED only via /publish)
PUBLISHED       -> WITHDRAWN (also unpublishes)          (UNPUBLISHED only via /unpublish)
UNPUBLISHED     -> APPROVED, REJECTED, WITHDRAWN
DUPLICATE       -> UNDER_REVIEW
REJECTED        -> UNDER_REVIEW
WITHDRAWN       -> (terminal)
```
Publish preconditions: status APPROVED, latest consent `publication_consent=1` and not withdrawn, `adult_confirmed=1`, ≥1 redacted attachment, classification fields set, role admin.
Every transition writes `moderation_events` + `audit_log`.

## Roles
viewer: read dashboard/lists/details (no contact, no attachment bytes) · moderator: + attachment bytes, notes, classification, redaction upload, transitions (not publish/unpublish/delete) · admin: everything incl. contact reveal, publish, unpublish, delete, privacy requests, export.

## Public API (JSON unless noted; errors: `{ok:false,error:{code,message,field?}}`)
- `GET /api/public/config` → `{submissions_enabled:boolean, turnstile_site_key:string, max_files:3, max_upload_bytes:number, accepted_types:["image/jpeg","image/png","image/webp"], consent_version:"2026-11-27"}`
- `POST /api/submissions` (multipart/form-data). Header `Idempotency-Key: <uuid>` required.
  Fields: `platform, restriction_type, state_code?, incident_date?, current_status, description? (≤2000), link? (https URL ≤500), anonymous ('1'|'0'), name? (≤100), phone? (≤20), email? (≤254), adult_confirmed ('1' required), processing_consent ('1' required), publication_consent ('1'|'0'), consent_version, lang ('en'|'hi'), cf-turnstile-response`, files: `screenshots` (1–3; JPEG/PNG/WebP by magic bytes; ≤ MAX_UPLOAD_BYTES each).
  When `anonymous='1'`, name/phone/email are ignored and not stored.
  → `201 {ok:true, case_ref, status:"RECEIVED"}`; same Idempotency-Key replay → `200` same body. 503 `submissions_disabled` when gate off. 429 `rate_limited` (5/hour/ip_hash). 403 `turnstile_failed`. 413/415 for files. Duplicate SHA-256 is NOT rejected: submission is stored with `duplicate_of` set (admin flags it).
  Server strips metadata (JPEG APPn except APP0/ICC-free, COM; PNG ancillary text/eXIf/tIME chunks; WebP EXIF/XMP chunks) before storing to `originals/<uuid>`; originals `quarantine=1`.
- `GET /api/public/cases?platform=&category=&status=&cursor=&limit=` (limit ≤ 48, default 24) → `{ok:true, items:PublicCase[], next_cursor:string|null}`
- `GET /api/public/cases/:id` → `{ok:true, item:PublicCase}`
- `GET /api/public/media/:id` → image bytes of a REDACTED attachment that belongs to a live public case; else 404. Headers: correct content-type, nosniff, `Cache-Control: public, max-age=300`, `Content-Disposition: inline`.
- `GET /api/public/stats` → `{ok:true, portal:{submissions_received, reviewed, published, reported_restored}, as_of}` (excludes source='test_fixture' unless ENVIRONMENT==='development'). Historical figures live in `/config/stats.json`.
- `POST /api/requests/privacy` (JSON) `{kind, case_ref?, contact, details?, turnstile_token}` → `201 {ok:true, request_ref}`

`PublicCase = {id, case_ref, platform, restriction_category, incident_date, notice_reason, reported_status, review_classification, summary|null, media:[{id,width,height,url:"/api/public/media/<id>"}], published_at}`

## Admin API (`/api/admin/*`; Access JWT in `Cf-Access-Jwt-Assertion`; non-GET requires header `X-WOS-CSRF: 1` and same-origin `Origin`)
- `GET me` → `{ok, email, role}`
- `GET dashboard` → `{ok, totals:{all, by_status:{...}, duplicates, reported_restored, published, privacy_open}, by_state:[{state_code,count}]}`
- `GET submissions?status=&q=(case_ref prefix)&cursor=&limit=` → `{ok, items:[{id,case_ref,status,platform,restriction_type,state_code,incident_date,current_status,source,duplicate_of,created_at,attachments:n}], next_cursor}`
- `GET submissions/:id` → `{ok, item:{...submission fields (no link/contact)..., has_contact, has_link, attachments:[{id,kind,mime,bytes,width,height,sha256,quarantine,derived_from,created_at}], duplicates:[{id,case_ref}], consents:[...], history:[moderation_events]}}`
- `GET submissions/:id/contact` (admin) → `{ok, name, phone, email, link}` (audited)
- `GET attachments/:id` (moderator+) → bytes (`Content-Disposition: attachment`, `Content-Security-Policy: sandbox`, nosniff) (audited)
- `POST submissions/:id/transition {to, note?}`
- `POST submissions/:id/notes {note}`
- `POST imports` (admin) multipart `file` (one image), `platform`, `source` (`organizer_import` | `test_fixture` — fixtures refused in production with 403 `fixtures_forbidden`), optional `phash` (256 hex = 1024-bit dHash computed in the admin browser) → `201 {ok, id, case_ref, status:"RECEIVED", duplicate_of, dup_kind:"exact"|"near"|null}`. Creates an anonymous RECEIVED case with publication_consent=0.
- `POST bulk/transition {ids[≤100], to, note?}` (moderator) → per-id results; same rules as single transitions.
- `GET submissions` also accepts `source=` and `dup=1`; list items include `dup_kind` and classification fields.
- `POST submissions/:id/consent {basis, adult_confirmed:true, publication_consent:boolean}` (admin) — appends a consent record obtained outside the portal (e.g. organiser imports); audited
- `PATCH submissions/:id/classification {notice_reason?, restriction_category?, review_classification?, public_summary?, incident_date?, current_status?}`
- `POST submissions/:id/redaction` multipart `image` (PNG only — flattened canvas export) + `source_attachment_id` → `{ok, attachment}`
- `DELETE attachments/:id` (moderator+, redacted only)
- `GET submissions/:id/preview` → `{ok, item:PublicCase (as it would be published)}`
- `POST submissions/:id/publish` (admin) · `POST submissions/:id/unpublish` (admin) · `POST submissions/:id/delete` (admin; purges R2 objects, contacts, attachments, consents, public case; leaves DELETED tombstone without PII)
- `GET privacy-requests?status=` · `GET privacy-requests/:id/contact` (admin) · `POST privacy-requests/:id {status, resolution}` (admin)
- `GET export.csv` (admin) → anonymised published cases
- `GET audit?cursor=` (admin)

## Implementation notes (agreed deviations, recorded by coordinator)
1. `PATCH classification` also accepts `platform` and `restriction_type`; returns 409 `unpublish_first` while PUBLISHED.
2. Redaction uploads allowed in UNDER_REVIEW, NOTICE_REVIEWED, REDACTED, APPROVED, UNPUBLISHED, NEEDS_INFO; `DELETE attachments/:id` blocked while PUBLISHED.
3. Admin POST/PATCH JSON bodies must be `application/json` (415 otherwise). `unpublish {note?}`, `delete {reason?}`.
4. `GET submissions/:id` returns `has_link`/`has_contact`, never ciphertext. Consents newest first.
5. `/admin` → 308 `/admin/`; unauthenticated admin pages get plain-text 401/403.
6. JPEG metadata stripping drops the EXIF orientation flag (phone screenshots unaffected).
7. Privacy-request `details` are encrypted at rest; listing privacy requests requires moderator+.
8. v1.1: Access **service tokens** are accepted; identity is `service:<common_name>` and must exist in `admin_users`.
9. v1.1: public portal counters count only `source='public_form'` in every environment. In production, public case/media/stat queries also exclude `test_fixture`, and publishing a fixture is refused.
10. v1.1: `GET /api/public/config` adds `show_unverified_stats` (false in production) and `environment`. Public media cache is `max-age=60`.
11. v1.1: migration `0002_review_workflow.sql` adds `attachments.phash` and `submissions.dup_kind`.

## v2.0 additions (presentation layer only; evidence, originals, consents and moderation history unchanged)
Migration `0003_v2_presentation.sql` adds `public_cases.featured_rank`, `public_cases.restriction_type` (backfilled from the submission) and `attachments.preview_bytes`.
- `PublicCase` adds `restriction_type` and `featured: boolean`. Each media item adds an optional `preview_url`, `/api/public/media/<id>/preview`, present only when a preview exists.
- `GET /api/public/media/:id/preview` → small WebP preview of a REDACTED derivative (R2 `previews/<id>.webp`). It is served under the same rule as the full media: only while the case is live, never for originals. Returns 404 otherwise.
- `GET /api/public/cases?featured=1` → the admin-curated featured cases ordered by rank (single page, `next_cursor: null`).
- `POST /api/admin/attachments/:id/preview` multipart `image`:
  - Moderator or above; on a PUBLISHED case, admin only.
  - The image must be WebP, at most 800 px wide and 400 KB, with the same aspect ratio as the redacted derivative (±2%). Responses: 415, 413, 400.
  - Only for `redacted` attachments; otherwise 404. Audited.
  - The admin console generates the preview automatically after each redaction save.
- `GET /api/admin/featured` (viewer or above) → all live published cases with `featured_rank` and a preview image.
- `PUT /api/admin/featured {submission_ids: [≤12 distinct]}` (admin) → replaces the featured order. Only live published cases are accepted (409 `not_published`). Audited. Featuring never publishes or unpublishes anything.
- Delete and derivative removal also purge `previews/<id>.webp`.
