# Quotamaxx Orchestration — Durable Architecture & Knowledge

> **Origin:** investigation journey at [./quotamaxx_orchestration_investigation.md](./quotamaxx_orchestration_investigation.md)
> **Runbook:** operational commands at [./QUOTAMAXX_OPERATING_RUNBOOK.md](./QUOTAMAXX_OPERATING_RUNBOOK.md)
> **Last Verified:** `2026-12-29`

---

## 1. End-to-End Topology

```mermaid
flowchart LR
    subgraph Control["Antigravity Master Control Plane"]
        AGY["Antigravity App\n(Plan Quota, Edits, SSH, Subagents)"]
        AGYCLI["agy CLI\n(Emergency Overage via GEMINI_API_KEY)"]
        RT["scripts/quotamaxx_router.py\n(doctor | route | scrub | handoff | notebook-card | session-*)"]
        GARCH["gemini-architect MCP\n(helium -> 4-hydrogen -> gemma-4-26b, 3-key failover)"]
        NLMMCP["notebooklm MCP (55 tools) + nlm v0.21.5\n(Source Gate -> Studio Injection)"]
        COLABMCP["colab-mcp v1.0.1\n(Interactive T4 / v5e-1)"]
        KAG["Kaggle CLI / MCP\n(30h T4 x2, 20h TPU, $10/day Proxy)"]
        BUS["Drive AI-Bus/ (gdrive / gdocs)\nPersistent Multi-Turn Sessions"]
    end

    subgraph External["Independent Quota & Compute Pools"]
        AIS["AI Studio API\nFree x2 (+1 unimported) + $90 GDP Credits"]
        GAPP["Gemini App (Pro)\nAuto / Helium / Neon / Carbon\n+ Import code ZIP"]
        NLM["NotebookLM / Gemini Notebook\n0-Byte Storage + Studio Suite"]
        STITCH["Stitch Loop & Canvas\n(Lab Sandbox -> PRs)"]
        COPILOT["GitHub Copilot\n(Auto PR Review / Fusion)"]
        COL["Colab Free (Dynamic)"]
        KAGP["Kaggle Cloud Pool"]
        GCP["GCP agy-quotamaxx-2026\n$300 Credit (exp. Mar 29, 2027)\n$230 Kill Switch + DLQ + Mar 28 DMS"]
    end

    AGY --> RT
    RT --> GARCH --> AIS
    AGYCLI -.-> AIS
    RT --> NLMMCP --> NLM
    RT --> COLABMCP --> COL
    RT --> KAG --> KAGP
    RT --> BUS <--> GAPP
    GAPP -.->|"ZIP snapshot (Google Integrations App)"| STITCH
    AGY -->|"► Start (UI/Tier 2)"| STITCH
    STITCH -->|"Opens PRs in sandbox"| COPILOT
    COPILOT -->|"Cross-vendor review"| AGY
    AGY -.->|"Non-AI infra, GCS <= 5 GB"| GCP
```

---

## 2. Multi-Pool Quota & Privacy Matrix

