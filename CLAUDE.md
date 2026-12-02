# CLAUDE.md

Notes-to-self for future Claude sessions on `photo-match-next`. Read this
before making changes — it'll save a full re-read of the codebase.

## What this app is

A private, single-user Next.js tool for reconciling a backlog of WhatsApp
media exports (table `wa`) against a Google Photos library (`hashes`) and a
partner's library (`partner`), using perceptual-hash (pHash) similarity. The
user swipes through unmatched WA items one at a time, the app suggests
candidates ranked by Hamming distance / pixel distance, an auto-select
heuristic pre-picks the most likely match, and the user commits (or skips,
or undoes).

This is the Next.js rewrite of an earlier Flask app (`photo-match-pwa`,
mentioned in code comments) — most "port of X" comments refer to that.

It's a personal tool, not a product: hardcoded single-user auth, no tests,
inline styles everywhere (no CSS modules / styled-components), `page.tsx` is
one large 800-line client component. That's intentional for this project's
scope — don't "fix" it into a more conventional architecture unless asked.

## Stack

- **Next.js 15** (App Router, TypeScript, React 19) on **Vercel**
- **Supabase**: Postgres (with `pgvector` for Hamming-distance bit-string
  queries) + Auth (GitHub OAuth)
- **Backblaze B2** (S3-compatible API) for full-size original WhatsApp media
  previews — see "Cloudinary → B2 migration" below
- **IDrive e2** (S3-compatible API) for the small JPEG thumbnails (bucket
  `thumbnails`) — see "Thumbnails: IDrive e2" below
- **sharp** for server-side pixel-distance scoring (auto-select fallback)
- No ORM — raw `@supabase/supabase-js` `.from()` calls + 4 hand-written
  Postgres RPC functions for the pgvector queries (see
  `supabase-rls-and-rpc.sql`)

## Architecture map

```
src/app/page.tsx              ← THE app. One big client component (~800 lines):
                                 toasts, candidate grid, settings panel, keyboard
                                 shortcuts (←/→/n/p, Enter/c=commit, r=refresh,
                                 e=search wider, 1-9=pick candidate N),
                                 the by-id item cache + prefetch (see "Queue, ids
                                 and the item cache"), and the "Search wider"
                                 escalate button (fast → wide → exact).
src/components/WAMediaPreview.tsx
                               ← Full-size original media (photo/video) preview,
                                 shown only when item.filename starts with "Media".
                                 Fetches a signed URL from /api/media.

src/app/api/match/route.ts    ← GET: one unmatched wa item + hashes/partner
                                 candidates (via RPC) + pixel-distance scoring +
                                 auto-select id. This is the core business logic.
                                 `?id=<wa id>` picks the item (what the page uses;
                                 `resolved: true` if it is no longer unmatched),
                                 `?offset=N` picks the N-th item of the queue (older
                                 clients); `?mode=fast|wide|exact` picks the search
                                 depth (default fast).
src/app/api/match/queue/route.ts    ← GET: every unmatched wa id in queue order
                                 (timestamp desc, id asc), read in 1,000-row chunks
src/app/api/match/commit/route.ts   ← POST: set wa.id_hash (or mark processed)
src/app/api/match/skip/route.ts     ← POST: mark wa.processed = true
src/app/api/match/undo/route.ts     ← POST: revert last commit/skip
src/app/api/skipped/route.ts        ← GET ?offset=&limit=: skipped wa items (processed = true,
                                 id_hash null), timestamp desc / id asc, with presigned e2
                                 thumbnail URLs and the exact total. Only the Skip button
                                 produces this state in the UI (see "Known dead/legacy bits").
src/app/skipped/page.tsx      ← The /skipped screen (linked from the ⏭️ button in the main
                                 header): thumbnail grid, "Load more", detail sheet with
                                 WAMediaPreview, "Back to queue" = POST /api/match/undo with
                                 prev_id_hash null. Own small client component, no shared
                                 state with page.tsx.
src/app/api/media/route.ts    ← POST: { filename } → signed B2 GET URL for the
                                 full-size original (see lib/b2.ts)
src/app/api/health/route.ts   ← GET: liveness check (polled every 30s client-side)
src/app/api/version/route.ts  ← GET: git SHA / Vercel commit SHA, for Settings panel
src/app/api/warm/route.ts     ← POST: runs warm_match_index() after the response (202) so the
                                 database connection behind the next real search is warm;
                                 also records a stats row (and now and then compacts stats)
src/app/WarmUp.tsx            ← Client: pings /api/warm (n=1) every 15 s while the page is
                                 visible, never while a /api/match request is in flight
src/lib/inflight.ts           ← Counts in-flight /api/match requests (used by WarmUp)
src/lib/stats.ts              ← Long-term statistics: recordApiStat() / compactApiStats()
src/lib/hashIndex.ts          ← In-memory exact Hamming search over the hashes of `hashes` and
                                 `partner` (MATCH_ENGINE=memory|compare); see "In-memory matching"
supabase/migrations/20261114130000_hash_index_export.sql
                               ← export_hash_index(), get_hashes_rows(), get_partner_rows(),
                                 api_stats.engine
supabase/migrations/20261115120000_api_compare.sql
                               ← api_compare (verdicts of MATCH_ENGINE=compare) and its retention
                                 in compact_api_stats()
supabase/migrations/20261121120000_raise_authenticated_statement_timeout.sql
                               ← `alter role authenticated set statement_timeout = '30s'` (+ `notify pgrst,
                                 'reload config'`); see "Timeouts and function limits"
scripts/hash_index_parity/    ← Parity test: in-memory engine vs the SQL functions ('exact') on a
                                 local Postgres + pgvector (not a project dependency; see its README)

src/lib/types.ts              ← All shared request/response shapes
src/lib/thumbnails.ts         ← Deterministic e2 object-key builder for small JPEG
                                 thumbnails (wa/hashes/partner prefixes)
src/lib/e2.ts                 ← IDrive e2 (S3-compatible): presigned thumbnail URLs
                                 + server-side byte download for pixel distance
src/lib/pixelDistance.ts      ← sharp-based MAE pixel distance + fallback auto-select
src/lib/b2.ts                 ← Backblaze B2 (S3-compatible) signed-URL helper for
                                 full-size original media (NOT thumbnails)
src/lib/supabase-client.ts    ← Browser Supabase client (anon key)
src/lib/supabase-server.ts    ← Server Supabase client (SSR cookies, Route Handlers)
src/middleware.ts             ← Supabase session auth + owner check by GitHub user id

src/app/login/page.tsx        ← "Sign in with GitHub" button (passes prompt=select_account)
src/app/auth/callback/route.ts← OAuth code → session exchange

supabase-rls-and-rpc.sql      ← owner-only RLS policies (safe to re-run) + the 4 match_*_image/video() RPCs
                                 (each with a p_mode: fast | wide | exact)
supabase-auth-setup.txt       ← optional extra trigger (not installed) restricting auth.users to the owner's GitHub id
supabase/config.toml          ← Standard `supabase init` output; makes the repo usable by
                                 the Supabase CLI / GitHub integration
supabase/migrations/20261031120000_search_modes_for_match_functions.sql
                               ← The original p_mode (fast | wide | exact) functions.
                                 BROKEN as shipped: they failed on every call (see
                                 "explicit casts" below). Superseded by ...120200, then by
                                 20261103120100. Left as applied; never edit.
supabase/migrations/20261031120100_rebuild_hnsw_indexes.sql
                               ← (Re)builds the 4 HNSW indexes with m=32,
                                 ef_construction=200. Pure SQL, idempotent, skips
                                 tables that don't exist and indexes already done.
                                 SLOW on prod — run via psql first (see header).
supabase/migrations/20261031120200_fix_match_function_return_types.sql
                               ← Re-creates the functions with every output column cast
                                 to its declared type (the fix for ...120000). Itself
                                 superseded by 20261103120100, which keeps the casts.
supabase/migrations/20261106120000_rebuild_big_hnsw_indexes.sql
                               ← Same idempotent function as ...120100, as a new migration:
                                 rebuilds the two big HNSW indexes dropped for the
                                 normalized-columns work (the other two are skipped).
supabase/migrations/20261110120000_restrict_rls_to_owner.sql
                               ← Replaces every overlapping RLS policy with one owner-only
                                 policy per command (SELECT on all tables, UPDATE on `wa`),
                                 revokes TRUNCATE/TRIGGER/REFERENCES from `authenticated` and
                                 all table access from `anon`, pins `restrict_signup`'s
                                 search_path. supabase-rls-and-rpc.sql now creates the
                                 same owner-only policies (by user id), so re-running that
                                 file is safe.
supabase/migrations/20261103120000_normalize_columns_expand.sql
                               ← DDL for the normalized columns (lookup tables, new
                                 columns, URL builders) — see "Normalized columns".
supabase/migrations/20261103120100_match_functions_read_normalized_columns.sql
                               ← Supersedes ...120200: match_* rebuild url/size/location/
                                 origin/... from the normalized columns and no longer
                                 return `filesize`. Same text as supabase-rls-and-rpc.sql
                                 Part 4/5.
sql/normalize_columns/        ← Runbook (README.md) + manual psql scripts for that
                                 change: backfill, contract (drops old columns),
                                 VACUUM FULL. Deliberately not in supabase/migrations.
supabase/migrations/20261113120000_warm_match_index.sql
                               ← warm_match_index(): a few random searches so a fresh
                                 connection is warm for the next real request.
supabase/migrations/20261114120000_api_stats.sql
                               ← api_stats (raw rows) + api_stats_daily (rollup) +
                                 compact_api_stats(); owner-only RLS. See "Warm-up and
                                 long-term statistics".
sql/stats/report.sql          ← Read-only example queries for those tables (manual script)
sql/hnsw_recall_tests.sql     ← Recall/latency/behaviour checks for the match_* RPCs
                                 (a test, not a migration — deliberately not in
                                 supabase/migrations)
```

