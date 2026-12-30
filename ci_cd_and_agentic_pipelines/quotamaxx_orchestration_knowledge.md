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
        GCP["GCP agy-quotamaxx-2026\n$300 Credit (exp. Mar 29, 2027)\n$290 Kill Switch ARMED"]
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
| **10. GCP `agy-quotamaxx-2026`** | **`\$300.00`** Welcome Credit (`2026-12-28` – `2027-03-29`) | Cloud Run, Cloud Build, Cloud Scheduler, Pub/Sub, BigQuery, Secret Manager, `notebook.googleapis.com` | **Post-Nov 16, 2026 terms exclude AI Studio & Vertex AI.** **GCS capped `<= 5 GB`.** Armed `\$290` gross-spend kill switch |

---

## 3. Interaction & Token-Efficiency Tiers

1. **Tier 1 (`~50–500` tok/action, default):** CLIs, APIs, MCPs (`run_command`, `quotamaxx_router.py`, `nlm`, `stitch`, `gh`, `gcloud`, `gemini-api`, `kaggle`, `gdrive`/`gdocs`, multiplexed SSH).
2. **Tier 2 (`~500–2k` tok/action, disclaimer required):** `browser` subagent via Chrome DevTools DOM snapshots — only when no CLI/API endpoint exists (e.g., Stitch Loop `► Start`, AI Studio rate limits).
3. **Tier 3 (`~1.5k–10k+` tok/step, last resort):** Screenshots / native GUI — final visual check only after 3 code-level passes.

---

## 4. Armed `\$290` GCP Kill Switch IAM Contract

- **Budget:** `billingAccounts/014627-13C623-ACA23A/budgets/34d3e062-fa09-44b1-a9a3-352a28385727` (`290 USD`, **`EXCLUDE_ALL_CREDITS`**, `2026-12-01` → `2027-03-31`, `50/80/95/100%` `CURRENT_SPEND`, topic `projects/agy-quotamaxx-2026/topics/billing-killswitch`).
- **Function:** `billing-killswitch` (Gen2, `us-central1`, `python313`, revision `billing-killswitch-00003-vb8`, **`DRY_RUN=false`**), decorated with `@functions_framework.cloud_event`.
- **Service Account:** `billing-killswitch-sa@agy-quotamaxx-2026.iam.gserviceaccount.com`
  - `roles/browser` on `agy-quotamaxx-2026` (`resourcemanager.projects.get` for `getBillingInfo`)
  - `roles/billing.projectManager` on `agy-quotamaxx-2026` (`deleteBillingAssignment`)
  - `roles/billing.admin` on `014627-13C623-ACA23A` (`billing.resourceAssociations.delete`)
  - `roles/run.invoker` on Cloud Run service `billing-killswitch`
  - `roles/iam.serviceAccountTokenCreator` granted to `service-924589315364@gcp-sa-pubsub.iam.gserviceaccount.com` on `billing-killswitch-sa`

---

## 5. `AI-Bus/` Persistent Multi-Turn Session Contract

- **Drive IDs:** root `1d6AoAMf461gdDnhaq98AV0pWUWnsJ9Ba` · `inbox` `1PZxdBhIjFk6N48NN6BgtBqv9boC8z6X0` · `outbox` `1k7cJXA3aV7x0_Fw0cQGfv_yl9vOGP6fn` · `notebook-staging` `1zUrjpoped01cq2KWX8xEC8xbgtfj78BB` · `prompt-cards` `1B_JdgGHQIHJQLNjfcAg8AosNni6aY_Wc`
- **Local state (`0700`, outside git):** `~/.quotamaxx/sessions/<id>.json`, `~/.quotamaxx/sessions/<id>/{outbound,inbound}-tXX*.md`, `~/.quotamaxx/seen_ids.txt`.
- **Protocol invariants:**
  1. Static-first, dynamic-last prompt layout (rules → schema → sorted context → dynamic goal/timestamp).
  2. Automatic secret scrubbing (`scrub_secrets`) before every outbound write/upload.
  3. Copy-ready **`[AGY-OUT <id>-tXX]`** prompt prefix tags `Export to Docs` title in `My Drive` root.
  4. `session-pickup --move` scans both `outbox/` and `My Drive` `[AGY-OUT`, unescapes `\_` → `_`, dedups via `seen_ids.txt`, and auto-moves processed Docs to `outbox/`.
  5. Every Gemini App response ends with `STATUS:` (`IN_PROGRESS|NEEDS_ANTIGRAVITY|COMPLETED`), `NEXT_ACTION:`, `SESSION_REF:`.
  6. Ambient cron **`task-512`** (`0 */2 * * *`, 12 checks/day, jittered).

---

## 6. Google Labs Ephemeral Experiments Registry (`labs-ephemeral`)

| Experiment | Local Footprint | Eviction Command |
| :--- | :--- | :--- |
| **Stitch Loop / Canvas** | `@google/stitch v0.14.2`, `~/.gemini/config/skills/stitch`, `~/.stitch*`, `.stitch.json`, `StitchMCP` | `npm uninstall -g @google/stitch && rm -rf ~/.gemini/config/skills/stitch ~/.stitch.json ~/.stitch ".stitch.json"` + drop `StitchMCP` from `mcp_config.json` |
| **Google Labs CC** (`labs.google.com/cc/home`) | Zero local files (no API/MCP; household agent up to 6 members) | Remove shared Calendar/Gmail filters & Drive shares |
| **Project Genie / Genie 4** (`labs.google/fx/projectgenie`) | Zero local files (prefer free web UI over `~\$6.05/min` `models/genie-4` API) | Stop using URL |
| **Leftover Jules App** | Listed under GitHub `Authorized GitHub Apps` | Click `Revoke` at `github.com/settings/applications` |
