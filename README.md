# CMF Final Pack — Complete README

Self-contained package for **CMF Intelligence (RAG v2)**:

**Scrape → Archive DB → Load SQL → GPT labels → Embed (Chroma HNSW) → Query → Qwen analysis → UI**

This folder was **copied** from the main repo. Nothing in the original project was deleted.

Related separate pack (not included here): `cmf_research_pipeline_pack` — LRSA / ECTMS research labeling.

---

## 1. Quick start (how to run)

1. Unzip / open this folder (`cmf_final_pack`).
2. Copy `.env.example` → `.env` and set keys (see **Environment**).
3. Create venv and install:

```powershell
cd cmf_final_pack
python -m venv venv
.\venv\Scripts\pip install -r requirements.txt
.\START_APP.bat
```

Alternative launchers: `scripts\start_share_app.bat` or `.\scripts\start_share_app.ps1`

4. Open **http://127.0.0.1:5000** (share mode: CMF + Spec Compare).

Share launchers set:

- `APP_SHARE_MODE=cmf_spec`
- `YTI_ARCHIVE_SCHEDULER=false`
- `REDDIT_ARCHIVE_SCHEDULER=false`
- `OPENAI_SSL_VERIFY=0`
- `CMF_DEFAULT_VOICE_FILTER=user`

`venv` is **not** inside the zip — create it on the machine that runs the app.

---

## 2. Pipeline (end to end)

```
YouTube API / Reddit browser
        |
        v
youtube_archive.db / reddit_archive.db
        |  source_loader + expert_loader
        v
rag_store.db  (rag_sources, rag_comment_chunks, rag_source_labels)
        |  source_labeler (GPT) + chroma_index (MiniLM + HNSW)
        v
chroma_comments/
        |  retriever (semantic + BM25) -> extractor -> synthesis
        v
CMF report (UI / JSON) via Qwen or GPT
```

| Step | What | Models / tools | Key code |
|------|------|----------------|----------|
| 1 | Scrape YouTube (videos, transcripts, comments) | YouTube Data API | `youtube_archive/jobs/sync_channel.py` |
| 2 | Scrape Reddit (posts + comments) | Selenium browser (default) or PRAW | `reddit_subreddit_archive/jobs/sync_subreddit_browser.py` |
| 3 | Load archives into RAG SQL | SQLAlchemy | `rag_v2/source_loader.py`, `expert_loader.py` |
| 4 | Label phone models on sources | GPT `gpt-4o-mini` | `rag_v2/source_labeler.py` |
| 5 | Embed comment/expert chunks | `all-MiniLM-L6-v2` -> Chroma HNSW | `rag_v2/chroma_index.py` |
| 6 | Retrieve with `voice_filter` | Chroma + BM25 | `rag_v2/retriever.py` |
| 7 | Extract + synthesize CMF | Qwen (`QWEN_API_BASE`) or GPT | `rag_v2/runner.py`, `extractor.py`, `synthesis.py` |

### Stage details

**YouTube scrape**

- Entry: `python -m youtube_archive sync-batch` or `sync-all`
- Flow: `sync_channel` -> `ingest_videos` / `ingest_transcripts` / `ingest_comments`
- Output: `youtube_archive/data/youtube_archive.db`

**Reddit scrape**

- Entry: `python -m reddit_subreddit_archive sync-all`
- Backend: `REDDIT_SYNC_BACKEND=browser` (default)
- Output: `reddit_subreddit_archive/data/reddit_archive.db`

**Load**

- Reads archive DBs into `rag_sources` + `rag_comment_chunks`
- Experts: transcripts / expert posts stored as `voice=expert`

**Label**

- GPT writes `rag_source_labels` and sets `labels_labeled_at`
- Model: `HIGHLIGHTS_RAG_V2_LABEL_MODEL` (default `gpt-4o-mini`)

**Embed**

- Collection under `product_highlights/data/rag_v2/chroma_comments/`
- Orchestrator: `build_index_v2()` in `index_builder.py`

