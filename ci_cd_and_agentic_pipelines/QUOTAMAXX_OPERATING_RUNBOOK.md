# Quotamaxx Operating Runbook

> **Companion:** investigation journey at [./quotamaxx_orchestration_investigation.md](./quotamaxx_orchestration_investigation.md)  
> **Companion:** durable architecture at [./quotamaxx_orchestration_knowledge.md](./quotamaxx_orchestration_knowledge.md)  
> **Status:** **Operational, Audited by Neon Medium & Hardened (`2026-12-29`)**. `gemini-architect` (`RELAUNCH_MCP_OK`: `402` cooldown → `helium` `503` → `4-hydrogen` `200`, `84` tok logged), `gemini-api 0.8.0`, `nlm v0.21.5` (`PRO`), `stitch v0.14.2` (PRs `#1–#6`), `Google Integrations` `Import code`, slim manual `AI-Bus/` (`task-512` removed), `GitHub Copilot` PR review, Kaggle, `colab-mcp`, and `agy-quotamaxx-2026` (`\$230` kill switch ARMED on `billing-killswitch-00004-keg`, `projectManager`-only IAM, DLQ=5, Mar 28 dead-man switch) are all live (`37/37` pytest passing).  
> **Scope:** Authoritative runbook connecting all 10 quota/compute pools with Antigravity as Master Controller.

---

## 1. Architecture Overview

```mermaid
flowchart LR
    AGY["Antigravity Master\n(Plan Quota, SSH, Edits)"] --> RT["scripts/quotamaxx_router.py\n(doctor | route | scrub | handoff | notebook-card)"]
    RT --> GARCH["gemini-architect MCP\n(gemini-helium MEDIUM + 3-key failover)"]
    RT --> NLM["notebooklm MCP + nlm v0.21.5\n(Source Gate -> Studio Injection)"]
    RT --> COLAB["colab-mcp v1.0.1\n(Interactive T4/v5e-1)"]
    RT --> KAG["Kaggle CLI / MCP\n(30h T4 x2, 20h TPU, $10/day Proxy)"]
    RT --> BUS["Dual Bus: GitHub (gh/MCP)\n+ Drive AI-Bus/ (gdrive)"]
    BUS --> GAPP["Gemini App\n(Neon High/XHigh + Deep Research)"]
    GARCH --> AIS["AI Studio API\nFree x2 + $90 GDP Credits"]
    AGY -.->|"gcloud (non-AI infra)"| GCP["$300 GCP Credits\n(exp. March 2027)"]
```

---

## 2. Configuration Matrix

