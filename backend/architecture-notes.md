# Architecture Notes — PKG Backend ("max sophisticated/backend")

Scope: `app/`, `chrome_extensions/`, `data/`, `migration/`, `ubuntu/`, `vis_pipeline/`.
All findings are grounded in the source files cited. Date: 2026-12-03.

---

## 1. What the application is

A personal knowledge-graph (KG) pipeline that turns a user's saved web content —
generic articles plus Reddit, LinkedIn, and X/Twitter posts — into a structured,
visualizable "Cognitive Map". The full cycle is:

```
import URLs (txt file / browser extension push / API endpoint)
   → crawl each URL for text (httpx/trafilatura, Playwright for social, archive.org fallback)
   → build Groq LLM batch JSONL (with truncation + $-budget logic)
   → call Groq (gpt-oss-120b) to extract a layered "cognitive map" per URL
   → normalize outputs (stable node IDs)
   → ingest into graph_store (SQLite embeddings + cosine-similarity edges; mirrored to Supabase Postgres)
   → export visual boards (Obsidian Canvas / Obsidian Markdown notes)
```

`app/pkg_journey_notes.md` is a complete build journal and confirms the intent of every stage.

## 2. Repo layout and roles

| Folder | Role |
|---|---|
| `app/` | The 5-stage pipeline modules (crawl → batch → groq → normalize → ingest) plus platform-specific crawlers and ingest helpers |
| `migration/` | Originally the SQLite→Supabase migration kit; now the **shared infrastructure layer**: `config.py` (paths/URLs), `db_factory.py` (engines, sessions, mirror session), `pipeline_state.py` (run/step/artifact bookkeeping), `import_urls_batch.py` + `import_push_api.py` (extension ingest endpoint), `run_pipeline.py` (the one-command runner) |
| `vis_pipeline/` | Graph-store → visual exports: `parse_graph_store_to_visual_graph.py` → `layout_engine.py` → `export_to_canvas.py` / `export_to_obsidian.py`, driven by `generate_visual_boards.py` |
| `chrome_extensions/` | MV3 extensions for Reddit / LinkedIn / X that scrape saved-bookmark pages and POST URLs to the backend endpoint |
| `data/` | Live SQLite DBs (`kg.sqlite`, `graph_store.sqlite`), master URL lists, and all Groq batch input/output/normalized/CSV artifacts |
| `ubuntu/` | Migration-era artifacts: CSV dumps of every graph table, a pgloader `.load` script, and (broken) symlinked copies of kg.sqlite — plus a full `graph_store.sqlite` |

## 3. Configuration and database layer

- `migration/config.py` — the single source of truth for paths and dataset targets.
  Two targets: `PRIMARY` (`data/kg.sqlite`, app tables) and `GRAPH_STORE`
  (`data/graph_store.sqlite`, visual graph). The old `KG_90` dataset is fully
  commented out (the "90-clone" was retired; notes confirm this). Everything is
  overridable via `KG_*` env vars. Batch file naming derives from
  `PRIMARY_BATCH_PREFIX` (`groq_batch_all`); the active Groq run paths point at
  `groq_batch_20r*` by default.
- `migration/db_factory.py` — engine/sessionmaker caches, `session_scope()`,
  SQLite `ATTACH` helper, and the **Supabase mirror plumbing**
  (`get_primary_mirror_engine()`, `primary_mirror_session_scope()`). The mirror
  URL comes from `KG_PRIMARY_MIRROR_DATABASE_URL` / `KG_PRIMARY_DATABASE_URL` /
  `DATABASE_URL` and is normalized to `postgresql+psycopg://`. Postgres engines
  use `NullPool` + statement-level `prepare_threshold: None` (Supabase/pgbouncer
  compatibility).
- `app/db.py` and `app/models.py` — thin re-exports: `SavedItem` (table
  `saved_items`, schema-qualified as `app.saved_items` on Postgres) with
  unique constraint on `(profile_id, canonical_url)`, and `Profile`. Note:
  `models.SavedItem.__table_args__` is assigned twice; the second assignment
  (the constraint + index tuple) wins, and the `schema: "app"` entry from the
  first assignment is lost — so the ORM emits `saved_items` unqualified. All
  raw-SQL code compensates by explicitly writing `"app.saved_items"` on
  Postgres and `saved_items` on SQLite (e.g. `make_batch_all.py:171-196`,
  `run_pipeline.py:114-129`).