### Two completely separate "media" concepts — don't conflate them

1. **Thumbnails** (`src/lib/thumbnails.ts` + `src/lib/e2.ts`) — small JPEGs in
   the IDrive e2 bucket `thumbnails`, key convention
   `{prefix}/{chunkDir}/{prefix}_{id}.jpg`. Used for the candidate grid +
   pixel-distance scoring. `/api/match` puts presigned e2 URLs in
   `thumbnail_url` and the `SignedImage` component (`page.tsx`) renders them
   with a plain `<img>`.
2. **Full-size original media** (`src/lib/b2.ts` + `/api/media`) — the actual
   synced WhatsApp photo/video, shown in `WAMediaPreview` below the item card,
   only when `filename` starts with `"Media"`. This is what migrated from
   Cloudinary to Backblaze B2.

## Queue, ids and the item cache

The page works on the list of unmatched `wa` ids, not on queue positions.

- **Queue.** On load (and on ↻ / undo) the page reads `GET /api/match/queue`: all
  unmatched ids, ordered `timestamp desc, id asc` (about 3,600 ids, ~30 KB; the
  route reads them in 1,000-row chunks because PostgREST caps a response at 1,000
  rows). Position is `queue.indexOf(currentId)`; "N of count" in the UI is that.
- **Items.** `GET /api/match?id=<wa id>` is a primary-key lookup (no count, no
  ordering). Its result depends only on that item's own hash, so it stays valid
  when other items are committed or skipped. This is why the cache is keyed by id:
  the earlier offset-keyed cache went stale on every commit (the queue shifts, so
  the cached `offset + 1` became the new current item and Next showed it again).
- **Cache** (`page.tsx`): `Map<wa id, {data, ts}>`, 20 min TTL (presigned
  thumbnail URLs last 1 h), 30 entries, least recently used evicted first. Requests
  for one id are shared (`inflightRef`). Commit / skip only remove the id from the
  queue; nothing is invalidated. Undo re-reads the queue and shows the restored item
  (usually still cached).
- **Prefetch.** `pump()` keeps up to 2 requests running for the next 5 items, never
  while the item on screen is still loading; a failed prefetch is not retried for
  30 s. Constants `PREFETCH_AHEAD`, `PREFETCH_PARALLEL`, `CACHE_TTL`, `CACHE_MAX` at
  the top of the app-state section of `page.tsx`.
- **Optimistic commit.** Commit removes the item from the queue and shows the next one
  at once; `POST /api/match/commit` (with `keepalive`) finishes in the background.
  `committedRef` holds ids committed this session so `syncQueue` (↻ / undo) can't bring
  one back while it is still saving; on failure the id is removed from it, put back at its
  old queue position and an error toast names it (it is shown again if nothing else is on
  screen). Undo waits for the last commit's request (`lastCommitRef`), because its answer
  carries `prev_id_hash`. `pendingIds` drives the button state and a `beforeunload` warning.
  Skip and "search wider" are still synchronous.
- **Auto-advance off.** The committed item stays on screen but leaves the queue;
  `ghostPosRef` remembers the gap so Prev / Next still work.
- **Resolved elsewhere.** If an item was matched or skipped in another tab,
  `?id=` answers `resolved: true`; the page drops it from the queue and moves on.
- **URL hash.** The current id is kept in `#wa-<id>` (replaceState), so a reload
  reopens the same item; an id that is no longer in the queue falls back to the
  first item.
- **Not covered.** The queue is read when the page loads and on ↻ / undo, so items
  added by the scrapers appear after ↻.
- **Cold starts and prefetch.** Right after an idle period the first requests are
  answered from the database (`engine=db`, `rpc` 4–5 s) until the in-memory index
  has loaded; the first production logs of this design (2026-11-20) showed about
  30 s of that, with several prefetches in flight at once and nothing failing.
  If cold starts ever hit the statement timeout (30 s since 2026-11-21; see "Timeouts and function limits"), prefetch only while the last
  response came from `engine=memory` (not done yet).
- **History.** Commit `007784c` first fixed Next showing a stale item by clearing
  the whole offset-keyed cache; `c030139` replaced that design with the by-id cache
  described here.

## Auth model

Single allowed user, identified by their GitHub user id (`29537286`), in **three** places
that all need to stay in sync if it ever changes:
- `src/middleware.ts` (`ALLOWED_GITHUB_ID`) — blocks every request unless the
  user has a GitHub identity with that id (checked on `user.identities`, which
  the auth server sets; `user_metadata` is user-editable and not used)
- `public.restrict_signup` — the Supabase Auth "Before User Created" hook; lets a
  sign-up through only if `app_metadata.provider` is `github` and the GitHub id
  matches (migration `20261117130000_restrict_signup_by_github_id.sql`)
- RLS policies compare `auth.uid()` with the owner's Supabase user id (migration
  `20261117120000_owner_policies_by_user_id.sql`)
- (the GitHub OAuth app itself has no allowlist — anyone can attempt sign-in,
  middleware + the sign-up hook are what actually gate access)

The login button calls `signInWithOAuth` with `queryParams: { prompt: 'select_account' }`,
so GitHub shows its account chooser instead of silently reusing the signed-in account
(this is how you switch accounts in the iOS PWA). Keep it when changing the sign-in code.