**Retrieve + analyze**

- Dual path: semantic + BM25
- `voice_filter`: `user` | `expert` | `both`
- UI: `templates/index.html` -> `/api/cmf-rag-v2/*`

---

## 3. Environment

Copy `.env.example` to `.env`. Important variables:

| Variable | Purpose |
|----------|---------|
| `OPENAI_API_KEY` | GPT labeling / fallback |
| `OPENAI_LABEL_API_KEY` | Optional dedicated labeling key |
| `HIGHLIGHTS_RAG_V2_LABEL_MODEL` | Label model (default `gpt-4o-mini`) |
| `QWEN_API_BASE` | Qwen / vLLM OpenAI-compatible base URL |
| `QWEN_API_KEY` | Qwen auth (or placeholder) |
| `HIGHLIGHTS_RAG_MODEL` | Analyze model id |
| `HIGHLIGHTS_RAG_DEEP_MODEL` | Deep / synthesis model |
| `YOUTUBE_API_KEY` | YouTube scrape |
| `APP_SHARE_MODE=cmf_spec` | Share UI (set by launcher) |
| `OPENAI_SSL_VERIFY=0` | Corporate SSL inspection |
| `HIGHLIGHTS_RAG_V2_EMBED_DEVICE` | `cuda` or `cpu` for embedding |
| `CMF_DEFAULT_VOICE_FILTER` | `user` / `expert` / `both` |
| `YTI_ARCHIVE_SCHEDULER` | Background YouTube sync (`false` in share mode) |
| `REDDIT_ARCHIVE_SCHEDULER` | Background Reddit sync (`false` in share mode) |
| `REDDIT_SYNC_BACKEND` | `browser` (default) or API/PRAW |

---

## 4. Folder layout

```
cmf_final_pack/
├── README.md                      <- this file (all docs in one place)
├── app.py                         <- Flask API + UI backend
├── START_APP.bat                  <- Windows share launcher
├── requirements.txt
├── .env.example
├── rag_search.py                  <- imported by app at startup
├── brand_media_*.py               <- Spec Compare / media helpers
├── samsung_media_scraper.py
├── templates/index.html           <- CMF UI (voice_filter, rag-v2 APIs)
├── scripts/
│   ├── start_share_app.bat / .ps1
│   ├── scrape_one_youtube.py      <- single-video demo
│   ├── copy_share_data.py
│   ├── run_youtube_sync.ps1
│   └── run_reddit_sync.ps1
├── youtube_archive/               <- YouTube scraper + jobs + storage
│   └── data/
│       ├── youtube_archive.db     <- ~2.7 GB scraped data
│       └── demo_NZJaETgkDvA.json
├── reddit_subreddit_archive/      <- Reddit scraper + jobs + storage
│   └── data/reddit_archive.db     <- ~0.5 GB scraped data
├── competitor_benchmark/          <- Spec comparison (share UI)
├── brand_media/                   <- runtime media cache (placeholder)
└── product_highlights/
    ├── config.py, utils.py, schema.py, runner.py
    ├── sources/                   <- TextChunk and source helpers
    ├── rag/                       <- shared helpers used by rag_v2 (+ v1 compat)
    ├── rag_v2/                    <- load / label / embed / retrieve / analyze
    └── data/rag_v2/
        ├── rag_store.db           <- ~2.3 GB sources + chunks + labels
        └── chroma_comments/       <- HNSW vectors
```

---

## 5. Common commands

### Scrape

```powershell
# YouTube batch sync
python -m youtube_archive sync-batch

# One video demo
$env:YOUTUBE_SSL_VERIFY="0"
python scripts\scrape_one_youtube.py

# Reddit sync-all (browser)
$env:REDDIT_SYNC_BACKEND="browser"
python -m reddit_subreddit_archive sync-all
```

### Build / refresh RAG v2 index

```powershell
python -c "from product_highlights.rag_v2.index_builder import build_index_v2; print(build_index_v2(force=False))"
```

Useful options: `skip_labels=True`, `embed_experts=True` (see `index_builder.py`).