| Component | Path / ID | Key Setting |
| :--- | :--- | :--- |
| **Fresh GCP Project** | `agy-quotamaxx-2026` (`Antigravity Quotamaxx`) | Linked to billing account `014627-13C623-ACA23A` (`billingEnabled: true`). Welcome credit: **`\$300.00` (Dec 28, 2026 – Mar 29, 2027)** — post-Nov 16, 2026 terms **exclude AI Studio & Vertex AI**. **GCS strictly capped `<= 5 GB`** (Always Free tier; bulk storage stays on local NAS/Pi 5). |
| **\$230 Kill Switch (`\$290` Budget)** | `billing-killswitch` (Gen2, `us-central1`, `python313`, revision `00004-keg`, **`DRY_RUN=false` ARMED**) | Budget `34d3e062-fa09-44b1-a9a3-352a28385727` (`exclude-all-credits`, `\$290`, project-scoped `924589315364`, Dec 1 2026–Mar 31 2027, `50/80/95/100%` = `\$145/\$232/\$275.50/\$290`) → Pub/Sub `billing-killswitch` → Eventarc (`billing-killswitch-dlq`, `maxDeliveryAttempts: 5`) → SA `billing-killswitch-sa` (**`roles/billing.projectManager` + `roles/browser` on project ONLY** — **`roles/billing.admin` REVOKED** from `014627-13C623-ACA23A` after live `agy-kill-test-261229` returned `billingEnabled: false`). `KILL_THRESHOLD_USD=230.0` catches the `80%` (`\$232`) alert (`\$68` lag buffer), `ALLOWED_PROJECTS={"agy-quotamaxx-2026"}`, poison-message 200-ack guard, structured JSON logs, optional `WEBHOOK_URL`. **Dead-man switch:** Cloud Scheduler `billing-killswitch-deadman-mar28` (`2027-03-28T00:00:00Z`, `costAmount: 999`) fires 1 day before Welcome Credit expiry. |
| **Enabled GCP APIs** | `agy-quotamaxx-2026` | `billingbudgets`, `pubsub`, `cloudfunctions`, `cloudbuild`, `artifactregistry`, `run`, `eventarc`, `cloudbilling`, `storage` (`<=5 GB` rule), `cloudscheduler`, `secretmanager`, `notebook`. |
| **Bonus Free-Tier Project** | `gen-lang-client-0197650684` (`Gemini API`) | Created `2025-02-25` (`billingEnabled: false`, unbilled Free Tier — **3rd independent RPM/RPD pool**, only `generativelanguage.googleapis.com`). Hidden in AI Studio UI until imported via `aistudio.google.com/projects` (or delete later if unused). |
| **GitHub Copilot (PR Review Lane)** | Repo Ruleset (`Automatically request Copilot code review`) + `@github/copilot` CLI | Independent cross-check for Stitch Loop PRs (comment-only; consumes monthly AI Credits + Actions minutes on private repos). Optional `Automations` / `Copilot Fusion` in `Agents` tab. |
| **Gemini App (`Import code` verified)** | `Google Integrations` GitHub App installed on **All repositories** (`+ -> More uploads -> Import code`) | Error `13` fixed; private `deepshah08/portfolio` imports as `ZIP:` snapshot (byte-for-byte verified via `gh`). Note: `Helium (Low)` read only ZIP listing on Turn 1 — use `Neon`/`Carbon` for code reads, and Drive `AI-Bus/` for iterative handoffs. |
| **`AI-Bus/` Persistent Sessions (Slim Manual)** | `scripts/quotamaxx_router.py session-{start,pickup,reply,list,close}` (state: `~/.quotamaxx/sessions/`, `0700`) | Option A post-audit: **no background cron** (`task-512` cancelled) and no OnePick browser automation. `fcntl.flock` (`.bus.lock`), atomic JSON writes (`pending_upload` state survives `gdrive` `403` with zero orphan files), outbox cap `200` (overflow warning), code-span-aware `\_` → `_` unescape, dedup via `~/.quotamaxx/seen_ids.txt`. Pull on demand via `session-pickup --move`. |
| **MCP Config** | `~/.gemini/config/mcp_config.json` | Servers: `gemini-architect`, `notebooklm`, `colab-mcp`, `kaggle`, `github-mcp-server`, `keenable`, `StitchMCP`, `rea` |
| **MCP Backup** | `~/.gemini/config/mcp_config.json.bak.quotamaxx` | Pre-wiring rollback snapshot |
| **`gemini-architect`** | `~/.gemini/config/tools/gemini_mcp_server.py` | Default `gemini-helium` (`thinkingLevel: "MEDIUM"`), ladder **`gemini-helium -> gemini-4-hydrogen -> gemma-4-26b-a4b-it`**, agent `antigravity-preview-09-2026`, failover `GEMINI_API_KEY -> GEMINI_FREE_API_KEY -> GEMINI_FREE_API_KEY_2`, **shared `scripts/secret_scrubber.py`**, **24h `402` cooldown** (`~/.quotamaxx/key_cooldown.json`, `--reset-cooldown`), **`14K` TPM guard** before `gemma-4-26b-a4b-it`, **SQLite `usageMetadata` ledger** (`~/.quotamaxx/usage_ledger.sqlite`, `--usage`). Both `models/gemini-helium` and `models/gemini-4-helium` verified live via `models.list`. |
| **AI Studio Projects** | `antigravity` (`gen-lang-client-0772686555`, `...bk6w`) · `youtube knowledge graph` (`gen-lang-client-0773052177`, `...W9Bs`) · `mac air temp trial` (`gen-lang-client-0265935749`, `...17LU`) | `antigravity`: Tier 1 Prepay (`\$0.00`, `\$90` eligible GDP credits blocked until min top-up). Free-tier caps **per project** (browser-reported): **`gemini-helium` `5 RPM / 250K TPM / 20 RPD`**, **`gemini-4-hydrogen` `5/250K/20`**, **`gemma-4-26b-a4b-it` `30/16K/14.4K`**, `Neon`/`Carbon` `0/0/0`. *(2 active free projects = `40` Helium RPD; `60` if `0197650684` is imported. Legacy `gemini-3.5-flash-lite` also allows `15/250K/500`.)* |
| **NotebookLM** | `/Users/deep/.local/bin/{nlm,notebooklm-mcp}` | `notebooklm-mcp-cli v0.21.5`, `55` MCP tools, `--storage protected` (macOS Keychain) |
| **Colab MCP** | `/Users/deep/.local/bin/colab-mcp` | `colab-mcp v1.0.1` (`open_colab_browser_connection`; requires client `notifications/tools/list_changed`) |
| **Drive `AI-Bus/`** | Root `1d6AoAMf461gdDnhaq98AV0pWUWnsJ9Ba` | `inbox`: `1PZxdBhIjFk6N48NN6BgtBqv9boC8z6X0` · `outbox`: `1k7cJXA3aV7x0_Fw0cQGfv_yl9vOGP6fn` · `notebook-staging`: `1zUrjpoped01cq2KWX8xEC8xbgtfj78BB` · `prompt-cards`: `1B_JdgGHQIHJQLNjfcAg8AosNni6aY_Wc` |
| **Router, Scrubber & Activator** | `scripts/quotamaxx_router.py` · `scripts/secret_scrubber.py` · `scripts/quotamaxx_activate.sh` | Stdlib-only CLI + Rule 0 privacy/word-boundary router + unified scrubber + silent activation wizard |
| **Skill** | `agentic-workflows/skills/quotamaxx/SKILL.md` | Symlinked to `~/.gemini/config/skills/quotamaxx` |

