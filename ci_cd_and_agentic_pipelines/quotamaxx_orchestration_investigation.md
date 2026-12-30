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

- `pytest scripts/test_quotamaxx.py`: **`22 passed in 0.04s`** (scrubber, router, static-first handoff, NotebookLM review gate, `doctor`, `thinkingLevel` vs `thinkingBudget`, 3-key failover, `400` retry, persistent `AI-Bus/` sessions).
- Live probes: `gemini-helium` (`HELIUM_LIVE_OK`), `gemini-4-hydrogen` (`HTTP 200`), `gemini-api 0.8.0` (`gemini-3.5-flash-lite` `completed`), `nlm usage` (`NOTEBOOKLM_TIER_PRO_CONSUMER_USER`), `kaggle quota` (`30.00h` GPU / `19.99h` TPU / `\$10` daily proxy), `stitch` OAuth (`humananimal.ds@gmail.com`, PRs `#1–#6` `OPEN`), `billing-killswitch` (`DRY_RUN` `HTTP 200` → armed `DRY_RUN=false`), `AI-Bus/` round-trip (`ROUNDTRIP_TOKEN_7491`), `Google Integrations` `Import code` (byte-for-byte `gh api` match).
- Deferred Phase 2: evict unused legacy repos (`cruxdag`, etc.) once learning loop settles.