No service-role key is used anywhere (by design — see git history /
code comments about its removal). All DB and Storage access goes through
the authenticated user's JWT. RLS limits every table to the owner's user id
(`auth.uid()`), see migration
`20261110120000_restrict_rls_to_owner.sql`: `authenticated` gets SELECT on
`hashes`, `partner`, `wa` and the lookup tables, and UPDATE on `wa` (the
commit / skip / undo routes), nothing else. There are no INSERT/DELETE
policies: the scrapers write through direct database connections, which
bypass RLS. `anon` has no access to these tables.

## Cloudinary → Backblaze B2 migration (done — see below)

**Status: migrated.** The app used to fetch full-size WhatsApp media previews
from Cloudinary; it now fetches them from Backblaze B2. If you're reading
this before doing that migration, it's already done — check git log /
just re-read `src/lib/b2.ts`.

What changed:
- Deleted `src/lib/cloudinary-search.ts`, `src/app/api/cloudinary/media/route.ts`,
  `src/app/api/cloudinary/sign/route.ts` (the last one was already dead code —
  not called from any client). Removed `cloudinary` and `next-cloudinary`
  (also unused — no `CldImage`/`CldVideoPlayer` anywhere) from `package.json`.
- Added `src/lib/b2.ts` (S3-compatible client + key-builder + presigned-URL
  helper) and `src/app/api/media/route.ts` (replaces `/api/cloudinary/media`).
  Added `@aws-sdk/client-s3` + `@aws-sdk/s3-request-presigner`.
- Updated `WAMediaPreview.tsx` to call `/api/media` and drop the now-unused
  `resourceType` field in the request body.

**Why this was a net simplification, not just a swap:** Cloudinary's old
"Dynamic Folders" sync mode assigned every asset a random Base64 `public_id`,
so the old code needed a rate-limited Search API call (cached via
`unstable_cache`, `revalidate: false`) just to translate a known filename
into Cloudinary's internal id before it could even sign a URL. B2 object
keys are just the literal path — **as long as the upload/sync pipeline
preserves the original `wa.filename` relative path as the B2 key**, the new
route builds the key with one string concatenation. No search, no cache
layer, no Cloudinary Search API quota to worry about.

**What was lost:** Cloudinary applied an on-the-fly resize
(`crop:'limit', width:960`) to every served image. B2 has no transform
pipeline, so `/api/media` now serves the original file as-is —
`WAMediaPreview` already renders at `width:100%; height:auto` so this is a
bandwidth/cost concern, not a correctness one. If it matters, resize at
upload time in the sync pipeline, or add a `sharp`-based resize step in the
route (sharp is already a dependency — see `pixelDistance.ts`).

**Required env vars** (replace the old `CLOUDINARY_*` ones, which can be
deleted from Vercel project settings):
```
B2_APPLICATION_KEY_ID   # from a B2 Application Key — NOT the master key
B2_APPLICATION_KEY      # the matching secret
B2_BUCKET_NAME          # bucket holding the synced "Media/..." files
B2_ENDPOINT             # e.g. https://s3.us-west-004.backblazeb2.com
B2_REGION               # e.g. us-west-004 — must match the bucket's region
B2_MEDIA_PREFIX         # optional. Set only if files live under a folder
                        # rather than at bucket root (mirrors the old
                        # gphoto_phash_media/ Cloudinary root folder).
```

**Pending action item for the user:** the actual media files need to exist
in the B2 bucket at the right keys (`{B2_MEDIA_PREFIX}/{wa.filename}`) for
this to work — this migration only changes how the app *reads* media, not
how/whether it got uploaded to B2 in the first place. If there's a separate
sync script (akin to whatever ran `cloudinary sync -O type authenticated`
before), it needs to be repointed at B2.

## Thumbnails: IDrive e2

The small JPEG thumbnails (`wa` / `hashes` / `partner`, ~253k objects, ~0.9 GB)
live in an IDrive e2 bucket named `thumbnails` (S3-compatible), not in
Supabase Storage. They used to be Supabase Storage objects; the 253k
`storage.objects` rows were the biggest table in the database (226 MB
including indexes), which is why they moved. The key layout did not change:
`{prefix}/{chunk:06d}/{prefix}_{id}.jpg`, chunk = `floor(id/1000)*1000`.

- `src/lib/e2.ts` — S3 client for e2. `presignThumbnailUrl(key)` is a local
  HMAC (no network call, no HeadObject); `downloadThumbnailBytes(key)` is a
  server-side GetObject used for the pixel distance.
- `/api/match` downloads thumbnails by key for the pixel distance, then
  replaces every `thumbnail_url` in the response with a presigned URL (1 h).
  The browser just renders `<img src>` (`SignedImage` in `page.tsx`); there is
  no per-image Supabase round trip any more. An empty `thumbnail_url` means e2
  isn't configured on the server and shows the placeholder.
- Writers: the phash scrapers (`thumb_store.py` there) with a read/write key.
  The app only needs a read-only key.

**Env vars** (Vercel project `gphoto`):
```
E2_ACCESS_KEY_ID        # read-only e2 access key limited to the bucket
E2_SECRET_ACCESS_KEY    # the matching secret
E2_ENDPOINT             # the account's e2 S3 endpoint (https://…)
E2_REGION               # the bucket's region name
E2_BUCKET               # optional, default "thumbnails"
E2_PATH_STYLE           # optional, default path-style; "false" = virtual-hosted
```

**Status (2026-11-17).** Done. The cutover happened on 2026-11-08: all 253,779
thumbnails were backfilled to e2 (verified: 0 missing, 0 size mismatches) and
the app and the phash scrapers use e2. On 2026-11-17 `cleanup.py --yes` deleted
all 253,783 objects from Supabase Storage (the 253,779 thumbnails plus 4 orphans
that were saved locally first), and `VACUUM FULL storage.objects` took that
table from 112 MB to 88 kB and the database from 399 MB to 183 MB. The Storage
bucket has since been deleted and `storage.objects` has no policies left. There
is no Supabase copy to roll back to any more: e2 holds the only copy. (e2 then
had 254,290 objects: the 253,779 plus 511 written there by the scrapers.)

**Setup gotchas**
- `E2_ENDPOINT` is the bare regional endpoint (`https://s3.<region>.idrivee2.com`),
  never the bucket's own hostname (`thumbnails.s3.…`): with the bucket name in
  the host every call fails with `NoSuchKey`. The bucket is in Frankfurt (e2
  calls the region "Frankfurt-2"; S3 region name `eu-central-1`).
- Vercel functions run in `fra1` (`vercel.json` `regions`), next to the
  Supabase database in Zurich and the EU bucket.
- The app needs only a read-only e2 key; the scrapers and the migration
  scripts use a read/write key.
- Orphans (Supabase objects with no DB row; 4 on 2026-11-08) are never copied
  to e2. `backfill.py --orphans-dir <folder>` downloads them, and
  `cleanup.py` refuses to delete anything until they are there (or you pass
  `--discard-orphans`). `orphan_lookup.py --config <config.json> --orphans-dir
  <folder>` (read-only) computes each orphan's phash and lists the closest rows
  in `hashes` and `partner` by Hamming distance, to see whether an orphan belongs
  to a row that still exists (0-4 bits: very likely the same item; the DB hash is
  of the full-size original, so a thumbnail may differ by a few bits).

The one-time migration scripts (`backfill.py`, `cleanup.py`, `orphan_lookup.py`, the `VACUUM FULL`
SQL in `sql/thumbnails_to_e2/`) and their runbook — cutover order, what each
number in the output means — are in `scripts/thumbnails_to_e2/README.md`.