---

## 3. One-Time Activation (When Back at Keyboard)

```bash
# 1. Fully quit Google Chrome first, then run:
bash "/Users/deep/Desktop/DATA ORG/scripts/quotamaxx_activate.sh"
# 2. Relaunch Antigravity Desktop once so notebooklm (55 tools), colab-mcp, and gemini-architect reload.
```

---

## 4. Live Health-Check & Verification Commands

```bash
# Full offline/online health report (zero secrets printed)
python3 scripts/quotamaxx_router.py doctor --online

# MCP server metadata, cooldown & SQLite usage check
python3 ~/.gemini/config/tools/gemini_mcp_server.py --doctor
python3 ~/.gemini/config/tools/gemini_mcp_server.py --usage
# Clear 24h 402 key cooldown after funding prepay on 0772686555
python3 ~/.gemini/config/tools/gemini_mcp_server.py --reset-cooldown

# Official Tier 1 gemini-api 0.8.0 (zero cookies; verified live on free-tier key)
printf "evidence text" | gemini-api decide "Yes/no question?" -m gemini-decision-2 --stdin
gemini-api agent run "<task>" --agent antigravity-preview-09-2026 --body '{"environment":"remote"}' --stream=false

# Route a task deterministically
python3 scripts/quotamaxx_router.py route "Build mind map and video explainer for Raft consensus"

# Secret-scan before outbound handoff
python3 scripts/quotamaxx_router.py scrub --check path/to/brief.md

# Unit tests (fully mocked, zero live network flakiness)
pytest scripts/test_quotamaxx.py -v
```

---

## 5. Known Failure Modes & Recovery / Rollback