- In practice most pipeline modules bypass `app/db.py` and build their own
  SQLite engine via `build_sqlite_url(get_db_path(PRIMARY))`.

### Multi-write pattern ("mirror to Supabase")

Every write path (crawl save, llm_batched insert, llm_outputs/llm_processed,
graph tables) performs: local SQLite write first, then a mirror upsert to
Supabase Postgres inside a try/except. Mirror failures are logged
(`⚠ mirror sync failed; local sqlite write kept`) and never fail the local
write — *except* in `run_groq_all.save_to_db`, where a mirror failure re-raises
(`run_groq_all.py:494-498`), and in `graph_ingest_incremental.mirror_batch_to_postgres`,
which aborts the whole batch on mirror failure. This asymmetry is deliberate
per the notes (the runner verifies Supabase acceptance).

## 4. Stage-by-stage pipeline

### 4.1 URL ingestion (`migration/import_urls_batch.py`, `import_push_api.py`)

- FastAPI app in `import_push_api.py` (port 12108 per extension configs) exposes
  `GET /ping`, `GET /health/db`, `POST /api/imports/push-urls` with CORS open to
  any `chrome-extension://` origin. Auth is a dev placeholder — every push is
  attributed to `local-dev-profile` (`get_current_profile_id()`); the profile
  must exist in `app.profiles`.
- `import_urls_batch.py` accepts a JSON/CSV file or an extension payload,
  extracts URLs from common keys (`url`, `post_url`, `link`, `href`, …),
  canonicalizes them, detects `url_source` (reddit/linkedin/x/generic) from the
  host, dedupes per `(profile_id, canonical_url)`, and writes `saved_items`
  rows with `status='pending_crawl'`. Every batch is recorded in
  `extension_batch_runs` with new/existing/invalid counts.
- Insert shape: `_run_import()` commits per-item — partial imports survive
  failures.

### 4.2 Crawling (`app/crawl_all.py` orchestrator)

`crawl_all.py` is the orchestrator: it counts pending items per source
(`pending_crawl`, `crawl_failed`, `extraction_failed`), plans per-source quotas
(CLI `--limit` shares the budget across sources via `take_quota`; explicit
`--reddit-limit` etc. override), and shells out via
`subprocess.run(python -m app.reddit_crawl …)` for the Playwright-based
crawlers, handling the generic queue itself.

- **Generic queue** (`process_one_generic`, `crawl_all.py:247`): rank pending
  generic/youtube items with `infer_kind_priority`, fetch with httpx
  (Chrome UA), extract body text with trafilatura, and on any failure retry via
  the Wayback Machine (`archive.org/wayback/available` → snapshot). If both
  fail or text < 200 chars, the item becomes `title_only` (URL-slug-derived
  title from `app/ingest/title_from_url.py`). YouTube is always title-only
  (og:title). Results are committed **once per URL** via `commit_and_mirror`.
- **Platform crawlers** (`reddit_crawl.py`, `linkedin_crawl.py`, `x_crawl.py`):
  real-browser crawls using Playwright `launch_persistent_context` on a
  persistent Chrome profile. `app/browser_profile.py` picks the user's real
  Chrome user-data dir (Windows `%LOCALAPPDATA%` paths — this is a Windows-run
  codebase despite WSL listing), or the `.env`-configured profile, falling
  back to `.playwright-social-profile/`. Each crawler handles platform-specific
  UI: NSFW-gate acceptance, cookie walls, comment scrolling, "see more"
  expansion, auth-wall/login detection (`is_logged_out_or_authwall`), and human
  delays. Every crawler falls back to Wayback (`force_wayback`) and finally
  `title_only`. X crawler strips ads/sponsored content (notes: removed).
  All extracted content is saved only at the end of a successful crawl
  (`save_final_result`) with mirror write.
- Priority order used everywhere (`app/ingest/priority.py`): reddit comments >
  reddit posts > x/pocket/generic article > linkedin > landing page / youtube.
- Canonicalization (`app/ingest/canonicalize.py`): lowercases scheme/host,
  drops tracking query params (`utm_*`, `fbclid`, `gclid`, `ref*`, `igshid`),
  unwraps markdown links, drops fragments.

### 4.3 LLM batching (`app/make_batch_all.py`, `app/make_groq_budget_queue.py`)