## Known dead/legacy bits worth knowing about

- `POST /api/match/commit` with no `hash_id` (marks the item processed, same state as
  `/api/match/skip`) is not called by the UI: `doCommit` in `page.tsx` refuses to run
  without a selected or auto-selected candidate. Likely a leftover from the Flask app.
  If it is ever used, its items will show up on `/skipped` like skipped ones.
- `WAMediaPreviewProps.path` — explicitly marked unused in a comment
  ("the full relative path is encoded in filename itself"). Still passed
  in some callers maybe; harmless to leave, fine to remove if touching that
  component anyway.

## Duration/resolution/filesize badges: `wa` schema constrains what's possible

`wa`'s actual columns (confirmed from `table_wa.txt`): `id`, `filename`,
`timestamp`, `id_hash`, `processed`, `filetype`, `duration`, `hash_bit`,
`video_thumb_hash_bit`. **No `size` or `filesize` column** — so there's no
`wa`-side reference value to compare a candidate's resolution or file size
against. This shapes the three badges differently:

- **⏱ Duration** — `wa.duration` exists, so this stays a relative
  comparison: `closenessVariant(c.duration, waDuration)` in `page.tsx`
  (green within 5%, yellow within 25%, red beyond, grey if either side is
  missing).
- **Resolution** (`c.size`, e.g. `"1920x1080"`) — no `wa` reference
  available, so this uses **absolute** thresholds instead
  (`resolutionVariant` in `page.tsx`):
  - Video, by short side (orientation-independent): ≥1080px → green
    (1080p+), ≥720px → yellow (720p), below → red (<720p).
  - Image, by total megapixels: ≥8MP → green (full smartphone-camera
    resolution), ≥1.5MP → yellow (WhatsApp "HD" quality range), below →
    red (WhatsApp default/low-res compression).
  - These cutoffs are a judgment call, not a spec from WhatsApp/phone
    vendors — tune the constants in `resolutionVariant` if real-world
    candidates cluster differently.
- **Filesize** (`c.filesize_bytes`) — same absolute-threshold
  philosophy as resolution, applied to bytes instead of pixels
  (`filesizeVariant` in `page.tsx`). `filesize_bytes` is the only file-size
  field: the legacy `filesize` text column was merged into it (see "Normalized
  columns" below), so there is no text fallback any more:
  - Video: ≥8MB → green, ≥1MB → yellow, below → red.
  - Image: ≥2MB → green, ≥200KB → yellow, below → red.
  - These are a rough proxy for the same three tiers as resolution (full
    capture / WhatsApp HD / WhatsApp default), not a measured mapping —
    tune them if real files land somewhere unexpected. `partner` didn't
    select a file size at all until the technical-metadata migration below —
    see that section for what's now available on both tables.

`WAItemCard` only ever shows `wa`'s own `duration` badge (uncolored, it's
the reference point) — no size/filesize badges there since `wa` has neither
column.

## Technical/codec metadata badges (migration_technical_metadata.sql)

Source: `frontend_changes.md` (from the `phash` repo). Adds 8 new columns to
both `hashes` and `partner` — all `NULL` on rows inserted before the
migration, and the four JPEG-only fields are `NULL` on any non-JPEG file.
`jpeg_quant_tables` (raw per-row DQT arrays) is deliberately **not**
selected by any RPC — nothing in the UI needs the raw table, only the
derived `jpeg_quality` estimate; shipping it would be a lot of JSON for no
display purpose.

All four RPC functions (`match_hashes_image/video`, `match_partner_image/
video` in `supabase-rls-and-rpc.sql`) now return the other 7 columns as a
plain passthrough. This required a `DROP FUNCTION` before each
`CREATE OR REPLACE` — Postgres treats an added output column as a return-
type change, which `CREATE OR REPLACE` alone refuses to do — so **re-run
`supabase-rls-and-rpc.sql`** to pick this up.

Badges added to `CandidateCard` (`page.tsx`), all with a 3-tier good/ok/bad
judgment call — tune if real data clusters differently than guessed here:

- **Q:N (`jpeg_quality`)** — `jpegQualityVariant`: ≥85 → green, ≥65 →
  yellow, below → red. JPEG only; badge doesn't render for other formats.
- **Chroma subsampling (`pixel_format`)** — `chromaInfo` derives a label
  from ffprobe's raw `pix_fmt` (no column stores this pre-formatted): 4:4:4
  → green, 4:2:2 → yellow, 4:2:0 → yellow. Note both 4:2:2 and 4:2:0 land on
  yellow now — 4:2:0 being anything other than green does **not** mean
  something's wrong, it's the near-universal default for consumer
  photos/video, not a defect. Unrecognized `pix_fmt` values are shown
  as-is, uncolored.
- **HDR/wide-gamut (`bit_depth` + `color_primaries`)** — `hdrInfo`: flags
  "HDR" (green — a genuine step up) only when both a >8-bit depth AND
  non-standard primaries line up together; "SDR" (yellow — the ordinary
  baseline, not something to celebrate) when neither does; a middle
  "N-bit" or bare primaries-name (also yellow) when only one signal fires,
  since either alone is a weak/noisy indicator on its own. `smpte432`
  (Display P3) and `bt470bg` (PAL/SECAM) are included in the "standard"
  primaries list alongside `bt709`/`smpte170m` — common, ordinary values
  that shouldn't trip the wide-gamut/HDR flag on their own. Renders
  nothing when both inputs are NULL, rather than defaulting to "SDR" from
  missing data.
- **Color profile (`color_space` + `color_transfer`)** — `colorProfileInfo`:
  the everyday SD/HD baseline (`bt709`/`smpte170m`/`bt470bg` space with a
  `bt709`/`smpte170m`-style transfer — e.g. `"bt709/bt709"`,
  `"smpte170m/bt709"`, `"bt470bg/smpte170m"`) is yellow, not green — it's
  just standard, not exceptional. Green is reserved for a genuinely wide
  space paired with an HDR-style transfer (e.g. `"bt2020nc/arib-std-b67"` —
  BT.2020 + HLG). Red is for values that match neither list on either axis.
  Deliberately separate from the HDR badge above (different columns:
  `color_space`/`color_transfer` here vs. `bit_depth`/`color_primaries`
  there) — a file can land in either independently.
- **Color range (`color_range`)** — `colorRangeInfo`: `"pc"` (full 0-255) →
  green, `"tv"` (limited 16-235) → yellow (this is the default convention
  for most consumer video/JPEG, not a defect, hence yellow rather than
  red), anything else → red as an unrecognized value.

None of these have a `wa`-side reference to compare against (same
constraint as resolution/filesize above) — they're all absolute
judgment-call thresholds on the candidate's own value.

**Partner and hashes badges are guaranteed identical by construction**, not
by coincidence: `HashCandidate`/`PartnerCandidate` both extend the same
`TechnicalMetadata` interface, `technicalMetadataFrom()` in `route.ts` maps
both RPC row shapes through identical field names, and `CandidateCard`
renders every technical/duration/resolution/filesize badge off `c.<field>`
with no source-specific branching — the only conditionally-rendered fields
are the ones that are genuinely source-specific (`origin`, `camera_name`,
`location` only exist on `HashCandidate`; there's no partner equivalent in
the schema, not a UI oversight).

## Video hashing: two independent hash spaces, never cross-compared

Video hashing uses two different sources, and each side of a comparison must
be the *same* hash type — never mix them:

- `hash_bit` — whole-video hash from the `videohash2` Python package.
  Imperfect on its own (source of the second hash below).
- `video_thumb_hash_bit` — `imagehash` hash of the video's first frame.