| Failure | Cause | Fix / Rollback |
| :--- | :--- | :--- |
| `HTTP 402` on `GEMINI_API_KEY` | Prepay balance `$0.00` on `My Billing Account` (`014627-13C623-ACA23A`) | Add `GEMINI_FREE_API_KEY` (`...W9Bs`) via `quotamaxx_activate.sh`, or buy minimum prepay top-up (Auto-reload: Off) to unlock `$90` eligible credits |
| `HTTP 400` mentioning `thinkingBudget` | Legacy knob sent to `gemini-helium` / `gemini-4-*` | Handled automatically in `gemini_mcp_server.py` (uses `thinkingLevel` + strips knob on retry) |
| `gdrive` `403 RATE_LIMIT_EXCEEDED` | Shared Antigravity Drive plugin OAuth pool (`project_number:282635748054`) congestion | Retry or switch Gemini App handoffs to GitHub Connector (`deepshah08`) / install Google Drive for Desktop |
| `colab-mcp` only shows 1 tool | Client doesn't emit `notifications/tools/list_changed` refresh | Use VS Code `Google.colab` extension or Kaggle `T4 x2` (`scripts/kaggle_offload.py`) |
| `nlm` cookie expiry / RPC change | Undocumented internal web RPC | Re-run `nlm login --storage protected` or `uv tool upgrade notebooklm-mcp-cli` |
| **Full MCP rollback** | Revert today's MCP edits | `cp ~/.gemini/config/mcp_config.json.bak.quotamaxx ~/.gemini/config/mcp_config.json` and relaunch Antigravity |

---

## 6. Google Labs Ephemeral Experiments Registry (`labs-ephemeral` — Evict Like Jules)

> Treat all Google Labs tools as **opportunistic accelerators** (never hard dependencies). When any experiment sunsets, follow its 1-line eviction command.

| Experiment | Surface / Integration | Status | Best Use | 1-Command Eviction |
| :--- | :--- | :--- | :--- | :--- |
| **Stitch Loop** (`stitch.google.com/loop`) | `@google/stitch v0.14.2` (`loop` enabled), workspace `04e253e3-f5fb-48ce-add1-877a88399f96` (`deepshah08/portfolio`) bound in `.stitch.json`, skill at `~/.gemini/config/skills/stitch` | **Authenticated (`humananimal.ds@gmail.com`)**; `7` loops (`1` custom + `6` templates), `34` insights (`9` P1 / `19` P2 / `6` P3), `50` solutions, `22` workspace skills | **Quota containment rule:** Stitch Loop detects & builds PRs inside its own 24/7 sandbox (`► Start` via UI/browser subagent); **Antigravity only reviews diffs/CI for slippages & merges** — don't spend Antigravity quota re-implementing Stitch fixes! | `npm uninstall -g @google/stitch && rm -rf ~/.gemini/config/skills/stitch ~/.stitch.json ~/.stitch "/Users/deep/Desktop/DATA ORG/.stitch.json"` |
| **Stitch Canvas** (`stitch.google.com`) | Same `@google/stitch` CLI (`canvas: true`, shares OAuth & `STITCH_API_KEY`) + **`StitchMCP`** (`https://stitch.googleapis.com/mcp`, `21` tools) | **Authenticated (OAuth + existing MCP key)** | UI mockups, design systems (`DESIGN.md`), screen variants, frontend scaffolding | Same as above + remove `StitchMCP` from `~/.gemini/config/mcp_config.json` |
| **Google Labs CC** (`labs.google.com/cc/home`) | Web/Gmail/Calendar/Drive household agent (**no public API/MCP**) | Experimental (up to 6 family members) | Family day-ahead brief, meal plans, drive times, form filling (share only specific threads/calendars/Drive docs) | Remove CC's shared calendar/Gmail filters & Drive shares |
| **Project Genie / Genie 4** (`labs.google/fx/projectgenie` + `models/genie-4`) | Labs web UI (play/explore) + paid Gemini API (`~\$6.05/min`, `120s` max, `genie-4-live-world` skill) | Experimental (single-player stream) | Fun world prototyping / screen-shared sessions w/ Pranali via Meet/Discord (prefer free Labs web UI over `\$6/min` API) | Stop using URL; no local files installed |

---

## 7. Deferred Phase 2 Cleanup
- Evict/archive unused repos and legacy experiments (e.g., `cruxdag`) *after* the Antigravity ↔ NotebookLM ↔ Gemini App learning loop is validated end-to-end.