If Chroma looks empty/small after unpack:

```powershell
$env:HIGHLIGHTS_RAG_V2_EMBED_DEVICE="cpu"
python -c "from product_highlights.rag_v2.index_builder import build_index_v2; print(build_index_v2(skip_labels=True, force=False))"
```

### Analyze (CLI)

```powershell
python -c "from product_highlights.rag_v2.runner import analyze_archive_rag_v2; analyze_archive_rag_v2(product='Samsung Galaxy A57', voice_filter='both', dry_run=False, save=True)"
```

### Health (app running)

`GET http://127.0.0.1:5000/api/cmf-rag-v2/health`

---

## 6. Flask API (CMF v2)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/cmf-rag-v2/health` | Store + Chroma + expert counts |
| POST | `/api/cmf-rag-v2/reindex` | Rebuild index |
| POST | `/api/cmf-rag-v2/analyze` | Run CMF analysis |
| POST | `/api/cmf-rag-v2/preview` | Retrieve preview chunks |

---

## 7. Models

| Role | Default |
|------|---------|
| Embed | `all-MiniLM-L6-v2` |
| Label | `gpt-4o-mini` |
| Analyze / synthesize | Qwen via `QWEN_API_BASE` (or GPT override) |

---

## 8. Voice filter

| Value | Meaning |
|-------|---------|
| `user` | User comments only |
| `expert` | Expert transcript / expert Reddit posts |
| `both` | Merge both voices |

Share launcher default: `CMF_DEFAULT_VOICE_FILTER=user`.

---

## 9. Data notes

| Need | Required data |
|------|----------------|
| Analyze only (UI) | `rag_store.db` + `chroma_comments/` |
| Rebuild index | Also `youtube_archive.db` + `reddit_archive.db` |
| Re-scrape | YouTube API key / Reddit browser + Chrome |

Approximate sizes in this pack:

| File | Size |
|------|------|
| `youtube_archive.db` | ~2.7 GB |
| `reddit_archive.db` | ~0.5 GB |
| `rag_store.db` | ~2.3 GB |
| `chroma_comments/` | small (~2 MB) — re-embed if semantic search is empty |

Stop Flask before copying/moving SQLite files when possible.

---

## 10. What was NOT packed (still in original repo)

| Excluded | Why |
|----------|-----|
| `dist/` | Staging / old share builds |
| `youtube_intelligence/` | Legacy path |
| `cmf_research_pipeline/` | Separate pack: `cmf_research_pipeline_pack.zip` |
| `reddit_subreddit_archive/data/browser/**` | Huge HTML dumps; DB is enough |
| `*.zip` dumps of DBs | Redundant |
| `youtube_archive_pilot.db` | Pilot only |
| `product_highlights/data/chroma_highlights_*` | RAG v1 indexes |
| `product_highlights/data/rag_chunks.db` | RAG v1 |
| `model_mention_index.db` | Optional v1 acceleration |
| Midnight Task Scheduler scripts | Ops; schedulers off in share mode |
| `venv/`, `.git/`, `__pycache__/` | Local / IDE |

---

## 11. Complete file map

Paths relative to `cmf_final_pack/`.

### Root / UI / launch

| Path | Description | Needed for |
|------|-------------|------------|
| `README.md` | This documentation | Docs |
| `app.py` | Flask app: CMF v2 APIs, share UI, scraper hooks | Run UI |
| `START_APP.bat` | Windows share launcher | Run UI |
| `requirements.txt` | Python dependencies | Install |
| `.env.example` | Environment template | Config |
| `rag_search.py` | Search helper imported by `app.py` | App startup |
| `brand_media_*.py` | Brand media / Spec Compare support | App startup |
| `samsung_media_scraper.py` | Samsung media helper | Spec Compare |
| `templates/index.html` | CMF + Spec Compare web UI | Run UI |
| `scripts/start_share_app.bat` / `.ps1` | Share launcher (schedulers off) | Run UI |
| `scripts/scrape_one_youtube.py` | Single-video demo scrape | Demo (optional) |
| `scripts/copy_share_data.py` | SQLite-safe data copy helper | Ops (optional) |
| `scripts/run_youtube_sync.ps1` | YouTube sync helper | Ops (optional) |
| `scripts/run_reddit_sync.ps1` | Reddit sync helper | Ops (optional) |

