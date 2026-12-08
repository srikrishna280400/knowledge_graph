# Knowledge Graph — Cognitive Map Pipeline

> A multi-user SaaS backend that turns ~5,000 saved links across six apps into a living knowledge graph.
> Capture → crawl → LLM extraction → graph compilation → Obsidian Canvas boards. Built against a 12-phase blueprint, verified with pinned-commit architecture diagrams, and architected for SQLite authority with a Supabase mirror — designed to run under a $9.00 per-run budget ceiling.

[![View the interactive architecture diagram](https://img.shields.io/badge/Architecture%20Diagram-Open%20Interactive-blue?style=for-the-badge)](https://drive.google.com/file/d/1wtGvxLLOnfQUOK4zvzUsPGsZeGrKlm3y/view?usp=drive_link)
[![Portfolio project card](https://img.shields.io/badge/Portfolio%20Site-Cognitive%20Map%20Pipeline-blueviolet?style=for-the-badge)](https://github.com/srikrishna280400/knowledge_graph/tree/multi_user_pre_final/backend/architecture-docs)
[![Backend: pkg architecture](https://img.shields.io/badge/Diagram%201-PKG%20Architecture-lightgrey?style=flat-square)](backend/architecture-docs/pkg-architecture.html)
[![Backend: pipeline run](https://img.shields.io/badge/Diagram%202-Pipeline%20Run-lightgrey?style=flat-square)](backend/architecture-docs/pkg-pipeline-run.html)
[![Backend: crawl ladder](https://img.shields.io/badge/Diagram%203-Crawl%20Ladder-lightgrey?style=flat-square)](backend/architecture-docs/pkg-crawl-strategy.html)
[![Backend: graph dataflow](https://img.shields.io/badge/Diagram%204-Graph%20Dataflow-lightgrey?style=flat-square)](backend/architecture-docs/pkg-graph-dataflow.html)

---

## 1 · The problem

I save things across six apps — Reddit saves, LinkedIn articles, X bookmarks, Chrome bookmarks, WhatsApp links, and Pocket — and then they vanish. Around 5,000 links, all exportable, all sitting in separate folders: invisible, unsearchable by meaning, unconnected. I couldn't answer "what did I save about X?" without remembering which app I used, which folder, and the exact words in a title.

That's the project: turn a folder of dead links into a living knowledge graph where links coalesce by meaning, every card knows where it came from, and every claim in the map traces back to the real page content behind the link.

The origin document is the project's own blueprint — a 12-phase technical plan written before a line of code:

> "I have ~4,940 web links combined across 6 apps' saved items, export ready, and this is what I want to do"

That blueprint is the de facto PRD: ingestion → content enrichment → theme extraction → connection discovery → graph storage → visualization → search → insights → performance → privacy, with explicit scope cuts (manual submission replaces scheduled crawlers; no authors/media/vision AI; YouTube = title only; no reminders, weekly digests, or Phase 12).

## 2 · Scope: what the blueprint kept and cut

A self-imposed discipline that shaped every decision that follows:

- **Manual submission replaces scheduled crawlers.** Links enter through one import path as they're saved — one import API for everything, no background scrapers to maintain.
- **No authors, media, documents, or files.** They widen the scraping surface and add little to the map.
- **YouTube links: title only.** Title plus derived meaning — no transcript scraping.
- **Vision AI: none, anywhere.**
- **No smart reminders, no weekly digests.** Only what the user pulls.
- **Phase 12 eliminated.** Collaboration, AI chat-with-graph, tasks, spaced repetition — out. The core map ships first.
- **Storage backend deliberately undecided at blueprint time.** Settled during the build: SQLite as source of truth, Supabase Postgres as the mirror — driven by scaling requirements, not by assumption.

## 3 · The product outcome

Turn any user's pile of saved links into a living knowledge map:

- Links grouped by what they mean — two articles on the same idea belong together whatever app they came from.
- Every card knows where it came from: source and provenance stay a clickable property, never the organizing principle.
- Every claim the map makes traces back to the real page content behind the link — because a map built from headlines alone is built on hallucination.

This single quality bar — the LLM reads what the page actually says — is why the crawlers exist.

## 4 · The architecture — every feature, its code, and the story it serves

The system fits on one page. The interactive architecture diagram (verified against pinned commit `442ecd5`, every component carrying real source citations) is embedded above. Below is the full feature → code → design → story map:

| Feature | Code in the repo | How it's designed & why | Story |
|---|---|---|---|
| Link capture | `chrome_extensions/` (Reddit/LinkedIn/X ext), `migration/import_push_api.py`, `migration/import_urls_batch.py`, `app/ingest/canonicalize.py` | Each extension scrapes only its own saved-items page with human-like delays and mid-scrape checkpointing. One FastAPI import endpoint accepts all three, cleans URLs (tracking params, fragments, encodings stripped), dedups per profile, logs new/existing/invalid counts per batch. CORS locked to `chrome-extension://` origins. | S1 · S8 |
| The data model | `app/models.py`, `migration/config.py`, `migration/db_factory.py` | One `SavedItem` row per `(profile_id, canonical_url)` — the uniqueness constraint is the dedup contract every later stage reads. Profiles are a first-class table from day one; all DB paths resolve through one config module, never hardcoded. | S1 · S5 |
| Seed import | `app/ingest/import_txt_all.py` | Bulk path for the master URL list: knobs control how many fresh URLs each run takes; a link imports only if unseen in either store — repeated runs always move the corpus forward. | S1 at scale |
| Crawl ladder | `app/crawl_all.py`, `app/reddit_crawl.py`, `app/x_crawl.py`, `app/linkedin_crawl.py`, `app/browser_profile.py`, `app/ingest/priority.py`, `app/ingest/title_from_url.py` | Priority classification sends scarce crawl time to the richest content first (comments → posts → tweets/articles → landing pages). Live fetch → archive.org snapshot → title-derived fallback; every outcome recorded. Real logged-in Chrome profiles via `launch_social_context` (persistent context, anti-automation flags, newest profile first); content written only after success; commits locally before mirroring so a mirror failure can never fake a crawl failure; interrupted crawls keep everything completed. | S2 · S10 |
| Full-text reading | `app/ingest/truncate.py` | Length-based sampling: longer articles keep a larger share (25% → 60%), clamped to 1,200–18,000 chars — beginning, five evenly spaced windows, end. The LLM sees the shape of the whole piece inside the budget. | S3 |
| Batch builder + cost gate | `app/make_batch_all.py`, `app/make_groq_budget_queue.py` | Batches are exclusive (excludes already-batched/processed links) and every selected link is marked immediately — re-runs never double-charge. Cost estimated per batch from token counts; stops before crossing the $9.00 ceiling. One number the user sets passes exactly that many URLs through every step, regardless of import count. Paid tier flips the knobs: full content, no truncation, no budget gate. | S7 · S9 · S12 |
| LLM extraction | `app/run_groq_all.py`, `app/run_groq_x.py`, `app/run_groq_linkedin.py` | One Groq call per link, JSON-schema validated output (root → domains → themes → concepts → micro-insights). Success requires HTTP pass AND parsed map; transient errors retry with backoff; partial runs write `_incomplete.jsonl` — never silently complete. | S3 |
| Normalize + identity | `app/normalize_groq_output.py` | Node IDs are content hashes: sources hash the canonical URL, concepts hash type + normalized name — so "React.js" from two apps collapses to one concept node, every link keeps its own source node. Missing confidence stored as NULL, not a fake number. | S5 |
| Graph ingest + connections | `app/graph_ingest_incremental.py` | Local MiniLM embeddings keyed per `(node_id, model)`; new nodes vectorized only; each new batch links against everything already in the graph — strongest eight matches above 0.55 cosine similarity. Payloads carry batch ID for lineage; writes mirror row-by-row to Supabase. Every new batch attaches to the whole history instead of floating. | S4 |
| Runner + verification | `migration/run_pipeline.py`, `migration/pipeline_state.py` | One command drives all five stages (crawl → batch → extract → normalize → ingest). After each stage, verified touched-record IDs must match across SQLite and Supabase — any mismatch aborts the run before the next stage builds on bad data. Runs, steps, artifacts (sha256'd to Supabase Storage) form the audit trail; crawl results re-checked before Groq is called so empty content never reaches the LLM. | S6 · S11 |
| Visual boards | `vis_pipeline/parse_graph_store_to_visual_graph.py`, `layout_engine.py`, `export_to_canvas.py`, `generate_visual_boards.py` | Parser pulls edges at strength ≥ 0.78; layout engine packs each hierarchy so nothing overlaps and clusters similar sources; exporter writes Obsidian Canvas + Markdown with a persisted ID map so re-runs don't fragment notes. Pull (0.78) vs draw (0.80) thresholds tune independently; layout/spacing/sizing/consistency are explicit knobs tuned to user preference without touching pipeline logic. | S4 · S13 |
| Ops & scale | `ubuntu/` migration scripts, GitHub Actions | `ubuntu/` holds the 1:1 SQLite → Supabase migration runbook; GitHub Actions moves compute-heavy ingest stages to the cloud — local-first design ready for multi-user without a rewrite. | Scale path |

### The four diagrams (all finalize gates passing, pinned revision `442ecd5`)

- **pkg-architecture** — 17 components, two boundaries (user's Chrome / local Python backend), all pinned positions, verified citations — the overview.
- **pkg-pipeline-run** — 5-stage runner workflow where every step is verified in both stores before acceptance.
- **pkg-crawl-strategy** — the live → Wayback → title-only degradation ladder with priority selection.
- **pkg-graph-dataflow** — crawled text → sampled prompt → Groq cognitive map → stable IDs → MiniLM embeddings → cosine links → graph store → Supabase mirror → Obsidian boards.

## 5 · The product layer — built multi-user from day one

This was architected as a multi-user SaaS product from the start, not a one-off script:

- **Multi-tenancy runs through the schema, not a feature flag.** Every saved link carries `profile_id`; dedup keyed on `(profile_id, canonical_url)` so two users never collide; a `profiles` table exists from day one. Authentication ships as a labeled dev fallback (`local-dev-profile`) — the seam is deliberate and documented, ready for real auth to land.
- **Freemium economics as a designed constraint.** The $9.00/run ceiling *is* the free tier's unit economics — the blueprint priced $10 of Groq budget at roughly 45,000 links (~$0.26 per full run). Paid tiers remove the ceilings: full content, no truncation, no budget gate.
- **A scale path that needs no rewrite.** SQLite stays the source of truth per user; Supabase Postgres carries the shared layer; GitHub Actions moves the compute-heavy ingest stages to the cloud; the one-command runner makes that handoff clean instead of manual.
- **Trust as the differentiator.** Crawlers fetch real page content; every pipeline stage is verified in both stores; node identity is content-hashed — the map stays honest at 5,000+ links and stays honest at 50,000.
- **The roadmap the work implies.** Running today: capture → crawl → extract → graph → boards across a 5,000+ link corpus. Next: real authentication, cloud scheduling of runs, and the designed second pass that labels connection types.

## 6 · The hard problems — diagnosed, fixed, documented

| Problem | What went wrong | The fix |
|---|---|---|
| Six-root-cause mirror saga (1375 vs 1374 rows) | SQLite/Supabase counts disagreed by exactly one row; mirror failures were misclassified as crawl failures. Six sequential root causes, each evidence-confirmed: DNS/IPv6, pooler prepared statements, shell-vs-.env precedence, dead-code bug, dunder typo, structural: one shared ORM model serving two schema contexts. | Raw-SQL schema-qualified `INSERT ... ON CONFLICT (id) DO UPDATE` mirror path; mirror demoted to best-effort — local SQLite commit first, mirror in try/except with rollback, so mirror failure can never fake crawl failure. |
| "Limit 2 → 1 crawl" | `GENERIC_CRAWL_LIMIT = 2` produced exactly 1 crawl and 1,374 pending. Own SQL falsification ruled out fallback statuses before any fix. | Limit counts handled items (any terminal status), not successful crawls; terminal states removed from the retryable list. |
| 257 → 20 concept collapse | Graph held 257 concepts; visualization rendered ~20. An AI diagnosis blamed ingest — refuted empirically via A/B file restoration. | Display caps (`--max-concept-boards 25`), not data loss — DB retained all 641 nodes; caps raised to ~10¹⁶ as a closed failure→design loop. |
| Identity redesign | `sha1(url)` IDs make cross-URL concept merging impossible by design — challenged against stated intent. | Hybrid two-layer model: source nodes (per canonical URL, provenance) + concept nodes keyed on `type + normalized_name` — the product thesis (semantic coalescence) turned into schema. |
| The confidence default that lied | `dict.get(k, 1.0)` converted missing LLM confidence into maximum certainty, inverting ranking. | NULL over numeric default (knowingly accepting a schema rebuild); three-signal encoding — tier → edge style, confidence → opacity, doc_freq → node size — instead of score-blending. |
| Five routing models, one function | Cross-source edge routing iterated through five architectures for one layout function; corridor/sector/pseudo-spline models failed. | Correct routing unit is `(source pair, tier)`, not per-relation — v2 confirmed; v4 taught "compression beats added geometry." |

## 7 · User stories — and how each is answered

Each story below carries its acceptance check, enforced by code or verified in both stores:

1. **"When I save something new, I want to add it with one action."** → accepted when an extension-captured link lands deduped and clean within one import call (`import_push_api.py`, `import_urls_batch.py`).
2. **"When a link is dead, I want it in the map anyway."** → accepted when a broken link produces a titled, sourced node via the 3-state fallback ladder (`crawl_all.py`, `title_from_url.py`).
3. **"When I open a card, I want to know what it's about at a glance."** → accepted when each link carries a four-tier map: domain, theme, concept, micro-insight (`run_groq_all.py`, `normalize_groq_output.py`).
4. **"When I explore a topic, I want similar things saved next to it."** → accepted when similar items connect automatically with visible connection strength (`graph_ingest_incremental.py`, cosine ≥ 0.55).
5. **"When two articles describe the same concept, I want one node."** → accepted when "React.js" from two apps resolves to one global concept node (`normalize_groq_output.py`).
6. **"When I run a batch, I want every stage checked before the next starts."** → accepted when each stage's verified ID set matches across both stores (`run_pipeline.py`).
7. **"When I process a large batch, I want the cost known before it's spent."** → accepted when the pipeline estimates cost per batch and stops before the ceiling (`make_groq_budget_queue.py`).
8. **"When a platform blocks automation, I want capture to behave human."** → accepted when scraped pages run on randomized human-like delays with mid-scrape checkpointing (`browser_profile.py`, platform crawlers).
9. **"When I imported hundreds but want to process a few, I set the number myself."** → accepted when one value passes exactly that many URLs through every step (`make_batch_all.py`).
10. **"When a crawl stops midway, I want everything completed saved."** → accepted when successful crawls persist the moment they finish with real-time status (`crawl_all.py`, `commit_and_mirror()`).
11. **"When a batch hits the LLM, I want crawl data re-checked first."** → accepted when crawl results are verified in both stores before Groq is called (`run_pipeline.py`).
12. **"When I upgrade to paid, I want ceilings gone."** → accepted when knobs ignore truncate/budget logic entirely for paid users (`make_batch_all.py`).
13. **"When boards don't look right, I want layout knobs, not code changes."** → accepted when spacing/sizing/consistency are explicit, documented knobs (`layout_engine.py`, `generate_visual_boards.py`).

## 8 · Judgment calls along the way

- **Batch API over per-link calls.** Priced three scenarios before committing: free tier would take ~5 days for 5,000 links; batch processing cost $0.26. Formalized as a hard $9.00 per-run ceiling.
- **Sampled text instead of full text.** Share kept scales with length (25% → 60%), clamped to 1,200–18,000 chars — beginning, five windows, end — cost bounded, LLM still sees beginning/middle/end.
- **Dropped LLM-suggested connections.** The model sees one link at a time; it can't know the graph. Embeddings on real vectors do that job instead.
- **Content-hash identity.** Re-runs produce identical IDs — idempotent by construction; over-merge treated as symmetric failure to under-merge.
- **SQLite authoritative, Supabase best-effort mirror.** Correctness over unblocking speed — mirror failure never masquerades as crawl failure.
- **Crawl priority order.** Comments → posts → tweets/articles → landing pages — scarce crawl time on richest content.
- **Exclusive batches.** Skip already-processed links, mark at selection time — re-runs never double-charge.

## 9 · Constraints, scale & failure handling

- **Cost ceiling:** $9.00 per run — freemium unit economics. `--limit` caps URLs per run; paid tier removes truncation/budget gate.
- **Scale math:** blueprint priced $10 Groq budget at ~45,000 links (~$0.26 per run). Pipeline designed against that envelope, not demo-size corpus.
- **Interruption:** killed crawl keeps everything completed; killed batch writes `_incomplete.jsonl` — partial runs never report as done.
- **Verification:** after every stage, runner compares touched records in SQLite and Supabase; mismatch aborts before the next stage.
- **Edge cases:** deleted Reddit posts (comment fallback), X ad/promoted content filtered (`is_x_ad_or_noise`), percent-encoded URLs decoded before dedup, YouTube reduced to title-derived meaning, cross-app duplicate URLs collapsed by canonicalization.

## 10 · Concepts learned building it

- **Content-addressed identity** — hash the content, same idea lands on the same node everywhere.
- **Upsert semantics** — a conflict target only matches the uniqueness constraint actually colliding; composites need composite targets.
- **Vector search** — cosine on normalized embeddings as a precision/recall knob (top-8, threshold 0.55).
- **State machines in queues** — terminal and retryable statuses are different categories; mixing them re-processes finished work.
- **Dual-write drift** — two databases written non-atomically diverge by exactly the failed writes; the audit is a diff, the fix is write-then-verify.
- **Failure classification** — which try-block an error lands in decides what it means; a sync failure inside a crawl try-block reads as a crawl failure.
- **Token economics** — batch pricing, cost curves at three scales, sampling as the cost lever.
- **URL canonicalization** — tracking params, fragments, encodings all hide duplicate links.
- **Browser automation realities** — persistent profiles, anti-bot flags, human-like delays, single-instance profile locks.

## 11 · Stack

Verified against the codebase's own import statements at pinned revision `442ecd5`:

**Python layer:** `FastAPI`, `SQLAlchemy` (engines, sessions, raw `text()` mirror path), `pydantic` (import validation), `httpx` (live fetches + direct Groq API client), `trafilatura` + `BeautifulSoup` (article extraction), `playwright` (real Chrome profiles for Reddit/LinkedIn/X).

**LLM & embeddings:** `Groq Batch API` via `gpt-oss-120b` (JSON-schema cognitive maps), `sentence-transformers` `MiniLM-L6-v2` (local, free embeddings), `NumPy` (vector math).

**Data:** `SQLite` (source of truth — two files: app data + graph), `Supabase Postgres` (mirror, `pool_pre_ping`, schema-qualified `app.*`).

**Output:** `Obsidian Canvas` (`.canvas` JSON boards + Markdown with YAML frontmatter).

**Delivery:** Chrome Extensions MV3 (Reddit/LinkedIn/X capture), `GitHub Actions` (compute-heavy ingest stages to cloud), WSL (development environment).

## 12 · Repository layout

```
backend/
├── app/                         # the Python pipeline
│   ├── crawl_all.py             # crawl orchestrator + generic queue
│   ├── make_batch_all.py        # batch builder + cost gate
│   ├── run_groq_all.py          # Groq batch extraction
│   ├── normalize_groq_output.py # cognitive-map normalization + identity
│   ├── graph_ingest_incremental.py # graph ingest + cosine edges
│   ├── reddit_crawl.py / x_crawl.py / linkedin_crawl.py
│   ├── browser_profile.py       # launch_social_context discovery
│   ├── models.py                # SavedItem + Profile ORM
│   └── ingest/                  # canonicalize, priority, truncate, title_from_url, import_txt_all
├── migration/                   # SQL layer
│   ├── import_push_api.py       # FastAPI import endpoint (CORS-locked to extensions)
│   ├── import_urls_batch.py     # batch accounting + upsert contract
│   ├── run_pipeline.py          # one-command 5-stage runner + verification
│   ├── pipeline_state.py        # pipeline.runs / pipeline.steps
│   ├── config.py / db_factory.py # dataset targets + engines
│   └── frontend_trigger.js
├── vis_pipeline/                # visualization
│   ├── parse_graph_store_to_visual_graph.py
│   ├── layout_engine.py         # subtree-width packing + sector routing
│   ├── export_to_canvas.py      # Obsidian .canvas + Markdown
│   └── generate_visual_boards.py
├── chrome_extensions/           # Reddit · LinkedIn · X scrapers (MV3)
├── data/                        # kg.sqlite + corpus files
├── ubuntu/                      # SQLite→Supabase migration runbook
├── architecture-docs/           # 4 Archify diagrams (HTML + editable JSON) + code-analysis/
├── architecture-notes.md        # full architecture analysis
└── pkg_journey_notes.md
```

## 13 · Honest labels

- **run_pipeline end-to-end execution is unconfirmed** — each stage validated; full-chain acceptance is on the list.
- **Auth is a labeled dev fallback** (`local-dev-profile`) until real authentication lands — profile awareness is threaded everywhere; identity is not yet.
- **Mirror-sync confirmation remains open** after the raw-SQL rewrite — one-row Supabase surplus root cause documented, not closed.
- **No user metrics yet** — no deployment, no adoption numbers; I am user number one.
- **AI-authored code, human-directed** — every claim here traces to executed runs, pasted tracebacks, and validated outcomes, not to code generation alone.

---

Built as a solo product-builder journey from zero technical literacy to directing a whole-codebase architecture audit of ~40 files. The architecture diagrams carry 89+ source citations verified against pinned commit `442ecd5`; an automated Architecture Diagnosis over 37 Python files returned zero defect-level findings.
