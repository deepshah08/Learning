# Quotamaxx Orchestration — Investigation Journey

> **Companion:** durable architecture at [./quotamaxx_orchestration_knowledge.md](./quotamaxx_orchestration_knowledge.md)
> **Runbook:** operational commands at [./QUOTAMAXX_OPERATING_RUNBOOK.md](./QUOTAMAXX_OPERATING_RUNBOOK.md)
> **Session Dates:** `2026-12-28` – `2026-12-29`

---

## 1. Starting Goal & Constraints

Build interconnected, zero-waste workflow across separate AI/compute quotas (`Antigravity`, `AI Studio API`, `AI Studio Playground`, `Gemini App`, `NotebookLM`, `Kaggle`, `Colab Free`, `GitHub Copilot`, `Stitch Loop/Canvas`, and `\$300` GCP Welcome Credits) with **Antigravity** as master controller. Treat Google Labs tools (`Stitch`, `CC`, `Project Genie`) as ephemeral experiments (evict like `Jules` if sunset).

---

## 2. Empirical Discoveries, Failures & Refuted Hypotheses

| # | Hypothesis / Assumption | Empirical Reality / Evidence | Resolution |
| :--- | :--- | :--- | :--- |
| **1** | Antigravity Desktop BYOK (`Settings > Models > API Keys`) acts as automatic overflow when plan quota runs out | Official docs + UI text confirm BYOK **replaces all local chats** with API billing, disables partner models locally, fails hard on `429`/`402`, requires full relaunch | Leave Desktop BYOK **blank**. Offload via `gemini-architect` MCP + `gemini-api` CLI; reserve `agy` CLI (`GEMINI_API_KEY`) for blackouts |
| **2** | Existing `gemini-architect` key (`...bk6w`, project `antigravity` / `gen-lang-client-0772686555`) hits free tier | Returned **`HTTP 402: prepayment credits depleted`** across all models despite **`\$90` eligible GCP/GDP credits** (`My Billing Account` at `\$0.00` Prepay) | Added 3-key failover (`GEMINI_API_KEY -> GEMINI_FREE_API_KEY -> GEMINI_FREE_API_KEY_2`) using separate unbilled Free-Tier projects (`...W9Bs`, `...17LU`) |
| **3** | `gemini-helium` accepts legacy `thinkingBudget` | Helium / Gemini 4 models reject `thinkingBudget` with `HTTP 400 INVALID_ARGUMENT` | Switched to `thinkingConfig.thinkingLevel: "MEDIUM"` + automatic 400-retry fallback; verified live `HELIUM_LIVE_OK` |
| **4** | `\$300` GCP Welcome Credit covers Vertex AI / AI Studio | Billing screenshot shows Start Date **`December 28, 2026`** (End **`March 29, 2027`**) — post-Nov 16, 2026 terms **exclude both AI Studio and Vertex AI** | Scoped `agy-quotamaxx-2026` strictly to non-AI infra; capped GCS at **`<= 5 GB`** (US Always Free) |
| **5** | Shared `gdrive` plugin CLI never throttles | Hit transient **`403 RATE_LIMIT_EXCEEDED`** on Antigravity shared OAuth project (`project_number:282635748054`, `12000 req/min` global) | Kept backoff/quiet failure in `session-pickup` poller; noted Drive for Desktop as zero-API upgrade |
| **6** | `billing-killswitch` Gen2 Cloud Function works on first deploy | Dry-run `$295` Pub/Sub test caught **3 silent bugs**: (a) Eventarc `403` missing `roles/run.invoker` + `gcp-sa-pubsub` `roles/iam.serviceAccountTokenCreator`; (b) `TypeError` (2 args) missing `@functions_framework.cloud_event`; (c) `getBillingInfo()` `403` because `roles/billing.projectManager` lacks `resourcemanager.projects.get` (`roles/browser`) | Fixed all 3, re-verified `HTTP 200` → **`DRY_RUN: would unlink billing from agy-quotamaxx-2026.`**, then armed `DRY_RUN=false` (`billing-killswitch-00003-vb8`) |
| **7** | `gen-lang-client-0197650684` (`Gemini API`) was duplicate/paid | Created `2025-02-25`, `billingEnabled: false`, only `generativelanguage.googleapis.com` — pre-import AI Studio project | Documented as optional **3rd independent free-tier pool** (hidden in AI Studio UI until imported) |
| **8** | Official `notebook.googleapis.com/mcp` handles Studio prompts | Official preview lacks Q&A, Deep Research triggers, Mind Map/Video/Audio generation | Installed **`notebooklm-mcp-cli v0.21.5`** (`nlm`, `55` MCP tools, `--storage protected` macOS Keychain) for source-gate → Studio injection |
| **9** | `@google/stitch` CLI can trigger `► Start` on Loop suggestions | `stitch api --schema` (`100` endpoints) excludes `tasks`; CLI rejects `tasks` (*"Task and activity endpoints are not available via the Stitch CLI"*); `generate solution` only runs `assessments:generate` | Kept **Stitch sandbox containment** (trigger `► Start` via UI / Tier 2 browser subagent; verified PRs `#1–#6` opened on `deepshah08/portfolio` with 0 Antigravity build quota) |
| **10** | Gemini Web GitHub connector failed with `Can't complete this request (13)` due to stale Google link | `myaccount.google.com` link was brand-new (`19 min` old); root cause was **`Google Integrations` GitHub App authorized at user level but NOT installed** on repos (`deepshah08/portfolio` is `PRIVATE`) | Installed `Google Integrations` on **All repositories** without delinking; `Import code` succeeded immediately (verified byte-for-byte via `gh api`: `index.html` `8201` B) |
| **11** | `AI-Bus/` `Export to Docs` lands inside `AI-Bus/outbox/` | Round-trip test proved: (a) `.md` works natively in `Add from Drive`; (b) **`Export to Docs` always lands in `My Drive` root** (`outbox/` stayed empty); (c) Doc title truncates prompt at ~50 chars; (d) `gdrive export --format md` escapes underscores (`ROUNDTRIP\_TOKEN\_7491`) | Built persistent `session-{start,pickup,reply,list,close}` in `quotamaxx_router.py`: emits **`[AGY-OUT <id>-tXX]`**, polls both `outbox/` and `My Drive`, unescapes `\_` → `_`, dedups via `seen_ids.txt`, auto-moves Docs into `outbox/` |
| **12** | Antigravity should review Stitch PRs manually | Burns Antigravity quota; Stitch Loop has no open-PR webhook reviewer | Turned on **GitHub Copilot Auto PR Review** (cross-vendor: Stitch builds → Copilot reviews → human/Antigravity merges) |