- Selects items with `status IN (crawled, crawled_wayback, title_only)` that are
  **not** in `llm_processed` (NOT-EXISTS subquery; the table may be absent —
  handled by `sqlite_table_exists`). Writes one JSONL line per URL with the
  full system prompt + user content, `max_completion_tokens`,
  `estimated_cost_usd`, and `content_mode`.
- Text is truncated through `app/ingest/truncate.py::build_prompt_content`:
  text length → ratio p (0.25…0.60) → allowed chars clamped to
  [1200, `MAX_CONTENT_CHARS=18000`], sampled as first 20% + 5 evenly-spaced
  middle windows + last 10%. Title-only items send a fixed placeholder.
  `IGNORE_TRUNCATE_FOR_GROQ=1` is a knob to send full text (paid-plan knob).
- Budget (`make_groq_budget_queue.py`, shared by all make_batch files):
  `BUDGET_USD = 9.00` **per run**, cost estimated from chars/4 input tokens +
  max output tokens, at gpt-oss-120b pricing ($0.15/$0.60 per 1M). Batching
  stops when the running estimate would exceed the cap.
- Every written item is recorded in `llm_batched` (both SQLite and mirror)
  **at selection time**, which is what makes batches exclusive — combined with
  the `llm_processed` exclusion, no URL is ever re-batched. `--ids-file` mode
  (used by the runner) batches exactly the given IDs and disables the budget.

### 4.4 Groq execution (`app/run_groq_all.py`)

- Reads the batch JSONL, re-sorts jobs by source priority then content length,
  and POSTs to `api.groq.com/openai/v1/chat/completions` with
  `response_format: json_schema` (`cognitive_map_rich_v1`, non-strict), a
  temperature of 0, and up to 3 retries (429/5xx/json_validate_failed) with
  backoff.
- On success parses the assistant content, post-fills missing keys
  (`_postfill_defaults`), and writes outputs to:
  `<batch>_outputs.jsonl` (results), `.csv` (same rows), and if interrupted
  via Ctrl-C the partial output is renamed to
  `<batch>_outputs_incomplete.jsonl` (interruption-safety logic).
- Persisted per row in `llm_outputs`; rows with http<400 and parsed JSON also
  go into `llm_processed` (the "done" marker consumed by make_batch).
  Writes go to local SQLite and mirror; a mirror failure here raises.
- `run_groq_x.py` / `run_groq_linkedin.py` are source-scoped variants; the
  retired 90-series is `run_groq_90.py` (imports the now-commented-out
  `KG_90` — **it will fail at import if run**).
- System prompt: extract root node (label + intellectual_need
  [Learn/Solve/Explore/Remember/Create] + why_saved), domains (tier1), themes
  (tier2), concepts (tier3, typed), micro-insights (tier4), connections
  (LLM-suggested URLs — deprecated), quality flags.

### 4.5 Normalize (`app/normalize_groq_output.py`)

Converts each Groq output row into:
`source_node` (id = `source_` + sha1(canonical_url)) and `concept_nodes`
(ids = `concept_<type>_<sha1(type||name)[:12]>`, so the same concept gets one
global node across all sources). Flattens domains/themes/concepts/micros into
tiered concept nodes (tiers 1–4). Skips failed HTTP rows. Output:
`<batch>_outputs.normalized.jsonl`.

### 4.6 Graph ingest (`app/graph_ingest_incremental.py`)

Runs per normalized batch (`batch_id` = filename stem). Maintains
`graph_store.sqlite` with 9 tables: `source_nodes`, `concept_nodes`,
`source_payloads` (full groq_output + cognitive_map JSON per batch),
`source_embeddings`/`concept_embeddings` (sentence-transformers
**all-MiniLM-L6-v2** vectors stored as JSON, L2-normalized),
`source_concept_edges` (which source mentioned which concept, with confidence),
`concept_edges` / `source_edges` (embedding similarity), `concept_stats`
(document frequency).

Edge building: for each new batch node, compute cosine similarity against
**all** existing embeddings of the same kind, keep top-K (`top_k=8`) above
`min_sim=0.55`. Later batches therefore progressively link new URLs to the full
history — the core "connections" mechanism (LLM URL-suggestion was replaced by
embedding similarity). Sanity checks raise if a batch produced 0 source edges
or missing nodes/embeddings.