| Lane | Quota / Reset | Model / Tool Role | Privacy & Hard Constraints |
| :--- | :--- | :--- | :--- |
| **1. Antigravity** *(Master)* | Plan baseline (Pro trial / paid 5h + weekly) | File edits, git, SSH/NAS/Pi 5/IT13 Max, subagents, MCP orchestration | Keep Desktop BYOK **blank**; never waste plan quota re-implementing Stitch PRs |
| **2. AI Studio API** *(Free ×2 + Paid)* | Per-project: `gemini-helium` `5/250K/20`, `gemini-4-hydrogen` `5/250K/20`, `gemma-4-26b-a4b-it` `30/16K/14.4K` *(browser-reported)*; Paid: `\$90` GDP credits blocked by `\$0.00` Prepay | Ladder: **`gemini-helium` (`MEDIUM`) → `gemini-4-hydrogen` (`MEDIUM`) → `gemma-4-26b-a4b-it`**; `antigravity-preview-09-2026` | Free-tier prompts may be reviewed — **auto-scrubbed**, never send secrets/family data. Projects: `0773052177` (`...W9Bs`), `0265935749` (`...17LU`), `0197650684` (unimported 3rd pool), `0772686555` (`...bk6w`, Tier 1 Prepay) |
| **3. AI Studio Playground** | Separate 24h `PRO TRIAL` web quota | Interactive tests (`Gemini 4 Hydrogen High`) | Stay on `Switch to subscription` — do **not** click `Link an API key` |
| **4. Gemini App** *(Consumer `Pro`)* | Separate consumer pool | `Auto` / `Helium` / `Neon` / `Carbon` (`Low`/`Medium`/`High`), Deep Research, Canvas | Official persistent bus via Drive `AI-Bus/`. `Google Integrations` App enables `Import code` ZIP snapshots (`<5,000` files, `<100 MB`; use `Neon`/`Carbon` for file reads, `Helium Low` showed listing only) |
| **5. NotebookLM** *(Gemini Notebook)* | `PRO` 5h rolling compute + weekly meter | Grounded Q&A, Deep Research, Mind Map, Video/Audio (`immersive` archetypes), interactive HTML `site`, Quiz, Flashcards | **0 bytes** Drive quota. Always pass Phase 2 source-review gate (`research start` *no* `--auto-import` → `source list` + `describe`) before Studio `--source-ids` / `--focus` injection. Auth in macOS Keychain (`--storage protected`) |
| **6. Stitch Loop & Canvas** *(Labs)* | Separate Google Labs quota | Canvas: UI/design systems (`StitchMCP`, `21` tools). Loop: 24/7 repo insights → PRs (`@google/stitch v0.14.2`, `8` templates, `22` workspace skills) | **Containment:** Stitch builds PRs in its own sandbox. CLI lacks `tasks`/`► Start` endpoint (use UI / Tier 2 browser subagent). Unified OAuth + `STITCH_API_KEY` |
| **7. GitHub Copilot** | Monthly GitHub AI Credits (`Pro`: `~1,500/mo`) + Actions min on private repos | Native **auto PR code review** (ruleset on `main`), `Copilot Fusion`, `Automations`, `@github/copilot` CLI | Comment-only feedback; use `Lite`/`Balanced` on small diffs, `Max` Fusion on critical diffs |
| **8. Kaggle** (`dungeonmaster08`) | `T4 ×2` `30h/wk` · `TPU v5e-8` `20h/wk` · CPU unlimited · Proxy `\$10/day`, `\$100/mo` (Sat `00:00 UTC`) | Batch PyTorch FP16, Polars/DuckDB ETL, 41-model evals | Never use `bfloat16` on T4 (`10×` slower). See [./KAGGLE_OFFLOAD_RUNBOOK.md](./KAGGLE_OFFLOAD_RUNBOOK.md) |
| **9. Colab Free** (`colab-mcp v1.0.1`) | Dynamic `T4` / occasional `TPU v5e-1` (`12h` cap, `~90m` idle) | Interactive `.ipynb` debugging via `open_colab_browser_connection` | Requires client `notifications/tools/list_changed`; dynamic cooldown |
| **10. GCP `agy-quotamaxx-2026`** | **`\$300.00`** Welcome Credit (`2026-12-28` – `2027-03-29`) | Cloud Run, Cloud Build, Cloud Scheduler, Pub/Sub, BigQuery, Secret Manager, `notebook.googleapis.com` | **Post-Nov 16, 2026 terms exclude AI Studio & Vertex AI.** **GCS capped `<= 5 GB`.** Armed `\$230` kill switch (`00004-keg`, `projectManager`-only) + DLQ + Mar 28 dead-man switch |

---

## 3. Interaction & Token-Efficiency Tiers

1. **Tier 1 (`~50–500` tok/action, default):** CLIs, APIs, MCPs (`run_command`, `quotamaxx_router.py`, `nlm`, `stitch`, `gh`, `gcloud`, `gemini-api`, `kaggle`, `gdrive`/`gdocs`, multiplexed SSH).
2. **Tier 2 (`~500–2k` tok/action, disclaimer required):** `browser` subagent via Chrome DevTools DOM snapshots — only when no CLI/API endpoint exists (e.g., Stitch Loop `► Start`, AI Studio rate limits).
3. **Tier 3 (`~1.5k–10k+` tok/step, last resort):** Screenshots / native GUI — final visual check only after 3 code-level passes.

---

## 4. Armed `\$230` GCP Kill Switch IAM Contract (`\$290` Budget)