---

## 3. Rejected Paths (Do Not Re-Walk)

- **Antigravity Desktop BYOK for overflow:** overrides all local chats, no auto-fallback, disables partner models, needs relaunch.
- **`gemini-webapi` / `luckycat133/gemini-web-mcp`:** rejected to avoid stacking a 2nd unofficial cookie scraper beside `nlm` on primary account `humananimal.ds@gmail.com` (and it does not solve a closed MacBook anyway).
- **Antigravity re-implementing Stitch Loop specs locally:** defeats quota containment; Stitch owns PR creation in its sandbox.
- **24/7 always-on watcher (IT13 Max Docker / Cloud Run):** deferred — user confirmed lid closed means not actively developing.
- **Bulk storage on GCS / `\$6.05/min` Genie 4 API:** GCS capped `<= 5 GB` (bulk stays on NAS/Pi 5); Project Genie stays on free Labs web UI for screen-shared play with Pranali.
- **Legacy `gemini-3.x` in default AI Studio ladder:** replaced per user directive with **`gemini-helium` → `gemini-4-hydrogen` → `gemma-4-26b-a4b-it`**.

---

## 4. Verification Timeline

- `pytest scripts/test_quotamaxx.py`: **`24 passed in 0.04s`** → updated post-audit to **`37 passed in 0.06s`** (added scrubber bypass/precision, routing regressions, `.ipynb`, atomic `403` retry, code-aware `\_`, `402` cooldown, `14K` TPM guard, SQLite ledger, poison-pill, `\$145`/`\$232`, allowlist).
- Live probes: `gemini-helium` (`HELIUM_LIVE_OK`), `gemini-4-hydrogen` (`HTTP 200`), `gemini-api 0.8.0` (`gemini-3.5-flash-lite` `completed`), `nlm usage` (`NOTEBOOKLM_TIER_PRO_CONSUMER_USER`), `kaggle quota` (`30.00h` GPU / `19.99h` TPU / `\$10` daily proxy), `stitch` OAuth (`humananimal.ds@gmail.com`, PRs `#1–#6` `OPEN`), `billing-killswitch` (`DRY_RUN` `HTTP 200` → armed `00003-vb8` → hardened `00004-keg`), `AI-Bus/` round-trip (`ROUNDTRIP_TOKEN_7491`), `Google Integrations` `Import code` (byte-for-byte `gh api` match), **post-relaunch MCP** (`RELAUNCH_MCP_OK`: `402` cached → `helium` `503` ×2 → `4-hydrogen` `200`, `84` tok logged).

---

## 5. Neon Medium 3-Round Adversarial Audit (`neon-rev`, `2026-12-29`)

Persistent Gemini Web (`Neon · Medium`) review session: `https://gemini.google.com/app/c81b02ef4015689b` (exported to Docs each round; closed `STATUS: COMPLETED`).