Then `mirror_batch_to_postgres` re-reads the rows touched by this batch from
SQLite and upserts them into the Supabase `graph` schema — Postgres is a pure
mirror of the SQLite graph store. Acceptance checks in the runner compare
counts/presence across both.

### 4.7 Visualization (`vis_pipeline/`)

- `parse_graph_store_to_visual_graph.py` — reads graph_store, reassembles a
  graph dict: sources with their domains/themes/concepts/micros, tier map,
  doc-freq, and cross-source `relates_to` edges (embedding edges above
  `min_related_strength`, tier-matched only).
- `layout_engine.py` — deterministic pixel layouts. Three modes:
  `layout_source_board` (strict non-overlap hierarchy: root → domains → themes
  → concepts → micros on a 11000×5200 canvas, sibling subtrees get dedicated
  horizontal space), `layout_overview_radial_sources` (source "islands"
  clustered by similarity, cross-source edges routed through synthetic port/router
  nodes — tier 1–4 only, never root-to-root), and `layout_concept_deep_dive`
  (radial two-ring layout of a concept plus its related concepts). Layout
  constants are the documented "knobs" in the `LAYOUT` dict.
- `export_to_canvas.py` — writes Obsidian `.canvas` JSON files (node/edge
  records with colors per tier) plus Markdown side-notes, into
  `<vault>/<root>/Boards/{,Sources/,Concepts/}`; filenames come from a
  persistent `id_to_filename.json` map so re-runs are stable.
- `export_to_obsidian.py` — Markdown-only export of the same graph into
  Obsidian notes, preserving user content above an `AUTO-GENERATED` marker,
  with YAML frontmatter and wikilinks.
- `generate_visual_boards.py` — CLI driver: `--db`, `--vault`, `--root`, and
  limits (all effectively unlimited by default).

## 5. One-command runner (`migration/run_pipeline.py`)

The SaaS-oriented single entry point. Flow (all verified in `main()`):

1. Resolves `profile_id` (defaults to the single profile in SQLite),
   timestamped batch paths, and a **Supabase pipeline DB** (from
   `--pipeline-db-url` / `PIPELINE_DB_URL`; SQLite fallback) and requires the
   Supabase mirror engine to be present — it refuses to run without it.
2. Creates a run row in `pipeline.runs` (via `pipeline_state.py`) and tracks
   steps in `pipeline.steps` + intermediate artifacts uploaded to Supabase
   Storage bucket `pipeline-intermediate` (with sha256 + content-type) in
   `pipeline.artifacts`.
3. Executes the 5 steps via subprocess (`crawl_all → make_batch_all →
   run_groq_all → normalize_groq_output → graph_ingest_incremental`), with a
   `--limit` knob that overrides per-file caps (`pipeline_batch_limit`),
   defaulting `RUN_LIMIT=2` runs of the batch loop.
4. After **every** step it verifies the results in *both* local SQLite and the
   Supabase mirror (saved-item statuses, llm_batched/outputs/processed sets,
   graph table counts and presence), asserting exact ID-set equality — any
   mismatch aborts the run. Files crawled-but-not-selected are snapshotted
   before/after and restored on failure (`restore_saved_items`).
5. The selected IDs come from rows actually touched by the crawl (falling back
   to selecting eligible rows if the crawl found nothing).

Intermediate artifacts are uploaded to Supabase Storage and referenced in the
pipeline DB, so a cloud/GitHub-Actions worker can run the compute-heavy stages
away from the local machine (notes confirm this intent).

## 6. Browser extensions (`chrome_extensions/`)

All three follow the same MV3 pattern: content script scrapes the user's
saved/bookmarks page → service worker POSTs the URL list to the backend
endpoint → page-bridge content script lets a local test/dashboard page
(`localhost:3000`, served by `chrome_extensions/reddit ext/ext_test/test.html`)
trigger and monitor the flow through `window.postMessage` → `chrome.runtime`
messages (`externally_connectable` only allows the page → extension → service
worker path; the extension itself calls `http://127.0.0.1:12108`).

- **Reddit** (`1.0.1_0`, "Reddit Saved Downloader"): scrapes
  `reddit.com/user/me/saved`, paginates, posts `urls` to
  `http://127.0.0.1:8000` (⚠ inconsistent with the X/LinkedIn port 12108 — see
  §8). `test.html` is the universal trigger page (reddit/linkedin/x buttons).