> **Post-Session Correction (2026-12-29):** Empirical throwaway test (`agy-kill-test-261229`) proved `roles/billing.projectManager` + `roles/browser` **alone** unlinks billing (`billingEnabled: false`, `200 OK`) — `roles/billing.admin` was **revoked** from `billing-killswitch-sa` on `014627-13C623-ACA23A` (only `humananimal.DS@gmail.com` holds billing admin now). Also lowered `KILL_THRESHOLD_USD` from `290` → `230.0` so the `80%` alert (`\$232.00`) fires with a `\$68` lag buffer.

- **Budget:** `billingAccounts/014627-13C623-ACA23A/budgets/34d3e062-fa09-44b1-a9a3-352a28385727` (`290 USD`, **`EXCLUDE_ALL_CREDITS`**, project-scoped `projects/924589315364`, `2026-12-01` → `2027-03-31`, `50/80/95/100%` = `\$145/\$232/\$275.50/\$290` `CURRENT_SPEND`, topic `projects/agy-quotamaxx-2026/topics/billing-killswitch`).
- **DLQ & Dead-Man Switch:** `billing-killswitch-dlq` attached to Eventarc subscription (`maxDeliveryAttempts: 5`, `gcp-sa-pubsub` holds `roles/pubsub.publisher` on DLQ + `roles/pubsub.subscriber` on sub). Cloud Scheduler `billing-killswitch-deadman-mar28` (`0 0 28 3 *`, `Etc/UTC`, next `2027-03-28T00:00:00Z`) sends `costAmount: 999` 1 day before Welcome Credit expiry.
- **Function:** `billing-killswitch` (Gen2, `us-central1`, `python313`, revision **`billing-killswitch-00004-keg`**, **`DRY_RUN=false`**, `KILL_THRESHOLD_USD=230.0`, `ALLOWED_PROJECTS={"agy-quotamaxx-2026"}`, poison-message 200-ack guard, structured JSON logs, optional out-of-band `WEBHOOK_URL` POST timeout `3s`), decorated with `@functions_framework.cloud_event`.
- **Service Account:** `billing-killswitch-sa@agy-quotamaxx-2026.iam.gserviceaccount.com`
  - `roles/browser` on `agy-quotamaxx-2026` (`resourcemanager.projects.get` for `getBillingInfo`)
  - `roles/billing.projectManager` on `agy-quotamaxx-2026` (`deleteBillingAssignment` — verified sufficient for unlink!)
  - `roles/run.invoker` on Cloud Run service `billing-killswitch`
  - `roles/iam.serviceAccountTokenCreator` granted to `service-924589315364@gcp-sa-pubsub.iam.gserviceaccount.com` on `billing-killswitch-sa`
  - *(Zero billing-account-level IAM roles.)*

---

## 5. `AI-Bus/` Persistent Multi-Turn Session Contract (Slim Manual — Option A)

- **Drive IDs:** root `1d6AoAMf461gdDnhaq98AV0pWUWnsJ9Ba` · `inbox` `1PZxdBhIjFk6N48NN6BgtBqv9boC8z6X0` · `outbox` `1k7cJXA3aV7x0_Fw0cQGfv_yl9vOGP6fn` · `notebook-staging` `1zUrjpoped01cq2KWX8xEC8xbgtfj78BB` · `prompt-cards` `1B_JdgGHQIHJQLNjfcAg8AosNni6aY_Wc`
- **Local state (`0700`, outside git):** `~/.quotamaxx/sessions/<id>.json`, `~/.quotamaxx/sessions/<id>/{outbound,inbound}-tXX*.md`, `~/.quotamaxx/seen_ids.txt`, `~/.quotamaxx/sessions/.bus.lock`.
- **Protocol invariants:**
  1. Static-first, dynamic-last prompt layout (effective within same Gemini Web chat; does **not** yield implicit API KV cache hits across Drive attachments or multi-key failover).
  2. Unified outbound secret scrubbing via `scripts/secret_scrubber.py` (handles bare, quoted, JSON, `export`, JWT, AWS `AKIA`/`ASIA`, Google cookies `__Secure-[13]PSID...`/`SAPISID`/`HSID`/`SSID`/`APISID`; omits generic `cookie`/`sid`).
  3. Copy-ready **`[AGY-OUT <id>-tXX]`** prompt prefix tags `Export to Docs` title in `My Drive` root (use short session IDs so ~50-char title truncation preserves tag).
  4. `create_or_advance_session()` locks `.bus.lock`, writes `pending_upload` atomically *before* Drive upload, and retries in place on `403` (zero orphan files).
  5. `session-pickup --move` locks `.bus.lock`, scans `outbox/` (`--max 200` + overflow warning) and `My Drive [AGY-OUT`, unescapes `\_` → `_` **only outside fenced/inline code**, dedups via `seen_ids.txt`, and auto-moves processed Docs to `outbox/`.
  6. Every Gemini App response ends with `STATUS:` (`IN_PROGRESS|NEEDS_ANTIGRAVITY|COMPLETED`), `NEXT_ACTION:`, `SESSION_REF:`.
  7. **No ambient cron** (`task-512` removed post-audit; pull on demand via `session-pickup --move`). Note: `docs.google.com` OnePick runs in a cross-origin frame redacted by automated browser panes, so manual Drive attach / paste is preferred.

