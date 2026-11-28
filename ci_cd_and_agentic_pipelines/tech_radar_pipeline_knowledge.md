# Tech Radar Pipeline Architecture & Resilience

> Companion: investigation journey at [./tech_radar_pipeline_investigation.md](./tech_radar_pipeline_investigation.md)
> Repo: `deepshah08/agentic-workflows` | Schedule: Daily `06:00 UTC` (`.github/workflows/tech-radar.yml`)

## 1. Pipeline Stages
1. **Regression Gate**: `python3 -m unittest tests/test_tech_radar_resilience.py -v`
2. **Scout (`pipelines/tech-radar/radar_scout.py`)**:
   - Queries GitHub `/search/repositories` across `DEFAULT_TOPICS`, breakthrough queries, and 14-day bi-weekly velocity queries.
   - Enforces `2.1s` pacing between search requests to stay under GitHub's 30 req/min Search API limit, plus `fetch_json()` retry/backoff respecting `Retry-After` and `X-RateLimit-Reset` on HTTP 403/429 and 5xx/network errors.
   - Fetches Hugging Face trending GGUF models, OpenRouter free models, and HF daily papers.
   - Applies 7-day rolling cooldown deduplication via `radar_indexer.get_cooldown_set()` (with `[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9].md` fallback).
   - Guards against empty output: aborts before overwriting `LATEST.md` / `LATEST.json` if `not cards and not papers`.
3. **Index (`pipelines/tech-radar/radar_indexer.py`)**:
   - Upserts cards and `featured_history` into `radar/radar_index.db` (SQLite FTS5).
4. **Dispatch (`pipelines/tech-radar/radar_mailer.py`)**:
   - Renders plaintext + HTML digest.
   - Primary: Resend API (`RESEND_API_KEY`) with retries; automatic fallback to SMTP (`SMTP_USER`/`SMTP_PASS`) on failure.
5. **Commit & Push**:
   - Runs `git pull --rebase --autostash origin main` before `git push` to prevent race-condition failures.