### Spec Compare

| Path | Description | Needed for |
|------|-------------|------------|
| `competitor_benchmark/*.py` | Spec comparison module | Share UI Spec Compare |

### YouTube scraper (`youtube_archive/`)

| Path | Description | Needed for |
|------|-------------|------------|
| `__main__.py` | CLI: `python -m youtube_archive` | Scrape |
| `config.py` | Paths, API, batch settings | Scrape |
| `client.py` | YouTube Data API client | Scrape |
| `channels.py` | Seed channel list | Scrape |
| `resolver.py` | Resolve `@handle` to channel id | Scrape |
| `ingest_videos.py` | Video metadata | Scrape |
| `ingest_transcripts.py` | Captions / transcripts | Scrape |
| `ingest_comments.py` | Comments + replies | Scrape |
| `api_errors.py` | Quota / comments-disabled helpers | Scrape |
| `video_query.py` | Pending video queries | Scrape |
| `jobs/sync_channel.py` | Per-channel sync orchestrator | Scrape |
| `jobs/sync_batch.py` | Incremental batch sync | Scrape |
| `jobs/sync_service.py` | Shared sync entry | Scrape |
| `jobs/sync_all.py` | Sync all channels | Scrape |
| `jobs/sync_pending.py` | Resume incomplete syncs | Optional |
| `storage/database.py` | SQLite models | Scrape |
| `storage/repository.py` | Upserts / queries | Scrape |
| `scheduler.py` | Background scheduler | Optional |
| `dashboard_data.py` | Flask dashboard from archive | Optional |
| `status.py` / `viewer.py` | Status / inspect DB | Optional |
| `data/youtube_archive.db` | Scraped YouTube archive | Rebuild index |
| `data/demo_NZJaETgkDvA.json` | Demo scrape JSON | Demo |

### Reddit scraper (`reddit_subreddit_archive/`)

| Path | Description | Needed for |
|------|-------------|------------|
| `__main__.py` | CLI: `python -m reddit_subreddit_archive` | Scrape |
| `config.py` | Paths / backend | Scrape |
| `subreddits.py` | Seed subreddit list | Scrape |
| `ingest.py` | Parse post/comment records | Scrape |
| `client.py` / `fetcher.py` | Public JSON client path | Optional API path |
| `praw_client.py` | PRAW backend | Optional |
| `jobs/sync_all.py` | Sync all subreddits | Scrape |
| `jobs/sync_subreddit.py` | Backend router | Scrape |
| `jobs/sync_subreddit_browser.py` | Selenium scraper | Scrape (default) |
| `jobs/sync_subreddit_api.py` | API/PRAW sync | Optional |
| `browser/driver.py` | Chrome driver | Browser scrape |
| `browser/json_fetch.py` | In-browser JSON | Browser scrape |
| `browser/parse.py` | HTML/JSON parse | Browser scrape |
| `storage/database.py` | SQLite models | Scrape |
| `storage/repository.py` | Upserts | Scrape |
| `scheduler.py` | Background scheduler | Optional |
| `status.py` / `viewer.py` | Status / browse | Optional |
| `data/reddit_archive.db` | Scraped Reddit archive | Rebuild index |

### RAG v2 (`product_highlights/rag_v2/`)

