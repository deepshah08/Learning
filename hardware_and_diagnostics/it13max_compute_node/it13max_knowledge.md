# IT13 Max — Deployed Stack and Decision Rationale

> Durable end-state knowledge for the local knowledge, capture, and execution stack.
> Origin: investigation journey at [it13max_investigation.md](./it13max_investigation.md)

---

## Role / Position

IT13 is the homelab compute and intelligence node. It provides explicit document/audio
ingestion, retrieval, bounded OCR and website fetching, review workflows, and isolated
coding execution. The node does not replace the Pi's network authority or the NAS's
storage role. The deployable source and runbooks live in the [private IT13 repository](https://github.com/deepshah08/it13max).

## Architecture

```
                 [Explicit client inputs]
                           |
                           v
                 [Authenticated API]
                           |
                           v
             [SQLite queue, ledger, outbox]
                 |                 |
                 v                 v
            [FTS5 search]      [Single worker]
                                     |
                                     v
                              [Heavy phase gate]
                           /          |          \
                          v           v           v
                    [Paperless] [Browser fetch] [Audio / runner]
                          \           |           /
                           v          v          v
                      [Review and durable events]
```

The execution constraint is one heavy phase at a time. SQLite owns durable queue and
source state; Qdrant stores vectors alongside SQLite FTS5 lexical retrieval. The worker
owns OCR, model inference, browser automation, and coding jobs so resource admission,
container cleanup, and maintenance remain coordinated.

### Component map

| Component | Role | Owner / location | State |
|---|---|---|---|
| Caddy + FastAPI | Authenticated front door, API, and capture UI | IT13 Compose stack | Deployed |
| SQLite WAL + FTS5 | Durable queue, source ledger, review history, and lexical retrieval | IT13 local NVMe | Deployed |
| Qdrant | Vector retrieval | Private local service | Deployed |
| systemd worker | Queue recovery, dispatch, heavy-phase admission, isolated jobs | IT13 host | Deployed |
| Paperless-ngx | Selected-document storage and bounded OCR | Private Compose services; OCR worker window controlled by IT13 | Deployed |
| changedetection + fetch proxy | Watch history and allowlisted HTTP/browser fetch | Private Compose services | Deployed; no real recurring watches configured |
| OpenVINO models | BGE embeddings, Qwen grounded answers, Whisper transcription | Short-lived worker containers | Deployed baseline |
| Coding runner | Bounded Python/Node/browser execution in detached worktrees | Network-disabled containers | Deployed |
| n8n event receiver | Optional downstream event destination | External Pi integration | Unconfigured |

## Mechanics — Normal Operation

1. A client submits explicit input through the authenticated API or documented CLI.
2. The API stores the request and source ledger in SQLite; durable event creation is
   transactional with accepted review state.
3. The single worker claims one heavy phase under the shared admission and resource
   policy. Paperless OCR, browser fetches, inference, and builds do not overlap.
4. Source text is indexed into FTS5 and Qdrant with stable source identity and version.
   Removals require a complete authorized manifest; an interrupted sync cannot erase
   sources.
5. Document/action proposals remain reviewable. Accepted decisions create typed,
   versioned local outbox events; external delivery requires an explicit destination.
6. Maintenance blocks new writers, drains active work, captures a consistent bundle,
   and uses an isolated restore check before recovery actions.

## Why This Design (vs. alternatives)

| Alternative | Why it was rejected or deferred |
|---|---|
| Run independent heavy daemons | 32 GiB shared CPU/Arc memory (Dual-Channel DDR5 4800 MT/s) and measured workload gates require one owner to prevent OCR, inference, browser, and builds from colliding |
| Replace Qwen/BGE or add a specialist immediately | No representative labelled evaluation corpus established a concrete weakness; keep baseline until a predeclared quality gate can be measured |
| Use Spark-X2.5 as default | Q4 ran within the cap but adds an Ollama/llama.cpp runtime and lacks a fair held-out workflow comparison; BF16 official tag exceeded the cap |
| Adopt Jev/Laya from published results | The synthetic benchmark is only a screening signal; Laya's MLX latency does not transfer to Intel and neither is validated on private IT13 data |
| Enable crawlers, real watches, or automatic external actions | Explicit user selections and destinations preserve data scope, review, and side-effect control |
| Treat a local backup as disaster recovery | Goal 6's bundle is local; no approved off-node destination is configured |
| Reuse the general agent repo for deployed source | A dedicated private repo keeps IT13 setup, code, and operational evidence together; Learning remains the MDS knowledge base |

## 2026-09-24 Knowledge and Model Assessment

The owner-review packet contains 30 knowledge questions, including 12 multi-concept
questions, and a separate 51-task workflow packet covering grounded answers,
abstentions, action JSON, coding, and stale evidence. Owner gold labels are not present yet, so these
packets are not a held-out set and no new model has been promoted. IT13 remains on
Qwen2.5-3B INT4/OpenVINO CPU with BGE-small, Qdrant, and SQLite FTS5/RRF. Candidate
screening and routing changes wait until the owner reviews and freezes the labels.

A 12-concept public-safe OKF v0.2 projection was exported from this architecture record
at a pinned Learning revision. The projection is read-only and every concept remains
`draft` / `needs_owner_review`; it has not been indexed into production or an IT13
Qdrant test instance. Learning remains authoritative. Its hash, freshness, link, and
idempotent staging checks are part of the private IT13 evaluation tooling.

Jev and Laya are deferred. No current workflow has a demonstrated costly classification
failure that rules or the selected local model cannot address, no workflow has 100
independently reviewed decisions, and no IT13 sample has been checked against Laya's
short-input contract. Reconsider them only after a concrete workflow gap, a reproduced
baseline miss, at least 100 independent workflow labels with a frozen holdout, and a
separate data-handling decision for any hosted Jev call. Do not install either runtime,
add hooks, or solicit radar labels just to create a pilot.

## Configuration and Guardrails

| Property | Current contract |
|---|---|
| Heavy execution | One controller-owned phase at a time; serialize OCR, ML, browser automation, and builds |
| Normal inference cap | 6 GiB; heavy slice has an 8 GiB aggregate limit |
| Retrieval | BGE-small embeddings + Qdrant cosine collection + SQLite FTS5/RRF |
| Generation | Qwen2.5-3B-Instruct exported to INT4; citation IDs checked against retrieved evidence |
| Document input | Explicit UTF-8 files or authorized Paperless API; no recursive crawler or default NAS mount |
| Website fetch | Allowlisted destinations, bounded response sizes and deadlines, private-address protections |
| User review | Required for obligation candidates; stale source decisions return conflict and require reload |
| External task delivery | Typed durable outbox; n8n URL/token and intended destination remain unconfigured |
| Backup | Local quiescent recovery bundle exists; off-node protection is not configured |
| Model promotion | Requires representative held-out quality, output-contract, latency, memory, and rollback gates |

## Failure Modes and Operational Limits

| Failure | Behavior and operator response |
|---|---|
| Controller or API restart | Durable queue and startup recovery preserve state; inspect status before retrying external side effects |
| Paperless worker interruption | Quarantine Paperless work, preserve staging, explicitly reconcile before another OCR window |
| Partial source sync | Keep existing indexed records until a complete authorized manifest is available |
| Source revision after review | Reject stale decisions; reload current review queue |
| Fetch error, empty/oversized page, or private destination | Fail the fetch without replacing the last successful snapshot |
| Event receiver unavailable | Retain durable events and retry; consumers must deduplicate `event_id` |
| Maintenance cannot drain or restore validation fails | Keep explicit maintenance/recovery state; do not overwrite live state from a test bundle |
| Small or biased evaluation corpus | Do not claim personal-use model accuracy or promote a specialist |

## 2026 Dedicated 24/7 Coding Engine Architecture (64k Context, `q8_0` KV)

> **Architectural Transition**: The legacy capture and administration stack (Paperless-ngx, Changedetection, Caddy, Qdrant) was migrated completely to the **OrigiMagic Aurora A3** (`192.168.1.111`). The **GEEKOM IT13 Max** is now 100% dedicated to large-model coding inference and autonomous agent execution.

```mermaid
flowchart TD
    subgraph Controller ["💻 Developer Controller"]
        Dev["Developer CLI / Antigravity<br/>• OpenSSH ControlMaster (&lt;25ms)"]
    end

    subgraph IT13Max ["🚀 GEEKOM IT13 Max (192.168.1.155)"]
        subgraph SystemD ["SystemD Daemons"]
            LLMEngine["llm-engine.service (:8000)<br/>• Qwen 3.6-35B-A3B-IQ3_M (16.56 GiB)<br/>• 65,536 Context Window (-c 65536 -np 1)<br/>• Quantized KV Cache (-ctk q8_0 -ctv q8_0)<br/>• Flash Attention 2 (-fa on)<br/>• Pinned Cores 0-17 (-t 18)<br/>• Bounded Reasoning (--reasoning-budget 250)"]
            AgentDaemon["unattended-agent.service<br/>• Native Rust Daemon (2.0 MiB RAM)<br/>• Inotify Queue Watcher"]
        end

        subgraph MemoryPool ["32 GB DDR5 Memory Pool"]
            Weights["Static Weights: 16.56 GiB (IQ3_M)"]
            KVCache["64k Dynamic KV Cache: ~5.20 GiB (MLA q8_0)"]
            FreeRAM["OS & Headroom Buffer: ~12.0 GiB (0 Swap Paging)"]
        end

        subgraph ExecutionSandbox ["Ephemeral Execution Sandbox"]
            RAMDisk["/dev/shm/agent_workspace/<br/>• In-Memory Test Runner (tmpfs)<br/>• Zero NVMe NAND Flash Churn"]
        end

        subgraph StorageLayer ["1TB Gen4 NVMe (WPBSN4M8-1TGP)"]
            VerifiedProjects["/home/deepshah08/workspace/projects/<br/>• Final Git Commits Only<br/>• 861 GB Free | 0% Wear | 40°C"]
        end
    end

    Dev -->|"HTTP POST /v1/chat/completions"| LLMEngine
    Dev -->|"Drop task JSON"| AgentDaemon
    AgentDaemon -->|"Query Local Model"| LLMEngine
    AgentDaemon -->|"Build & Test (pytest/cargo)"| RAMDisk
    RAMDisk -->|"Git Commit on 100% Pass"| VerifiedProjects
    Weights -.-> MemoryPool
    KVCache -.-> MemoryPool
    FreeRAM -.-> MemoryPool
```

### Component Specification:

| Service | Binary / Unit Path | Core Configuration | Resource Allocation |
| :--- | :--- | :--- | :--- |
| **LLM Inference Server** | `llama-server` (b13358)<br/>`/etc/systemd/system/llm-engine.service` | `taskset -c 0-17 /home/deepshah08/infra/llm-server/llama-b13358/llama-server -m /home/deepshah08/models/Qwen3.6-35B-A3B-IQ3_M.gguf -c 65536 -ctk q8_0 -ctv q8_0 -np 1 -fa on -t 18 -b 2048 -ub 512 --host 0.0.0.0 --port 8000 --load-mode mlock --reasoning-budget 250` | **~18 GiB Resident RAM**<br/>Leaves 12.0 GiB buffer<br/>`si: 0, so: 0` (0 bytes swap) |
| **Autonomous Agent Daemon** | `unattended-agent-rs`<br/>`/etc/systemd/system/unattended-agent.service` | Native Rust event loop listening to `/home/deepshah08/workspace/tasks/pending/` via kernel `inotify` | **2.0 MiB Resident RAM**<br/>Runs in `/dev/shm` tmpfs |

### Invariant Memory Budget (64k Context Window, `q8_0` KV):

$$\begin{aligned}
\text{Static Model Weights (IQ3\_M)} & : 16.56\text{ GiB} \\
\text{Dynamic 64k MLA KV Cache (q8\_0)} & : \approx 5.20\text{ GiB} \\
\text{Runtime Activation Scratch Buffers} & : \approx 0.80\text{ GiB} \\
\hline
\mathbf{\text{Total Peak LLM Footprint}} & : \mathbf{\approx 22.56\text{ GiB}} \\
\mathbf{\text{Reserved OS / Kernel Buffer}} & : \mathbf{\approx 8.24\text{ GiB to 12.0 GiB}} \\
\hline
\mathbf{\text{Host Total RAM}} & : \mathbf{30.80\text{ GiB (Strictly 0 bytes active swap)}}
\end{aligned}$$

---

### Operational Runbook & Verification Commands

```bash
# 1. Health check the LLM Engine (32k context)
ssh it13max "timeout 5s curl -s http://127.0.0.1:8000/health"
# Expected: {"status":"ok"}

# 2. Check Host Memory & Swap Paging
ssh it13max "free -h && vmstat 1 2"
# Invariant: Available > 8.0 GiB, si = 0, so = 0

# 3. Check Autonomous Agent Daemon Status
ssh it13max "systemctl status unattended-agent.service --no-pager"

# 4. Check NVMe SSD SMART Health & Temperature
ssh it13max "sudo nvme smart-log /dev/nvme0n1"
# Invariant: Available spare = 100%, percentage_used = 0%, temperature <= 50°C

# 5. Dispatch an Autonomous Coding Task to the Rust Daemon
ssh it13max "cat << 'EOF' > /home/deepshah08/workspace/tasks/pending/task_example.json
{
  \"task_id\": \"task_lru_cache_v1\",
  \"prompt\": \"Implement a thread-safe LRU Cache with TTL expiration in Python.\",
  \"target_dir\": \"/home/deepshah08/workspace/projects/lru_cache_v1\"
}
EOF"
```

---

## Host Lifecycle & Hardware Invariants (2026-11-01)

| Parameter | Operational Invariant | Technical Detail |
|---|---|---|
| **System Memory** | 32 GB DDR5 Dual-Channel | 1x 16GB Kingston OEM (Slot 1) + 1x 16GB Aurora A3 module (Slot 2), negotiated at 4800 MT/s. Validated with `memtester 128M 1` and EDAC (`UE=0, CE=0`). Headroom accommodates concurrent vector search and local inference. |
| **Operating System** | Ubuntu Server 26.04.1 LTS | Linux Kernel `7.0.0-38-generic`. Package updates managed via standard APT. |
| **Power LED Behavior** | Headless S0ix Idle Breathing | In Linux 7.0, Meteor Lake enters deep package C10 idle and powers down the display engine (D3cold) when running headless. The GEEKOM Embedded Controller (EC) pulses/flickers the front power LED. This is a benign, expected power-saving indicator and does not signify hardware fault. |

## Agent Factory Environment, MCP Stack & Quality Gates (2026-12-18)

| Component | Location / Endpoint | Purpose & Verified State |
|---|---|---|
| **Agent Factory Runtime** | `/home/deepshah08/workspace/agent_factory_env/` (`.venv`) | Compaction-aware multi-file DAG orchestrator (`run_factory.py`), `KeepaliveMonitor`, scoped `CORE_CODING_TOOLS` (`8` tools incl. `invoke_skill`) + `TaskSpec.extra_tools`, `1800s` request timeout, `PROGRESS.md` resume, `11/11` `pytest` passing |
| **SearXNG Search** | `it13-searxng` Docker (`127.0.0.1:8888`, `256m` cap) | Multi-engine JSON search (`web_search`) with DuckDuckGo HTML fallback |
| **Web / PDF / OCR** | `web_tools.py`, `pdf_tools.py`, `image_tools.py` | `trafilatura` HTML-to-Markdown, mandatory PDF-to-Markdown (`pymupdf` hyperlinks + images), CPU OCR (`rapidocr-onnxruntime` + `opencv-python-headless`) |
| **MCP Servers (`18` tools)** | `mcp_config.json` (`chmod 600`) | `keenable` (`keenable_mcp_bridge.py`), `gemini-architect` (`gemini_mcp_server.py`), `code-rag` (`local_code_rag`, `2,413` `Learning/` symbols indexed) |
| **Synced Skills (`10`)** | `agent_factory_env/skills/*/SKILL.md` | `investigate-first` (with Homelab Anti-Sycophancy Gate), `surgical-patch`, `safe-refactor`, `verify-and-stop`, `systems-optimizer`, `algo-optimizer`, `keenable-cli`, `gemini-architect`, `multi-file-build`, `web-research` |
| **Verification Gates** | `agent_factory/gates.py` (`verify_gates`) | 4 deterministic gates: `gate_1_ast`, `gate_2_anti_churn` (`/volume1`, `/mnt/media-storage`), `gate_3_pytest` (`PYTHONPATH=ws`, `require_tests=True` in `run_factory.py` review), `gate_4_ruff` (`ruff 0.17.7 --select F,E9`) |
| **Closed-Loop Review** | `orchestrator.py` (`run_final_review`, default on) | `30,000`-char per-file review bundle, `gemini_review` (`content`/`focus`), skips redundant fix rounds on transient `503`/`UNAVAILABLE` if gates pass, logs `(student, review, fix)` to `distill_traces.jsonl` (`18` traces) |

### Distillation & Harness Boundary

- **Harness / RAG / Skills (Mutable State & Guardrails):** Keep IPs, ports, drive topologies, kernel quirks, and OS constraints in `Learning/`, `code-rag`, and `skills/` so updates take effect immediately without stale weights. (`code-rag` indexes code symbols; use `rg -n` for Markdown prose.)
- **Offline Weight Distillation (Behavioral Habits):** `Qwen3.6-35B-A3B-IQ3_M.gguf` is frozen at inference time. Curated `gates_after_ok == True` traces in `distill_traces.jsonl` feed offline cloud QLoRA/DPO on BF16/FP16 base weights (then re-quantized to `IQ3_M` GGUF) to reinforce stable habits: anti-sycophancy, pure `--json` CLI output (`allow_nan=False`), SQLite `TEXT` hex storage for unsigned 64-bit hashes, and `ruff` cleanliness.

```bash
# Run Agent Factory tests on it13max
ssh it13max "/home/deepshah08/workspace/agent_factory_env/.venv/bin/pytest -v /home/deepshah08/workspace/agent_factory_env/tests/test_agent_factory_env.py"

# Run a multi-file DAG project with mandatory review gate
ssh it13max "/home/deepshah08/workspace/agent_factory_env/.venv/bin/python /home/deepshah08/workspace/agent_factory_env/run_factory.py --workspace /dev/shm/my_proj --tasks-json /dev/shm/my_proj/tasks.json"
```

---

- **Retired/Purged Models:** `Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf` (`4.4 GiB`) was purged from `/home/deepshah08/models/` on `2026-12-16` (slower at `7.94 t/s` and weaker than `Qwen3.6-35B-A3B-IQ3_M`). All Dec 2026 challengers (`Gemma 4`, `Muse Glimmer 1.5 + DFlash-2`, `Qwen3.6-UD-IQ4_XS-MTP`, `Qwen4-35B-A3B`, `GLM-4.7-Flash`, `Inkling-2-Mini`, `Spark-X2.5/2.6`) are retained on NVMe (`/home/deepshah08/models/`, `161 GiB` total, `>720 GiB` free).

---

## 14. 2026-12-22/23 Multi-Model Arena, DFlash-2 / MTP Speculative Decoding & Profile Switcher

> **Context**: Evaluated **Gemma 4** (`E4B`, `12B`, `26B-A4B`, `31B`), **Muse Glimmer 1.5** (`30B` + `DFlash-2`), **`Qwen3.6-35B-A3B-UD-IQ4_XS-MTP`**, and all existing runner-ups side-by-side on **`llama-b13638`** (`-t 18 -fa on -ctk q8_0 -ctv q8_0`, 64k `mlock` where feasible). Also ran a Wave 2 `agent_factory_env` A/B (`P11`, `P14`, `P16`, `P22`, `P28`) and installed a safe `systemctl` profile switcher (`it13-llm-switch`).

### 14.1 Profile Switcher (`it13-llm-switch`)

Installed at `/usr/local/bin/it13-llm-switch` (source copy `/home/deepshah08/infra/llm-server/it13-llm-switch`), managing systemd drop-ins at `/etc/systemd/system/llm-engine.service.d/10-profile.conf` with automatic health-check rollback:

| Profile | Runtime & Model | Speed (`64k q8_0 KV mlock`) | RSS / Avail | Role |
|---|---|---:|---:|---|
| **`qwen36-mtp`** *(DEFAULT)* | `b13638` + `Qwen3.6-35B-A3B-UD-IQ4_XS-MTP.gguf` (`--spec-type draft-mtp --spec-draft-n-max 3`) | **`17.3–18.5 t/s`** (`144.7s` 4/4 Docker!) | `18.94 GiB` / `11 GiB` | Default 24/7 coding & agent engine |
| **`qwen36-iq3m`** *(ROLLBACK)* | `b13358` + `Qwen3.6-35B-A3B-IQ3_M.gguf` | `12.0–13.3 t/s` (`211.9s` 4/4 Docker) | `18.0 GiB` / `12 GiB` | Proven original production baseline |
| **`glimmer-dflash2`** | `b13638` + `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf` + `dflash-Muse-Glimmer-1.5-30B-Q4_K_M.gguf` (`--spec-draft-n-max 12`) | `7.5–9.9 t/s` code, `~19 t/s` prefill | `18.02 GiB` / `12 GiB` | #1 Raw intelligence / second-opinion judge |
| **`gemma4-26b`** | `b13638` + `gemma-4-26B-A4B-it-UD-Q4_K_XL.gguf` | `10.6–11.1 t/s` | `17.63 GiB` / `12 GiB` | Top MoE backup (watch for MTP fix) |

```bash
it13-llm-switch status            # active profile, /health, RSS, vmstat si/so
it13-llm-switch list              # show all 4 profiles
sudo it13-llm-switch glimmer-dflash2
sudo it13-llm-switch qwen36-mtp   # default fast 24/7 engine
sudo it13-llm-switch qwen36-iq3m  # instant rollback to b13358 baseline
```

### 14.2 Key Verified Engineering Findings

1. **Embedded MTP on MoE (`Qwen3.6-UD-IQ4_XS-MTP`) Breaks the CPU Ceiling:** `nomtp` = `12.19 t/s` → `draft-mtp n=2` = `16.90 t/s` (`81.5%` accept) → **`draft-mtp n=3` = `18.48 t/s` (+51.6%, `73.7%` accept)** → `n=4` = `18.06 t/s`. Upgraded quant precision (`IQ3_M` → `UD-IQ4_XS`), swept **Guarded `4/4` (`22/22`) + `5/5` + `6/6`**, and cut 4-Gate Docker time **`211.91s` → `144.71s`** (`-31.7%`, exit `0` in `0.41s`).
2. **Block-Diffusion Speculative Decoding (`DFlash-2`) Works on CPU UMA:** Generic 1.5B autoregressive draft gave only `+5.8%` on Oct 31, whereas Meta's parallel `DFlash-2` drafter boosted `Muse-Glimmer-1.5-30B` from **`3.26 t/s` → `7.68–9.92 t/s` (`3.04×` peak, `66.8–89.7%` accept, `6.2–11.8` mean burst!)**. Dense 30B **prefill (`19.2 t/s` vs MoE `83–90 t/s`)** remains the multi-turn agent bottleneck.
3. **Wave 2 `agent_factory_env` A/B (`P11`, `P14`, `P16`, `P22`, `P28`):**
   - `P16` (TripDrop 64-bit SQLite + FD leak): `Qwen3.6-IQ3_M` (`69` calls, `55.3m`, 2 reviews) = `3 failed, 6 passed`; **`Glimmer+DFlash-2` (`14` calls, `39.1m`, `--no-review`) = `11/11 passed` (`0.05s`) + `ruff` clean**.
   - `P22` (10GbE Amdahl): `Qwen3.6` = `37/37` (`91.1m`); `Glimmer` = `24/24` + `ruff` clean (at `45m` cap).
   - `P28` (Heavy Scheduler): `Qwen3.6` = `pytest` deadlock + `3` ruff errs (`142.9m`); `Glimmer` = `11/12` (`0.68s`) + `ruff` clean (`:memory:` reports `'memory'` vs `'wal'`).
   - `P11` / `P14`: `Glimmer` hit `45m` cap before writing tests due to `19 t/s` dense prefill across `23` tool schemas.
4. **Gemma 4 Family Status on `b13638`:** `gemma-4-26B-A4B-UD-Q4_K_XL` is the strongest non-Qwen MoE backup (`4/4` Raw coding, `5/5` + `6/6` Guarded triage, `17.63 GiB` RSS @ 64k, `10.9 t/s`). `mtp-gemma-4-26B-A4B-it.gguf` and `mtp-gemma-4-31B-it.gguf` currently crash `b13638` (`GGML_ASSERT(ubatch->embd_state)` in `llama-graph.cpp:231`).
5. **Arena Artifacts:** Full scripts, `bench_*.json`, `*_raw.jsonl`, `*_guarded.jsonl`, and `4gate_*.log` stored at `/home/deepshah08/infra/benchmarks/arena_2026_12/`.

## Current Completion State

- Goals 1–4 and 6 are deployed with acceptance evidence in the execution records.
- Goal 5 is `evaluation_deferred_for_representative_samples`; the system stays on the
  current deterministic/BGE/Qwen baseline.
- R1–R6 and the round-two R2/R6 changes are complete. Independent Astra review is still
  pending; completion reports are not a substitute for that review.
- Real recurring watches, n8n delivery, and off-node backup destination remain
  unconfigured.
- Code, setup, source plans, reports, and live evidence are versioned in private
  [`deepshah08/it13max`](https://github.com/deepshah08/it13max). MDS docs are versioned
  in the public Learning repository.

## Companion Docs

- Investigation and decision history: [it13max_investigation.md](./it13max_investigation.md)
- Implementation and execution evidence: [private IT13 repository](https://github.com/deepshah08/it13max)
- Original architecture diagrams and provisioning record: [architecture blueprint](https://github.com/deepshah08/it13max/blob/main/node-it13-max-architecture-blueprint.md)
- Candidate model decisions: [IT13 model audit](https://github.com/deepshah08/it13max/blob/main/it13-model-audit.md)
- Knowledge/model evaluation packets, scorer, OKF exporter and staging importer: [IT13 evaluation tooling](https://github.com/deepshah08/it13max/tree/main/it13-stack/evaluation)
- Jev/Laya deferral and reconsideration triggers: [decision-layer record](https://github.com/deepshah08/agentic-workflows/blob/main/docs/JEV_LAYA_DECISION_LAYER.md)