### Key Verified Bugs Caught & Fixed
- **`classify_task()` ordering & substring bugs:** `'terraform password for gcs bucket'` hit `gcp_300_infra` (Rule 1 > Rule 2); `'token'`/`'tax'`/`'nas'`/`'t4'` caused false hits (`syntax`, `dynasty`, `gpt4`). Fixed with Rule 0 privacy gate + `\b` / `(?<!\w)` regex + added `architecture`.
- **5/5 `SECRET_PATTERNS` bypasses + duplicate sanitizer:** quoted `api_key="..."`, JSON `{"password": "..."}`, `export API_KEY=...`, JWT `eyJ...`, AWS `AKIA...` bypassed `quotamaxx_router.py`; `gemini_mcp_server.py` carried a stale copy. Unified into `scripts/secret_scrubber.py` (added Google cookies, dropped generic `cookie`/`sid`).
- **Live dogfood bugs in `AI-Bus/`:** `gdrive` `403` left orphan `outbound-t01.md` without `neon-rev.json`; `docs.google.com` OnePick ran in a cross-origin frame redacted by automated browser panes; `--max 25`, zero `fcntl.flock`, global `\_` unescape. Hardened (`pending_upload`, `.bus.lock`, cap `200`, code-aware `\_`) and cancelled `task-512` (Option A: slim manual).
- **GCP kill switch & IAM blast radius:** Welcome Credit ends **Mar 29, 2027** vs budget end **Mar 31, 2027**; `\$290` threshold ignored `80%` (`\$232`) alert. Deployed `billing-killswitch-00004-keg` (`KILL_THRESHOLD_USD=230.0`, `ALLOWED_PROJECTS`, poison-pill 200-ack, optional webhook), attached `billing-killswitch-dlq` (`maxDeliveryAttempts: 5`), created `billing-killswitch-deadman-mar28` (`2027-03-28T00:00:00Z`).
- **Definitive IAM proof (`agy-kill-test-261229`):** Throwaway SA holding only `roles/billing.projectManager` + `roles/browser` (no billing-account role) successfully unlinked billing (`billingEnabled: false`, `200 OK`) after `serviceUsageConsumer` negative-cache cleared. **Revoked `roles/billing.admin` from `billing-killswitch-sa` on `014627-13C623-ACA23A`** and deleted `agy-kill-test-261229`.
- **Rebuttals Neon dropped/downgraded & Round 3 catches:** Dropped Pi 5 cron move (Amdahl's Law) and `nlm` 55-tool schema tax (lazy-loaded). Downgraded shared-acct budget trigger (already `projects/924589315364`), `session-reply` context re-embed (explicit flags only), and replacing Consumer Pro/NotebookLM. Caught in Round 3 stress-test: `\$240` misses `80% = \$232` (used `\$230.0`), `\b.ipynb\b` fails at whitespace/SOL (used `(?<!\w)`), header-only `\_` misses footer/prose, generic `cookie`/`sid` over-redacts. Round 3 blind-spot catch: self-immolation blackout post-unlink + poison-pill retry handling.
- **Confirmed `models.list`:** Both `models/gemini-helium` and `models/gemini-4-helium` exist live (no alias drift).
- **Deferred by user choice:** Hardcoded fallback key in `gemini_mcp_server.py`, `Google Integrations` repo allowlist, Stitch Loop PR cap (keep throughput vs 2,000 Actions min/mo + Copilot AI Credits), `0772686555` prepay (`402` cooldown eliminates latency meanwhile), `0197650684` unimported.

---

## 6. Post-Audit Tangent: Official `gemini-api 0.8.0` Free-Tier Discovery & `gemini-web-mcp` Eval (`2026-12-29`)

- **Official Tier 1 `gemini-api 0.8.0` works on `$0` free-tier key (`...Bs`):**
  - **`antigravity-preview-09-2026`** ran **`model: gemini-4-neon`** with `environment: remote` (`c5c1ca781104b7d074a202cadf0c2418`), returning `status: completed` (`AGY_OK`, `5,484` input / `5` output / `27` thought tok).
  - **`gemini-decision-2`** (`gemini-api decide`) returned `confidence: 0.992` with **`0` output tokens** (`91` input tok).
  - **`deep-research-preview-04-2026`** validated via `--dry-run` (`POST /v1beta/interactions`, `background: true`; not live-run yet).
- **Read-only inspection of unofficial cookie-based MCPs (zero cookies extracted, nothing installed):**
  - `Luckycat133/gemini-web-mcp` (`v0.25.39`, `7` stars, pushed `2026-12-27`, `AGPL-3.0`): 6-tool `gemini-mcp-function` (`gemini_ask`, `gemini_run_task`, `gemini_research`, `gemini_create_media`, `gemini_get_operation_status`, `gemini_get_operation_result`), 6-tool `gemini-mcp-account` (`gemini_history`, `gemini_manage_chat`, `gemini_delete_chat`, `gemini_notebooks`, `gemini_manage_notebook`, `gemini_tasks`), `17`-tool full catalogs (Gems/Skills/schedules), and local HTTP proxy `127.0.0.1:18090/v1` serving `gemini-4-{auto,helium,neon,carbon}`.
  - `HanaokaYuzu/Gemini-API` (`3,954` stars, pushed `2026-11-16`, `AGPL-3.0`): upstream reverse-engineered wrapper.
  - **Decision:** Keep paused — unofficial `__Secure-1PSID`/`__Secure-1PSIDTS` cookie extraction stacks a 2nd ToS/flag risk beside `nlm` on `humananimal.ds@gmail.com` while official `gemini-api 0.8.0` already covers `gemini-4-neon` sandboxed runs and `0`-output-token decisions at `$0`.
- Deferred Phase 2: evict unused legacy repos (`cruxdag`, etc.) once learning loop settles.