- **LinkedIn** (`2.0.0_0`, "LinkedIn Saved Post Hero"): scrapes
  `linkedin.com/my-items/saved-posts`, checkpoints URLs to `chrome.storage`
  mid-scrape and finalizes on tab close (`chrome.tabs.onRemoved` →
  `finalizePendingImport`) so a partially scraped session is not lost.
- **X** (`x ext/`, "X Bookmarks Importer"): scrapes `x.com/i/bookmarks`,
  same checkpointing model, scrolls with human-like delays, and posts to
  `http://127.0.0.1:12108/api/imports/push-urls`.

## 7. Data stores (actual contents)

- `data/kg.sqlite` — 2,775 `saved_items` (1,366 generic + 1,369 reddit
  pending_crawl; 33 crawled), 1 profile (`local-dev-profile`), 7
  `extension_batch_runs`, and empty `llm_batched`/`llm_outputs`/
  `llm_processed`. This is the dev DB that survived the documented "catastrophic
  deletion".
- `data/graph_store.sqlite` — schema present, **0 rows** (the populated graph
  lives in `data/graph_store.sqlite.bak` / `.old` and in Supabase).
- `data/MASTER_URL_LIST.txt` — 3,088 URLs (the import seed list).
- `data/groq_batch_*` — historical batch inputs/outputs/normalized/CSV files
  (r, 2r, 2r1-2r3, 3r, 13r series).
- `ubuntu/graph_store.sqlite` — the pre-migration graph (the one pgloader
  consumed); `ubuntu/kg.sqlite` is a broken symlink into an older path.

## 8. Uncertainties and known inconsistencies

1. **Port mismatch in extensions**: Reddit's `background.js` posts to
   `http://127.0.0.1:8000`, X/LinkedIn to `:12108`. `import_push_api.py` has no
   explicit port, so whichever port uvicorn is launched with must match each
   extension — likely one is stale. Unverified which is currently correct.
2. **`app/models.py` `__table_args__` double-assignment**: the unique
   constraint/index definition silently replaces the `schema="app"` entry
   (noted in §3). ORM inserts against Postgres would emit `saved_items`
   without the `app.` prefix — all production write paths use raw SQL instead,
   so this may be latent only.
3. **Retired 90-series files still import `KG_90`** (`crawl_90.py`,
   `run_groq_90.py`, `make_batch_90.py`, `seed_llm_processed_from_outputs90.py`)
   while `config.KG_90` is commented out — running them directly raises
   `ImportError`. `make_batch_x.py:166` and `make_batch_linkedin.py:134` still
   call `attach_database(session, KG_90, "kg90")` and would also fail.
4. **`test.html` bridging**: `page-bridge.js` content scripts only run on
   `localhost:3000` / `app.localhost` — the trigger page must be served from
   one of those origins (running the file directly will not work).
5. **Auth**: `import_push_api.py` is unauthenticated beyond CORS
   (chrome-extension origins) and hardcodes `local-dev-profile`. Supabase
   auth/RLS was set up in the Supabase project (per notes) but is not wired
   into the FastAPI app.
6. **`.env`** is present and contains the mirror/Groq credentials (not
   inspected in detail); `KGPRIMARYMIRROR_DATABASE_URL` legacy spelling is
   referenced in the crawl files (`x_crawl.py:51`) while `db_factory.py` reads
   `KG_PRIMARY_MIRROR_DATABASE_URL` — crawlers may fall back to `DATABASE_URL`.
7. **Duplicate logic**: `mirror_saved_item_by_id`, `commit_and_mirror`,
   `load_local_env`, and the mirror-engine bootstrap are copy-pasted into each
   crawler rather than shared; they are nominally identical but can drift.
8. **`ubuntu/graph_store.sqlite`** could not be opened from this session
   (WSL permission issue on `/mnt/d`); its role is inferred from the pgloader
   script and notes, not directly verified.
9. `crawl_all.py` top-level caps (`REDDIT_CRAWL_LIMIT=1` etc.) are tiny dev
   values; the runner passes explicit limits instead.
10. `llm_batched` exclusion in `make_batch_all`: items are excluded via
    `llm_processed` only; re-running the same batch file path or re-selecting
    via `--ids-file` bypasses exclusivity — the runner is what maintains
    exclusivity in practice.
