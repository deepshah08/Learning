# Tech Radar Pipeline Incident Investigation

> Companion: durable architecture at [./tech_radar_pipeline_knowledge.md](./tech_radar_pipeline_knowledge.md)
> Date: 2026-11-28 | Repo: `deepshah08/agentic-workflows` | Workflow: `.github/workflows/tech-radar.yml`

## 1. Symptom & Timeline
- **Symptom**: Daily scheduled GitHub Actions workflow `Daily Tech Radar Scout & Dispatch` (`tech-radar.yml`) failed every day from **2026-11-02** (`41471337781`) through **2026-11-28** (`46159346462`).
- **Last known good run**: `41309283894` on **2026-11-01** (`b00aab9`).
- **Triggering commit**: `c5fedb9` / `f690612` pushed on 2026-11-01.

## 2. Root Causes Identified

### 2.1 Immediate Crash: `NameError: name 'line_edge' is not defined`
In `pipelines/tech-radar/radar_scout.py` (`synthesize_card`, line 550), commit `c5fedb9` inserted `# Dynamic velocity badge` and accidentally deleted:
```python
line_edge = clean_sentence(synthesize_edge(repo, full_text, lang), max_len=72)
```
Every run crashed as soon as `synthesize_card(repo)` was called.

### 2.2 Latent `UnboundLocalError` on `stars`
In `synthesize_card`, `stars` was referenced inside the `days_old <= 14` breakout check before `stars = repo.get("stargazers_count", 0)` was assigned. Any repo created within the last 14 days would raise `UnboundLocalError`.

### 2.3 Missing `if w in full_text:` in Categorization
In `synthesize_card`, the `"Training / Pipeline"` loop (`for w in ["streaming", "lora", "fine-tune"]:`) lacked `if w in full_text:`, causing every fallback `"Developer Tool"` repo to be misclassified as `"Training / Pipeline"`.

### 2.4 GitHub Search API HTTP 403 Rate-Limit Exhaustion
`radar_scout.py` issued 34+ `/search/repositories` queries with `0.2s–0.3s` sleeps, exceeding GitHub's 30 req/min Search API limit and causing HTTP 403 failures on bi-weekly velocity and breakthrough queries without retrying.

### 2.5 Mailer & Year-Rollover Fragility
- `radar_mailer.py` referenced undefined `card_count` when `featured_cards` was empty.
- `radar_mailer.py` had no retry or Resend → SMTP fallback on transient delivery errors.
- `radar_scout.py`, `radar_indexer.py`, and `radar_mailer.py` hardcoded `2026-01-01` cutoffs or `2026-*.md` globs.
- `tests/test_5_runs_rotation.py` passed because it used pre-built cards from `LATEST.json` and never exercised `synthesize_card()`.

## 3. Resolution & Verification
- Fixed all bugs in `radar_scout.py`, `radar_mailer.py`, `radar_indexer.py`, and `.github/workflows/tech-radar.yml` (commit `ac82b2a`).
- Added `tests/test_tech_radar_resilience.py` (6 unit/regression tests) and wired it into `tech-radar.yml` before scouting.
- Verified locally (`6/6` unit tests + `test_5_runs_rotation.py` + live `--dry-run`) and via live GitHub Actions `workflow_dispatch` run `46182236854` (completed with `success` in `1m39s`, producing `radar/2026-11-28.md` and `LATEST.md`).