---

## 6. `gemini_mcp_server.py` Runtime Guards & Model-Call Telemetry

- **Shared scrubber:** Imports `scripts/secret_scrubber.py` (zero duplicate regex drift). Hardcoded fallback key remains local by user decision (deferred hardening).
- **24h `402` cooldown cache:** `~/.quotamaxx/key_cooldown.json` (`0600`, keyed by SHA-256 12-char prefix — never plaintext key). Automatically skips depleted `0772686555` (`402`) for `86400s`; never locks out if all keys cool down. Clear manually via `--reset-cooldown`.
- **Pre-flight TPM guard:** Estimates `(len(prompt)+len(sys))//4`; skips `gemma-4-26b-a4b-it` (`16K` TPM cap) above `14,000` est. tokens.
- **SQLite `usageMetadata` ledger:** `~/.quotamaxx/usage_ledger.sqlite` (`0600`, table `usage_events`, `--usage` / `--doctor`). Live relaunch verified (`RELAUNCH_MCP_OK`, `2026-12-30T02:59Z`): `GEMINI_API_KEY` `402` (cached) → `GEMINI_FREE_API_KEY` `gemini-helium` `503` ×2 → `gemini-4-hydrogen` `200` (`46` prompt / `7` cand / `31` thoughts / `84` total tok).
- **Confirmed live model IDs (`models.list`):** Both `models/gemini-helium` and `models/gemini-4-helium` exist, alongside `gemini-4-hydrogen`, `gemini-4-neon`, `gemma-4-26b-a4b-it`, `gemma-4-31b-it`.
- **Official Tier 1 `gemini-api 0.8.0` free-tier verified (`...Bs`):**
  - `antigravity-preview-09-2026` (`model: gemini-4-neon`, `environment: remote` Linux sandbox) → `completed` (`AGY_OK`, `5,484` in / `5` out / `27` thought tok).
  - `gemini-decision-2` (`gemini-api decide`) → `confidence: 0.992`, **`0` output tokens** (`91` in tok).
  - `deep-research-preview-04-2026` (`--background`, `POST /v1beta/interactions`) verified via `--dry-run`.
  - Prefer official `gemini-api 0.8.0` over unofficial cookie-scraping `Luckycat133/gemini-web-mcp` (`v0.25.39`, `7` stars, `AGPL-3.0`) unless consumer-Pro-only features (Gems CRUD, Web Tasks, chat/Notebook management) are explicitly needed on a secondary account.

---

## 7. Google Labs Ephemeral Experiments Registry (`labs-ephemeral`)

| Experiment | Local Footprint | Eviction Command |
| :--- | :--- | :--- |
| **Stitch Loop / Canvas** | `@google/stitch v0.14.2`, `~/.gemini/config/skills/stitch`, `~/.stitch*`, `.stitch.json`, `StitchMCP` | `npm uninstall -g @google/stitch && rm -rf ~/.gemini/config/skills/stitch ~/.stitch.json ~/.stitch ".stitch.json"` + drop `StitchMCP` from `mcp_config.json` |
| **Google Labs CC** (`labs.google.com/cc/home`) | Zero local files (no API/MCP; household agent up to 6 members) | Remove shared Calendar/Gmail filters & Drive shares |
| **Project Genie / Genie 4** (`labs.google/fx/projectgenie`) | Zero local files (prefer free web UI over `~\$6.05/min` `models/genie-4` API) | Stop using URL |
| **Leftover Jules App** | Listed under GitHub `Authorized GitHub Apps` | Click `Revoke` at `github.com/settings/applications` |