Both `wa` and `hashes`/`partner` store both columns for genuine video rows.
`match_hashes_video`/`match_partner_video` (in `supabase-rls-and-rpc.sql`)
compare `wa.hash_bit` only to the candidate's `hash_bit` (**H:** badge), and
`wa.video_thumb_hash_bit` only to the candidate's `video_thumb_hash_bit`
(**T:** badge) — two separate distances, never crossed.

**Candidate search uses `thumb_hamming` only.** `hash_bit` (videohash2) isn't
reliable enough on its own to drive candidate selection or thresholding, so
it plays no part in either the top-50 candidate-widening query or the
`<= HAMMING_THRESHOLD` filter — a candidate is kept purely on
`thumb_hamming`. (In `exact` mode that two-branch widening is replaced by one
full scan comparing `COALESCE(video_thumb_hash_bit, hash_bit)` to the thumb
hash, capped at the 50 closest rows overall instead of 50 per branch — same
rule, applied to every row. See the next section.) `hamming` (**H:**) is still computed and returned on every
row that has it (for display / manual judgment), it just never decides
whether a row appears at all.

**Edge case — GIFs:** an animated GIF lives in `hashes`/`partner` as a plain
image row (`imagehash` of frame 1, `video_thumb_hash_bit` is NULL), but gets
transcoded to MP4 on the `wa` side. There's no dedicated GIF handling — when
a candidate row has no `video_thumb_hash_bit`, its `hash_bit` is treated as
directly comparable to `wa.video_thumb_hash_bit` (both are "first frame"
hashes) and reported as `thumb_hamming`/**T:**. `hamming`/**H:** is NULL for
these rows since there's no video hash on that side to compare.

`page.tsx`'s `CandidateCard` colors **H:** with the full 3-tier good/ok/bad
`hammingClass()` for both images and videos — it's only ever populated for a
genuine same-hash-type comparison (video-to-video or image-to-image), so the
usual scale applies. **T:** (first-frame hash) keeps the simpler 2-tier
green/grey `lowDistanceVariant` for video candidates, since it can be either
a true thumb-to-thumb comparison or the GIF-as-image fallback, and those
aren't calibrated the same way. Image candidates never show T:.

## HNSW recall and search modes (added Oct 2026)

**The bug this fixed.** The `match_*` functions used to filter with
`WHERE hash_bit <~> q <= threshold ORDER BY hash_bit <~> q LIMIT 50`. The
`ORDER BY` lets the planner use the HNSW index, but HNSW returns only about
`hnsw.ef_search` (default 40) nearest candidates and the `WHERE` is applied
*afterwards* to those. When none of the 40 clears the threshold, you get zero
rows — silently, no error — even if exact matches exist. It was found on a
real item whose two distance-0 matches in `hashes` were never returned while
`partner` found its match. Which plan the planner picks varies, so the failure
was intermittent and invisible: "no candidates" looked the same as "no match".

**What was measured** (one Supabase instance, `hashes` ≈ 153k rows with ~8%
duplicate hashes, `partner` ≈ 86k rows; numbers will drift as data grows):

| | Misses |
|---|---|
| Old index (m=16, ef_construction=64), synthetic queries, ef_search 40 | 18 of 323 queries |
| Rebuilt (m=32, ef_construction=200), synthetic, ef_search 40 | 1 of 643 |
| Rebuilt, synthetic, ef_search 400 | 0 of 305 |
| Rebuilt, **real `wa` queries**, ef_search 40 | 6 of 1,000 queries (18 of 5,720 matches) |
| Rebuilt, **real `wa` queries**, ef_search 400 | 0 of 400 (2,066 matches) |

"Synthetic" = rows from `hashes` with ~8 random bits flipped. The rebuild
helped far more on synthetic queries than on real ones; `ef_search = 400` is
what removed the remaining misses on real data. Warm latency on `hashes`:
fast ≈ 3 ms, wide ≈ 21 ms (13–74 ms seen), exact ≈ 35 ms; exact on `partner`
≈ 15 ms. The very first `partner` exact run took ~1.5 s versus ~15 ms on the
next three (cause not established — don't read much into a single slow call).

**The design.**
- Three modes, chosen per call via the optional `p_mode` argument of each
  `match_*` function: `fast` (ef_search 40, the default), `wide` (400),
  `exact` (no index). All four HNSW indexes are built with `m = 32,
  ef_construction = 200`.
- The UI starts every item on `fast`. The **Search wider** button (key `e`)
  re-runs the *same item* (by id) at `wide`, then `exact`. The API echoes
  `search_mode` in the response, and the UI derives its current level from
  that — so cached data carries its own level. Anything that fetches an item
  fresh (↻, or navigating to an item that is not cached) starts on `fast`; an
  escalated result stays in the cache with its item and is shown as the user left
  it (a background `fast` prefetch never replaces a wider result). Prefetch is
  always `fast`.
- Why not just always use `exact`? It's ~35 ms and can't miss, and was the
  simplest option; the escalation design was chosen instead to keep `fast`
  quick for the common case. If maintaining it becomes a chore, switching the
  default to `exact` is a one-line change in `route.ts` (`parseMode`) plus
  dropping the HNSW indexes. Since then an in-memory exact scan has been added
  (`MATCH_ENGINE=memory`, see "In-memory matching (MATCH_ENGINE)"): when it
  answers, the modes are moot (it reports `exact` and the button is hidden); they
  only apply when the database answers (engine not configured, fresh instance,
  any fallback).

**How it's wired — things not to "simplify".**
- **Where the current text lives.** The functions as deployed are in
  `supabase/migrations/20261103120100_match_functions_read_normalized_columns.sql`
  (identical to `supabase-rls-and-rpc.sql` Part 4/5; they read the normalized
  columns). Everything below — the modes, `set_config`, the casts, the `OFFSET 0`
  fence — is unchanged in them. The earlier migrations (`…120000`, `…120200`) are
  history.
- The functions are `plpgsql`, not `sql`, so they can call
  `set_config('hnsw.ef_search', …, true)` (transaction-local, so it can't leak
  across pooled connections). Both `fast` and `wide` set it explicitly, so
  `fast` never inherits a wider value. Because of `set_config` they are
  `VOLATILE`, not `STABLE`.
- `#variable_conflict use_column` is required: `RETURNS TABLE` columns are
  plpgsql variables and unqualified `id`, `filename`, … would otherwise be
  "ambiguous".
- **Every output column is explicitly cast to its declared type**
  (`a.duration::integer AS duration`, …). plpgsql's `RETURN QUERY` needs an
  exact type match; the old `LANGUAGE sql` functions applied assignment casts,
  so they tolerated tables whose types differ from the declarations — and
  production's do (`hashes.duration` is `double precision`). The first version
  of the new functions omitted the casts and failed on every call in every
  mode ("structure of query does not match function result type"); because
  `fast` swallows RPC errors the app just showed "no candidates". Fixed by
  migration `…120200`. float → integer rounds, as before. Don't drop the casts.
- `SET plan_cache_mode = force_custom_plan` keeps the planner choosing the HNSW
  index from the real parameter values on every call.
- The `exact` branches use `OFFSET 0` as an optimisation fence. Without it the
  planner can push the `ORDER BY` into the HNSW index and the filter stops
  being exact. Verified plan: Seq Scan + Sort.
- `route.ts` only sends `p_mode` when it isn't `fast` (`withMode`), so the app
  keeps working against a database that hasn't had the migration yet. RPC
  errors used to be swallowed into an empty list; they're now logged, and in
  `wide`/`exact` they're thrown so the user isn't told "nothing found" by a
  search that never ran.
- The old overloads `(text, integer)` / `(text, text, integer)` must be dropped
  (the migration and `supabase-rls-and-rpc.sql` both do this): left in place, a call without `p_mode` would be
  ambiguous.

**Operational notes.**
- Index builds must run from `psql` over a direct/session connection (port
  5432), with `max_parallel_maintenance_workers = 0` and `statement_timeout =
  0`. In the SQL editor they fail three ways we hit: shared-memory error from
  the parallel build, the statement timeout, and "Failed to fetch" when the
  browser connection drops (the build kept running server-side).
- `supabase/migrations/20261031120100_rebuild_hnsw_indexes.sql` builds `_idx2`
  indexes next to the old ones and swaps them in per index; re-running it
  rebuilds nothing. It's plain SQL so the Supabase CLI/GitHub integration can
  apply it, but it runs the whole file at once with the runner's own limits,
  so on a populated database run it via `psql -f` first (the integration then
  finds nothing left to build). Pushing to the production branch is what makes
  the integration apply pending migrations — do the psql step before that.
- No `CREATE INDEX CONCURRENTLY` (can't run in a transaction); the brief write
  lock is accepted for this single-user app.
- **Re-run `sql/hnsw_recall_tests.sql` (Part 1) when the data has grown by
  ~25–50%, after a bulk import, after any index rebuild or pgvector upgrade,
  after changing `HAMMING_THRESHOLD`, or when a known match goes missing.**
  Target: `wide_miss_q = 0`. If `wide` ever misses, raise the 400 (cap 1000)
  in the SQL or make `exact` the default. If `MATCH_ENGINE=memory` is the live
  engine, HNSW recall only matters for the database fallback, so the re-test is
  less urgent.
- pgvector's iterative scans (`hnsw.iterative_scan`) were tried and rejected:
  `strict_order` still missed; `relaxed_order` found the matches but was no
  faster than `exact`.
- Known weak spot, untested: in `fast`/`wide` the video functions' second
  candidate branch filters `video_thumb_hash_bit IS NULL` *after* an HNSW scan
  on `hash_bit`, so video rows can use up candidate slots. `exact` avoids it. Checked 2026-11-21: only 10,517 of about 153k `hashes` rows (6,312 of about 86k `partner` rows) have a video thumb hash, and one image-branch search at `fast` returned 43 rows (limit 50), so few slots are lost to video rows; recall for this branch is still unmeasured.
- The SQL was validated on scratch Postgres 16 + pgvector 0.8.0 databases with
  synthetic data (modes behave as described, `exact` returns exactly the
  brute-force result set), not against the production instance. **The scratch
  tables must use column types that differ from the function declarations**
  (e.g. `duration double precision`, `id bigint`, `varchar` text columns) —
  the first version passed on a scratch DB whose types matched exactly and
  then failed in production. After applying any function change there, run
  `sql/hnsw_recall_tests.sql` Part 4d (smoke test) and Part 1 (recall).

## Things to double check before assuming they're still true

- The hardcoded owner GitHub id (`ALLOWED_GITHUB_ID` in `middleware.ts`, also in
  `public.restrict_signup`) —
  confirm it's still current before changing auth behavior.
- `HAMMING_THRESHOLD` env var (default `10` if unset) governs match
  sensitivity in `/api/match` — ask before changing the default. Changing it
  changes HNSW recall too: re-run `sql/hnsw_recall_tests.sql` (its threshold is
  hardcoded as `10`).
- The `fast`/`wide` search widths (40 / 400) are hardcoded in the SQL
  functions, not env vars.
- This file may drift from the code over time. If something here
  contradicts what you read in the actual source, the source wins — update
  this file to match.

## Working conventions for this project

- **Migrations are applied by the Supabase GitHub integration**, which runs each
  new file in `supabase/migrations/` when it lands on `master`. Don't run
  migration SQL through the Supabase connector (owner preference): commit it and
  let the integration apply it. A slow index rebuild may need a one-off `psql`
  run first (see the HNSW section). Read-only and diagnostic queries (`EXPLAIN`,
  `sql/stats/report.sql`, `sql/hnsw_recall_tests.sql`) are fine through the
  connector.
- Don't deliver changes as a `tar.gz` (owner preference, 2026-11-10); present
  files individually, or push when asked.
- The git history of this repo was rewritten on 2026-11-17 (author e-mail addresses
  and file text). Every commit SHA from before that date changed, so SHAs quoted in
  old notes or chats no longer exist; local clones need
  `git fetch origin && git reset --hard origin/master`.
- Schema/function changes go in `supabase/migrations/<YYYYMMDDHHMMSS>_name.sql`:
  plain SQL, idempotent, no `psql` meta-commands (`\set`, `\gexec`, …), and
  keep `supabase-rls-and-rpc.sql` in sync for fresh installs. Never edit a
  migration that may already have been applied — add a new one (that's why
  `…120200` exists). Test a migration
  with the real runner before committing: `supabase db push --db-url
  postgresql://…?sslmode=disable` against a scratch database (this is how the
  HNSW migrations were verified).
- No test suite exists; verify changes with `npx tsc --noEmit` and
  `npx next build` rather than assuming. `next build` needs
  `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` set (placeholder
  values are enough to check that it compiles). `next lint` is not usable yet:
  there is no ESLint config, so it stops at an interactive setup prompt.
- Pushing to `master` deploys to Vercel production straight away; runtime logs
  (Vercel MCP or dashboard) are the first place to look afterwards. Hobby keeps
  only 1 hour of them. `/api/match/queue` logs nothing, so check it through the
  page or the request log rather than the function logs.
- **Commit a shared-type change together with every file that uses it.** `next build`
  type-checks on every push, so a commit that changes `src/lib/types.ts` or an API
  response shape without the components that read it fails its Vercel build. This
  happened once during the column normalization (types and route in one commit,
  `page.tsx` in the next): production stayed on the previous deployment, but it is
  avoidable. When a rollout is split over several commits, each one must still
  type-check.
- Keep the inline-style, single-file-component conventions already in
  `page.tsx` unless explicitly asked to refactor.

## Normalized columns (database-size reduction)

`hashes`/`partner` used to store several values as bulky text. They are now
stored compactly and **rebuilt by the `match_*` functions**, so the JSON the
app receives is unchanged — with one exception: `filesize` (text) no longer
exists in the RPC output, types or UI.

| Was (text/jsonb) | Now | Rebuilt as |
|---|---|---|
| `url` | `photo_id` (NOT NULL, `^[A-Za-z0-9_-]+$`) | `gphoto_photo_url()` / `gphoto_partner_photo_url()` |
| `location` (maps URL) | `lat`, `lon` (`float8`) | `gphoto_location_url(lat, lon)` |
| `size` ("W × H") | `width`, `height` (`int4`) | `width || ' × ' || height` |
| `origin`, `camera_name`, `location_name` | `origin_id`, `camera_name_id`, `location_name_id` → `origins`, `camera_names`, `location_names` | scalar sub-selects |
| `jpeg_quant_tables` (~1.5 KB jsonb/row) | `quant_profile_id` → `jpeg_quant_profiles` (keyed by md5 of the jsonb; not exposed via RLS) | not returned |
| `filesize` (text) | merged into `filesize_bytes` | — |

Things to remember:
- **Current state (updated 2026-11-23).** The column normalization is finished on the
  live DB (runbook steps 0–6): the old columns are dropped (contract), both
  tables were `VACUUM FULL`ed, and the two big HNSW indexes were rebuilt by
  migration `20261106120000_rebuild_big_hnsw_indexes.sql` (m = 32,
  ef_construction = 200). Database size: ~420 MB before, 288 MB with the big
  indexes dropped, ~397 MB with them back — the net saving of this work is
  small. The big remaining item was moving thumbnails out of Supabase Storage
  (`storage.objects`: 253k rows, 226 MB including indexes, 898 MB of files):
  the move to IDrive e2 is done as of 2026-11-08 (see "Thumbnails: IDrive
  e2"), and the Supabase copy was deleted and vacuumed on 2026-11-17: the
  database is now 183 MB (from 399 MB; re-checked read-only on 2026-11-23: 184 MB,
  `storage.objects` 0 rows / 88 kB, no Storage buckets and no `storage.objects`
  policies left on the project).
  After the rebuild,
  Part 1 of `sql/hnsw_recall_tests.sql` showed zero misses for `fast` and
  `wide` against `exact` in all four tests (200 samples each); Parts 2–3 were
  not re-run. The deployed match route served requests without errors after the
  contract. The webos TV app was redeployed from the commit that reads the
  normalized columns (its first attempt on 2026-11-06 failed because the TV
  was unreachable) and the location check on the TV passed on 2026-11-09.
- **`filesize_bytes` is mixed precision.** Rows scraped after the technical-
  metadata migration have the exact on-disk size; older rows were back-filled
  by parsing Google Photos' display text with decimal units (KB = 1000), i.e.
  display precision. For MB-sized files Google's "backed up" size also often
  differs from the downloaded file. Fine for the good/ok/bad badge tiers; do
  not treat it as exact.
- The partner-library id is hard-coded in `gphoto_partner_photo_url()` (and in
  `partner.py`). A URL for any other library is refused by the scraper.
- The lookup tables need the owner-only SELECT policy (the functions are
  SECURITY INVOKER, so RLS applies to the caller). `jpeg_quant_profiles` deliberately has none.
- Inserts without a valid `photo_id` are rejected by the database
  (`NOT NULL` + `CHECK`) once the contract step has run; the scrapers also
  validate before inserting.
- A table rewrite (`VACUUM FULL`, or any `ALTER` that rewrites) rebuilds the
  HNSW indexes. Updating every row without dropping them first is slow
  (≈3 ms/row per HNSW index on a 15k-row copy). See
  `sql/normalize_columns/README.md` for the procedure that was used.
- **Look for stuck sessions before DDL on `hashes`/`partner`.** `DROP INDEX`,
  `ALTER TABLE` and `VACUUM FULL` need an exclusive lock, and a scraper connection
  sitting `idle in transaction` (it only ran a SELECT but never committed or rolled
  back) holds a share lock that blocks them until the statement timeout (about
  2 minutes through the Supabase connector). During the normalization an index drop
  timed out for this reason until four such sessions, some of them days old, were
  terminated. Check first:
  `select pid, state, now() - xact_start as age, left(query, 60) from pg_stat_activity where state like 'idle in transaction%';`
  The scrapers were fixed afterwards (phash `CLAUDE.md`, "Idle-in-transaction
  connections"), but crashed or older clients can still leave such sessions.
- **Postgres regex gotcha: `\b` is a backspace, not a word boundary; use `\y`.** The
  first draft of the file-size parser used `\b`, matched nothing, and was caught
  only because the backfill's verification block (every old value must be
  reconstructible from the new columns) refused to pass. Keep such a check in any
  future backfill.

## Warm-up and long-term statistics

- **Why a warm-up.** On the Free plan's Nano compute (about 0.5 GB RAM) a fresh
  database connection is slow on its first searches (1-2 s each) and speeds up
  to about 25 ms after a few dozen random searches; the warmth belongs to the
  connection, not the database. `WarmUp` (mounted in `layout.tsx`) pings
  `/api/warm?n=1` every 15 s while the page is visible, when it loads and when it
  becomes visible again. The ping is skipped while an `/api/match` request is in
  flight (`apiFetch` in `page.tsx` counts them via `src/lib/inflight.ts`) and runs
  in the next gap (400 ms after the last request finishes). The mechanism is
  unproven (per-connection cold cost; the API layer probably closes idle
  connections after a while). In-memory matching is the alternative if this is
  not enough.
- **Diagnostics behind the warm-up (2026-11-13).** Before it, 27 `/api/match`
  requests (all `fra1`) had a median total of 1.6 s for a fast image search (p90
  3.4 s), with the `match_*` RPC at a median 1.2 s (73 ms to 2.8 s) and about 80%
  of the time; videos took 3.4 to 7.6 s, wide 5.4 and 6.0 s, exact 1.9 and 2.4 s.
  The e2 download had a median of 156 ms; every other phase stayed under 0.2 s.
  `EXPLAIN (ANALYZE, BUFFERS)` of the fast image search on `hashes`, through the
  Supabase connector, always showed the right plan (HNSW index scan, `ef_search`
  40, all buffers hits, no reads). A hash the connection had not searched before
  took 1.7 to 2.1 s; the identical query again 4 to 5 ms; a one-bit-different hash
  in a separate call was slow again (1.8 s), but inside one session it took 1.9 ms,
  and 60 random searches in one session went from about 970 ms to about 25 ms by
  roughly the 45th. So the cost belongs to the connection, not to the query or to
  shared-buffer contents. `pg_prewarm` on both big HNSW indexes (8,874 and 5,162
  blocks) did not help (a new hash still took 1.9 s) and was removed again;
  `pageinspect` cannot be installed (needs superuser). Likely cause, unproven: the
  first-touch cost of a new backend on Nano compute (about 0.5 GB RAM,
  `shared_buffers` about 224 MB). The compute size cannot be changed on the Free
  plan (Pro is needed). With the first warm-up (3 parallel pings, every 25 s) image
  RPCs had a median of 485 ms, but the pings starved when they ran alongside the
  2 to 3 prefetched searches, hence the current n=1, 15 s, skip-while-in-flight
  design.
- **Long-term statistics.** Vercel Hobby keeps about 1 h of logs, so
  `/api/match` and `/api/warm` each write one row to `public.api_stats` after the
  response is sent (`after()` in the route; `src/lib/stats.ts`; failures are only
  logged). Match rows hold total ms, the phase timings (count, item, rpc, e2
  download, pixel + select, sign), mode, is_video, candidate counts, region and
  `ok`; warm rows hold ms, `warm_n` and `warm_samples`. Idle gaps are not stored:
  derive them with `lag(ts)` (see `sql/stats/report.sql`).
- **Retention.** `compact_api_stats()` rolls finished days into
  `api_stats_daily` (count, failures, avg, p50/p90/p99, max, rpc and e2 medians;
  kept for good) and deletes raw rows older than 30 days (match) or 7 days (warm).
  `/api/warm` calls it about once per 500 warm-ups; it is idempotent and never
  overwrites an existing day. Expect well under 10 MB in the database at steady
  state; change the defaults in the function if that is too much.
- **Same rule as every other migration:** `20261114120000_api_stats.sql` is applied
  by the Supabase GitHub integration, not through the connector. Reading the stats
  with queries from `sql/stats/report.sql` is fine through the connector.

## Timeouts and function limits

- **Database.** Supabase sets `statement_timeout` per role: `anon` 3 s, `authenticated` and
  `authenticator` 8 s. The API routes run as `authenticated`, so every `match_*` call,
  `export_hash_index` and `warm_match_index` was capped at 8 s. Since 2026-11-21 (migration
  `20261121120000_raise_authenticated_statement_timeout.sql`) `authenticated` has 30 s; `anon` is
  unchanged. It is a role setting on purpose: Postgres arms the statement timer when the outer
  statement starts, so `ALTER FUNCTION ... SET statement_timeout` would not extend the call
  that is already running. It applies to every query run as `authenticated`, which is fine for a
  single-user app. The migration was applied by the Supabase GitHub integration and the role
  showed `statement_timeout=30s` afterwards.
- **Vercel.** The project is on the Hobby plan (the runtime-log API says so). `/api/match` and
  `/api/warm` export `maxDuration = 60` since 2026-11-21; a cap well above the 30 s database timeout. `/api/warm` was 20 s before and hit that limit twice on 2026-11-17 while loading the
  hash index. Fluid Compute is enabled and the project's Default Max Duration is 300 s (read from the
  dashboard, Project Settings → Functions, on 2026-11-21), so routes that set none get 300 s and
  the 60 s on these two is a lower cap. The Hobby plan limits functions to one region (`fra1`,
  set in `vercel.json`).
  `WARM_BUDGET_MS` (4000) in `/api/warm` was chosen to stay under the old 8 s limit and is
  unchanged.
- **What the logs showed (2026-11-14 to 2026-11-20, `get_runtime_errors`).** 12 error groups,
  almost all "canceling statement due to statement timeout": `match_hashes_video` (fast and
  wide), `match_hashes_image` (fast, and exact from the database check of `MATCH_ENGINE=compare`
  on 11-19), `match_partner_video` (wide), and `export_hash_index` for `hashes` and `partner`
  while loading the in-memory index. Also `/api/warm` at its 20 s limit, and one `/auth/callback`
  "PKCE code verifier not found" (a sign-in started in another browser, or cookies cleared;
  harmless). Postgres logs only carry the bare timeout message, not the statement.
- **Measurement caveat.** One `EXPLAIN (ANALYZE, BUFFERS)` of the image branch of
  `match_hashes_video` at `fast` (ef_search 40), run through the Supabase connector on
  2026-11-21, took 1.9 s with all 2,208 buffers already cached. That was a fresh connection, so it
  is consistent with the cold-connection cost under "Warm-up" and is not a warm figure (warm
  `fast` is about 3 ms). Reasoning that `wide` would therefore take about ten times as long is an
  extrapolation, not a measurement. Instance at the time: `shared_buffers` about 224 MB,
  `effective_cache_size` about 384 MB, `work_mem` about 2 MB; `hashes` 104 MB plus a 70 MB
  `hash_bit` HNSW index.
- **If it still times out.** Prefer `MATCH_ENGINE=memory` (candidate search in the function's
  memory, see below) over raising the limits further. A partial HNSW index on
  `video_thumb_hash_bit IS NULL` was considered and dropped: it would discard few candidates (video
  rows are about 7% of `hashes`) and a rebuild at m = 32 is slow and write-blocking.

## In-memory matching (MATCH_ENGINE)

- **Why.** The warm-up experiments (n=1 / n=2, 4 s / 5.5 s budgets) did not change the
  cold-connection problem: about a quarter of fast image searches still took over 1 s and
  wide video searches hit the 8 s statement timeout. The tables are small (about 154,000
  `hashes` rows and 87,000 `partner` rows, a few MB of 64-bit hashes), so the search can run
  in the function's memory instead.
- **What it does.** `src/lib/hashIndex.ts` loads the hashes (and video-thumb hashes) with
  `export_hash_index()` in 40,000-row chunks (about 75 ms to parse, about 5 MB), then answers
  every search with an exact Hamming scan (about 1.5 ms for both tables). Only the display
  columns of the matching rows are read from the database (`get_hashes_rows()` /
  `get_partner_rows()`, primary-key lookups). The scan reproduces the `'exact'` mode of the
  `match_*` functions: every row within the threshold, closest first, at most 50. So `mode` is
  ignored; 'wide' and 'exact' return the same as 'fast'. The `/api/match` response carries
  `engine` (`memory` or `db`) and `engine_reason`, and reports `search_mode: 'exact'` when memory
  answered. The page shows a tag with the engine and the reason (for example "in-memory index:
  153,815 + 86,676 rows, updated 12 s ago", or "fallback: index not loaded yet") and hides the
  "Search wider" button when memory answered; when the database answered (not configured, fresh
  instance, any fallback) the button stays, because fast / wide / exact differ there.
- **Fallback.** A fresh function instance has no index yet: it answers from the database and
  loads the index after the response (`after()`); `/api/warm` loads it too and skips the HNSW
  warm-up once it is ready. Any problem (index not loaded, unparsable hash, `get_*_rows`
  error) falls back to the `match_*` functions for that request.
- **Upkeep.** New rows (id above the highest loaded) are appended every 30 s; the whole index is
  rebuilt every 30 minutes so deleted or changed rows, and ids committed out of order, are
  picked up. A row added in the last 30 s may be missed by the in-memory search.
- **Switching.** `MATCH_ENGINE` environment variable: `db` (default), `memory`, or `compare`
  (answers like `memory` and, after the response, runs the database in `'exact'` mode and logs
  `[match-compare] ok` or `[match-compare] MISMATCH ...`, and stores the verdict in
  `public.api_compare`: `result` match / mismatch / error, row counts, the index size and age,
  and the first differences; kept 30 days, queries in `sql/stats/report.sql`). `?engine=db|memory|compare` on
  `/api/match` overrides it for one request. Recommended rollout: set `compare`, click through
  a few dozen items, check the logs have no MISMATCH, then set `memory`.
- **Statistics.** `/api/match` log lines now carry `engine=db|memory` and `api_stats.engine`
  records it per request, so the two can be compared (`sql/stats/report.sql`; the daily rollup
  does not split by engine, use the raw rows, kept 30 days).
- **Production results so far (checked 2026-12-02, from `api_compare` and `api_stats`).** Since
  `MATCH_ENGINE=compare` went on (2026-11-15 13:10 UTC) there are 897 verdicts: 894 `match`
  (805 image, 89 video), 0 `mismatch` and 3 `error`. The 3 errors are all from 2026-11-19 16:54 UTC
  (wa ids 14280 and 14281): the database side of the check, `match_hashes_image` in `exact` mode,
  hit the statement timeout, so there was nothing to compare; they are not disagreements. No compare
  returned more than 11 `hashes` / 7 `partner` rows, so the 50-row cap, ties and the live delta
  (rows added after the index was loaded) have still not been exercised in production, only in the
  parity test. The latest verdict was 2026-12-01 08:02 UTC, so compare was still on then
  (`MATCH_ENGINE=memory` had not been set yet). `rpc` time over the last 30 days (successful
  requests): in-memory fast image p50 89 ms / p90 190 ms (n=859) and fast video p50 93 ms / p90
  176 ms (n=93); database fast image p50 3.4 s / p90 6.6 s (n=139) and fast video p50 4.7 s /
  p90 8.7 s (n=15), where the database rows include fresh-instance fallbacks and cold
  connections. Total request time: in-memory p50 about 0.33 s (image) / 0.39 s (video), database
  p50 about 4.6 s / 5.3 s. 4 `/api/match` requests failed in total, all in `wide` mode (3 on
  2026-11-14, 1 on 2026-11-20, none since); failed rows do not record the engine.
- **Parity test.** `scripts/hash_index_parity/` runs the engine against the real SQL functions
  on a local Postgres 16 with pgvector 0.8 (synthetic clustered hashes, 4,000 checks over image
  and video searches in both tables, multi-chunk loading and the delta update). Result on
  2026-11-14: 4,007 checks, 0 failures.
- **Not covered.** The `count` and `item` queries on `wa` (50 to 700 ms when cold) and the e2
  downloads are unchanged; only the candidate search (`rpc` in the log line) moves into memory.