| Path | Description | Needed for |
|------|-------------|------------|
| `index_builder.py` | Orchestrate load -> label -> embed | Index |
| `source_loader.py` | Archives -> sources + comment chunks | Index |
| `expert_loader.py` | Expert transcript/post chunks | Expert voice |
| `source_labeler.py` | GPT phone-model labeling | Index |
| `chroma_index.py` | MiniLM embeddings + Chroma HNSW | Index / retrieve |
| `store.py` | `rag_store.db` CRUD | Index / analyze |
| `schema.py` | SQLAlchemy tables | Index / analyze |
| `config.py` | Paths, HNSW, models | All v2 |
| `retriever.py` | Semantic + BM25 + `voice_filter` | Analyze |
| `runner.py` | End-to-end CMF analyze | Analyze |
| `extractor.py` | Per-chunk LLM extraction | Analyze |
| `synthesis.py` | CMF summary synthesis | Analyze |
| `aggregator.py` | Build analysis report | Analyze |
| `context_payload.py` | Chunk -> GPT payload (+ voice) | Analyze |
| `prompts.py` | Default prompts | Analyze |
| `time_analysis.py` | Time-narrative path | Optional |
| `smoke_test.py` | Smoke tests | Optional (not runtime) |
| `data/rag_v2/rag_store.db` | Sources, chunks, labels | Analyze |
| `data/rag_v2/chroma_comments/` | HNSW vector index | Semantic search |

### Shared helpers (`product_highlights/rag/` — used by v2)

| Path | Description | Needed for |
|------|-------------|------------|
| `openai_client.py` | OpenAI / Qwen clients | Label + analyze |
| `bm25.py` | BM25 fusion | Retrieve |
| `query_planner.py` | Semantic/BM25 query plan | Retrieve |
| `thread_context.py` | Comment thread context | Load |
| `video_scope.py` | Phone-review video filter | Load |
| `chunk_builder.py` | Transcript chunking (experts) | Experts |
| `dynamic_model.py` | Resolve product/model name | Analyze |
| `models.py` | Primary model list for API/UI | UI |
| `runtime.py` | Heavy-work / analyze locks | Analyze |
| `visualizer.py` | Charts for reports | Viz |
| `phone_tagger.py` | Strict model tagging | Load |
| `config.py` | Shared prompt defaults | Analyze |
| `extractor.py` / `aggregator.py` | Shared helpers for v2 | Analyze |

Other `product_highlights/rag/*` files (v1 runners/indexes) are kept so `app.py` imports do not break; share UI uses **rag_v2** APIs.

### Other `product_highlights/`

| Path | Description | Needed for |
|------|-------------|------------|
| `config.py` | `YOUTUBE_DB` / `REDDIT_DB` paths | Load |
| `utils.py` | `safe_print`, `slugify`, timestamps | All |
| `schema.py` | `HIGHLIGHT_CATEGORIES` for prompts | Analyze |
| `sources/chunks.py` | `TextChunk` dataclass | Analyze |
| `runner.py` | Legacy non-RAG analyze path | App compat |

---

## 12. Troubleshooting

| Issue | Fix |
|-------|-----|
| App won't start / missing module | `pip install -r requirements.txt` inside `venv` |
| SSL errors to OpenAI/Qwen | `OPENAI_SSL_VERIFY=0` |
| 0 chunks in UI | Confirm UI calls `/api/cmf-rag-v2/*`; check health endpoint |
| Empty semantic search | Re-run `build_index_v2(skip_labels=True)` with `HIGHLIGHTS_RAG_V2_EMBED_DEVICE=cpu` |
| YouTube 403 / quota | Check `YOUTUBE_API_KEY`; some videos have comments disabled |
| Reddit browser scrape fails | Install Chrome; `webdriver-manager` is in requirements |
| Import path errors | Run commands from pack root |

---

## 13. Security

- Do **not** commit real `.env` secrets.
- Rotate any API keys that were shared in chat or pasted into slides.
- Pack may contain scraped public comments — treat as internal data.

---

## 14. Sister pack

| Zip | Purpose |
|-----|---------|
| **`cmf_final_pack.zip`** (this pack) | Scrape + RAG v2 UI + CMF analyze |
| `cmf_research_pipeline_pack.zip` | Separate LRSA / ECTMS research labeling pipeline |

Research pack needs archive DBs from this pack (or env path overrides). See that pack's `README.md` for run steps.
