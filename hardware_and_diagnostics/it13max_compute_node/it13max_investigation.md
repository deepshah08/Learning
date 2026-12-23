# IT13 Max Investigation: From architecture plan to versioned deployment

**Status:** Goals 1–6 deployed; R1–R6 and round-two R2/R6 repairs complete; independent Astra review pending.

**Implementation source:** [private `deepshah08/it13max` repository](https://github.com/deepshah08/it13max)

**Companion:** durable system knowledge at [it13max_knowledge.md](./it13max_knowledge.md)

---

## 1. Trigger

The original IT13 Max design described a local knowledge engine, coding workshop,
voice capture, document administration, and reliability tools. The implementation
workspace later accumulated a six-goal plan, a working stack, live execution evidence,
and two remediation review rounds, but remained an untracked Git directory with no
remote. Several recent Codex sessions added model and classifier decisions that also
needed to be tied back to the deployed system.

The original topology and provisioning diagrams remain in the [architecture blueprint](https://github.com/deepshah08/it13max/blob/main/node-it13-max-architecture-blueprint.md)
inside the code repository. They were kept as the source diagrams rather than redrawn.

## 2. Investigation Path

| # | Hypothesis / approach | What the session evidence showed | Outcome |
|---|---|---|---|
| 1 | Continue executing the original six-goal plan | `it13-execution/progress.json` records Goals 1–4 and 6 deployed; Goal 5 explicitly deferred pending representative labels | All implementation goals are complete; preserve the evaluation deferral |
| 2 | Treat the first R1–R6 fixes as final | Astra's 2026-09-20 review found R2 legacy reconciliation and R6 maintenance/restore gaps, despite 42 passing tests and matching inspected hashes | Reopen R2/R6; preserve prior reports and repair evidence |
| 3 | Close remediation after local repairs | Round-two reports record live reconciliation of 17 indexed sources, 17 completion proofs, zero unproven sources, and isolated restore evidence for 59 Qdrant points | Mark code repairs complete; keep independent Astra review pending |
| 4 | Promote a specialist classifier / reranker now | The stack had 13 indexed records and 8 Paperless sources at Goal 5; there was no 30-item independent evaluation set or demonstrated failure requiring a specialist | Keep deterministic extraction, BGE, and Qwen baseline; defer specialist deployment |
| 5 | Replace Qwen with Spark-X2.5 | Spark Q4 was viable in an isolated benchmark, but requires a second runtime and lacked a fair workflow A/B test; the BF16 registry tag exceeded the worker memory cap | Keep Spark as a later specialist candidate, not production default |
| 6 | Adopt Jev or Laya based on published speed/accuracy claims | The linked synthetic benchmark favored Jev 92.9% to Laya 65.3%; Laya's short-query timing used Apple MLX, not IT13 Intel Arc/NPU. IT13 has no labelled corpus to establish transfer | A replay-only public tech-radar pilot is documented separately; do not route private data or change production |
| 7 | Push the workspace into a broad agent repository | The implementation is a distinct deployed system; `Learning` is the existing MDS knowledge base and `agentic-workflows` owns the public-data classifier plan | Create a separate private `it13max` source repository and cross-link the three responsibilities |

## 3. Root Causes and Fixes

| # | Component / review | Root cause | Fix and evidence |
|---|---|---|---|
| 1 | R2 legacy Paperless reconciliation | Previously indexed records could lack a durable proposal-completion proof and be mistaken for unchanged records | Round two adds idempotent completion markers, including valid zero-proposal outcomes; live proof covers all 17 legacy indexed sources |
| 2 | R6 maintenance and restore | The original backup path could stop active jobs, restart services unconditionally, and validate restore through weak count-based evidence | Round two adds a persistent maintenance barrier, drained bundle capture, isolated bounded restore, semantic hashes, and cleanup verification |
| 3 | Goal 5 specialist evaluation | Personal representative labels were unavailable; small inventory counts could not support a credible accuracy or retrieval claim | Defer model/image/route changes until 30 independently labelled documents or reviewed queries exist |
| 4 | Version control | The source directory had only an empty local Git repository, no commit, and no GitHub remote | Add repository overview and ignores, then commit the complete source, plans, result reports, and evidence to private GitHub repo |

## 4. Key Architecture

IT13 runs one shared control and inference foundation. The master execution plan and
result files carry implementation decisions and measured acceptance evidence; this
investigation records the path and rejected alternatives. See the [knowledge companion](./it13max_knowledge.md)
for current component boundaries and rationale.

## 5. Session and Review Record

| Session / record | Durable result |
|---|---|
| Design IT13 Max homelab node | Architecture, one-heavy-phase constraint, and six-goal implementation plan |
| Complete next Terra execution goal | Sequential goal completion and R1–R6 remediation; second review exposed the R2/R6 gaps |
| Assess Spark-X2.5 suitability | [`it13-model-audit.md`](./it13-model-audit.md); Qwen remains baseline and candidate promotion requires local evaluation |
| Evaluate Jev or Laya integration | [`JEV_LAYA_DECISION_LAYER.md`](https://github.com/deepshah08/agentic-workflows/blob/main/docs/JEV_LAYA_DECISION_LAYER.md); public tech-radar replay first |
| Sync session state to GitHub | This version-control consolidation and paired MDS update |

## 6. Verification Evidence

- The execution record reports Goals 1–6 complete; Goal 5's outcome is
  `evaluation_deferred_for_representative_samples`.
- The remediation record reports R1–R6 complete and round two
  `completed_pending_independent_astra_review`.
- The second-round handoff reports full local suite **53 passed, 1 warning**, live R2
  proof for 17/17 indexed sources, and a drained isolated restore with 13 control
  semantic hashes, PostgreSQL semantic hash, 59 Qdrant points, and verified cleanup.
- This documentation and GitHub publication pass did not rerun tests or deployments.

## 7. Version-Control Record

| Commit | Description |
|---|---|
| `334fca7` | `chore(it13): version implementation and execution state` — initial source, setup, plans, reports, and evidence commit |

The code repository is private because its operational instructions include home-network
and host configuration. `.env`, private CA material, virtual environments, generated
reports, and bytecode are excluded. The paired MDS files are in the Learning repository.

## 8. Key Learnings

1. A passing regression suite is not independent sign-off: Astra found material R2/R6
   gaps after the first 42-test pass, so preserve adversarial findings and retest the
   exact repaired state.
2. Small local inventory cannot validate personal-use model quality: 13 indexed records
   and 8 Paperless sources were below the predeclared sample gate.
3. Benchmark transfer requires matching hardware and workload: Apple MLX timings do not
   establish Intel Arc or NPU performance.
4. A deployed working tree is not a persistent source of truth: code, setup, plans,
   evidence, and docs need named remotes and commits.

## 10. 2026 Dedicated Coding Host Transformation & Model Fleet Evaluation

> **Context**: In late 2026, the legacy document administration and capture stack (Paperless-ngx, Changedetection, Caddy, Qdrant) was migrated completely to the **OrigiMagic Aurora A3** (`192.168.1.111`), liberating the **GEEKOM IT13 Max** to become a dedicated 24/7 autonomous coding engine.

### 10.1 The Fleet Benchmark Battery (28 GB RAM Inference Envelope)

We benchmarked candidate coding models across 2024, 2025, and 2026 architectures using `llama-bench` and live inference on the Intel Core Ultra 9 185H (16C/22T, dual-channel DDR5-4800 MT/s RAM, 30.8 GiB usable):

| Model | Arch & Year | Size | Active Params / Token | Prompt Speed (`pp512`) | Generation Speed (`tg128`) | RAM Footprint (8k Ctx) | Swap Paging |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Qwen 3.6-35B-A3B`** | **2026 MoE** | **16.56 GiB** | **~3.0B** | **82.60 t/s** | **12.20 t/s** | **~19.8 GiB** | **0 bytes** |
| **`DeepSeek-Coder-V2-Lite`** | 2024 MoE | 9.65 GiB | 2.4B | 97.90 t/s | 22.63 t/s | ~12.0 GiB | 0 bytes |
| **`Spark-X2.6-4B`** | 2025 Hybrid | 2.44 GiB | 4.1B | 77.22 t/s | 12.79 t/s | ~2.8 GiB | 0 bytes |
| **`Qwen 2.5-Coder-7B`** | 2025 Dense | 4.36 GiB | 7.6B | 42.09 t/s | 7.94 t/s | ~4.7 GiB | 0 bytes |
| **`Qwen 2.5-Coder-32B`** | 2025 Dense | 18.49 GiB | 32.5B | 9.68 t/s | 6.20 t/s | ~23.5 GiB | 0 bytes |
| **`Qwen 3.8 Flash Coder`** | 2026 Dense/MoE | 26.44 GiB | ~14B+ | 30.50 t/s | 6.00 t/s | ~27.5 GiB | 0 bytes (at limit) |

**Key Findings:**
1. **The MoE Efficiency Leap:** `Qwen 3.6-35B-A3B` provides 35.5B parameters of world knowledge and coding capability while activating only ~3.0B parameters per token. This breaks the CPU memory wall, delivering **12.2 tokens/sec** vs **6.2 tokens/sec** on the older 32B dense model.
2. **2024 Architecture Deprecation:** `DeepSeek-Coder-V2-Lite` achieved high speed (22.6 t/s) but repeatedly failed modern microservice synthesis (Gate 1) by hallucinating unprovided SQL schemas and deprecated Redis dependencies, whereas `Qwen 3.6` natively planned architecture in `<think>` and generated 100% valid AST code.

---

### 10.2 Deployment Engine Evaluation: `llama.cpp` vs. `Strata`

* **The Strata Hypothesis:** Community claims cited a "2× to 5× speedup" using `Strata` for large MoE models by caching active experts.
* **The Refutation:** Strata's acceleration applies strictly to **consumer NVIDIA GPUs with discrete GDDR6 VRAM over PCIe**, keeping hot experts in VRAM and cold experts in host RAM. On the GEEKOM IT13 Max, the Intel Core Ultra 9 185H uses **Unified Memory Architecture (UMA)** where CPU and iGPU share the same physical DDR5 bus. There is no PCIe boundary to cache across, rendering Strata's memory layering useless. `llama.cpp` AVX2/VNNI assembly remains the fastest, lowest-friction, and most reliable engine.

---

### 10.3 Silicon Offloading: CPU vs. Arc iGPU on UMA

* **The Hypothesis:** Offloading layers to the Intel Arc Xe-LPG iGPU would distribute compute and boost speed.
* **The Refutation:** Pinned CPU threads (`-t 18`) already saturate >90% of available DDR5 memory bus bandwidth (~55 GB/s). Engaging the integrated GPU creates memory bus controller arbitration contention between CPU cores and Xe-cores, while adding driver dispatch latency and increasing SoC package thermal power. Pinned CPU AVX2/VNNI (`-t 18`) is the fastest, lowest-latency path.

---

### 10.4 Speculative Decoding on CPU Memory Wall

* **The Test:** Paired `Qwen 2.5-Coder-32B` (target) with `Qwen 2.5-Coder-1.5B` (draft).
* **The Finding:** Speed only increased by **+5.8%** (2.57 t/s $\to$ 2.72 t/s). Speculative decoding on CPU requires drafting threads to share the same dual-channel DDR5 bus bandwidth as the target model. MoE architectural sparsity breaks the memory wall; speculative decoding on CPU does not.

---

### 10.5 Quantization Mechanics & The 4-Gate Showdown (`IQ3_M` vs. `Q4_K_M`)

We tested both quantizations of `Qwen 3.6-35B-A3B` against our production 4-Gate Microservice Suite (FastAPI lifespan, SQLite WAL, background consumer worker, non-root Docker container, concurrency load, and `SIGTERM` graceful drain) with a **32,768-token (32k) context window**:

| Metric / Gate | `IQ3_M` (Baseline) | `Q4_K_M` (Challenger) | Ground-Truth Finding |
| :--- | :---: | :---: | :--- |
| **Model Weight Size** | **16.56 GiB** | **20.61 GiB** | `IQ3_M` is **4.05 GiB lighter** |
| **Host Resident RAM (32k Ctx)** | **17.5 GiB** (12.0 GiB buffer) | **22.0 GiB** (7.8 GiB buffer) | `IQ3_M` preserves **+4.2 GiB more headroom** |
| **Active Swap Thrashing** | **0 bytes** (`si: 0, so: 0`) | **0 bytes** (`si: 0, so: 0`) | **Tie:** Both achieve zero swap churn |
| **Prompt Ingestion Speed** | **79.90 t/s** (12.52 ms/tok) | **80.60 t/s** (12.41 ms/tok) | **Tie:** Prompt processing speed is identical |
| **Server Generation Eval Speed**| **11.84 tokens/sec** | **11.40 tokens/sec** | `IQ3_M` is **~4% faster** on the CPU |
| **Client Streaming Decode Speed**| **11.11 tokens/sec** | **9.54 tokens/sec** | `IQ3_M` is **~16% faster** in sustained streaming |
| **Gate 1: Multi-File AST & Syntax**| ✅ **PASSED** (100% valid) | ✅ **PASSED** (100% valid) | **Tie:** Both generate valid, parseable ASTs |
| **Gate 2: Docker Build & Non-Root**| ✅ **PASSED** (5.1s build) | ✅ **PASSED** (5.2s build) | **Tie:** Both enforce `appuser:10001` standards |
| **Gate 3: Concurrency & SQLite WAL**| ❌ Failed (Interface omission) | ⚠️ Partial (3/30 locks, worker stall) | **Nuanced Trade-off** (See below) |
| **Gate 4: Graceful Drain (SIGTERM)**| *Skipped* (G3 early exit) | ✅ **PASSED** (Exit code 0 in 1.22s) | **`Q4_K_M`:** Clean in-flight signal trap |

**Quantization Decisions:**
1. **Pareto Optimal Efficiency:** `IQ3_M` (~3.3 bits/weight) leverages an importance matrix (`imatrix`) that preserves router gate vectors and attention projections at 5–6 bits while compressing redundant MoE expert weights to 3 bits.
2. **Quality vs. Speed Reality:** The additional bit precision in `Q4_K_M` did not eliminate logic bugs, but reduced sustained streaming throughput from **11.11 t/s to 9.54 t/s**.
3. **Headroom Safety:** `IQ3_M` leaves **12.0 GiB of free RAM**, providing a bulletproof OS floor and enabling future context expansion to 48k tokens. `IQ3_M` was permanently ratified as SSOT and `Q4_K_M` was purged from NVMe.

---

### 10.6 NVMe Controller Health & TBW Wear Audit

Direct SMART telemetry (`nvme smart-log /dev/nvme0n1`) on the internal 1TB Gen4 SSD (`WPBSN4M8-1TGP`):
* **Temperature:** 40 °C (Optimal, zero thermal throttling).
* **Available Spare:** 100% (Threshold: 1%).
* **Percentage Used:** 0% (Virtually brand-new NAND).
* **Lifetime Data Written:** 1.22 TB (Out of 600 TBW warranty rating $\implies \mathbf{99.8\%}$ lifespan remaining).
* **Zero NVMe Wear Architecture:** Pinned RAM floor prevents memory swap thrashing (`si: 0, so: 0`). The autonomous agent runs all ephemeral compilation, test databases, and Docker builds in **RAM tmpfs (`/dev/shm`)**, protecting physical NAND flash from write churn.


---

## 10. 2026-10-27 Hardware & Kernel 7.0 Upgrade Investigation

### 10.1 Trigger & Context

During a homelab-wide maintenance cycle, two major changes were applied to Node 3:
1. **OS Upgrade**: Upgraded from Ubuntu Server 24.04 (Kernel 6.8) to Ubuntu Server 26.04.1 LTS (Kernel `7.0.0-38-generic`).
2. **Memory Upgrade**: Evaluated memory placement across nodes and upgraded IT13 Max from 16 GB to **32 GB DDR5 Dual-Channel** (1x 16GB Kingston OEM + 1x 16GB Aurora A3 SODIMM module).

Following the reboot into Kernel 7.0, the user observed that the front power LED was rapidly flickering/pulsing instead of remaining solid blue, raising concerns of hardware failure or loose power.

### 10.2 RAM Allocation Trade-Off Analysis

| Host | CPU & Role | Memory Decision | Rationale |
|---|---|---|---|
| **GEEKOM IT13 Max** (`.155`) | Intel Core Ultra 9 185H (16C/22T), Arc iGPU + NPU | **32 GB DDR5** (Dual-Channel) | Primary compute node running Qdrant vector DB, Paperless OCR, FastAPI gateway, and local LLM/embedding inference. Memory bandwidth and capacity bottlenecked here. |
| **OrigiMagic Aurora A3** | AMD Ryzen 7 8745HS (8C/16T), Radeon 780M | **16 GB DDR5** (Single SODIMM) | Secondary compute / worker node; 16 GB is sufficient for headless worker workloads; can accept another 16GB module later. |
| **UGREEN DXP2800** (`.80`) | Intel N100 (4C/4T) | **8 GB DDR5** (Single SODIMM) | Storage appliance; normal workload sits at ~63% (5.0 GB used). Adding RAM does not solve single-spindle mechanical HDD seek contention. |

### 10.3 Power LED Flickering Investigation

| # | Hypothesis | Test & Evidence | Outcome |
|---|---|---|---|
| 1 | DC barrel jack loose or power supply ripple | Voltage steady, zero ACPI power drop events in `dmesg`, continuous system uptime maintained. | Refuted |
| 2 | RAM mismatch or memory bus instability | `memtester 128M 1` passed all 19 patterns; EDAC reported `HardwareCorrupted: 0 kB`, `UE=0, CE=0`. | Refuted |
| 3 | Linux 7.0 / Meteor Lake Modern Standby (S0ix / C10) | Rolled back to Kernel 6.8 via `grub-reboot 1` → LED immediately turned 100% solid. Rebooted back to Kernel 7.0 → LED resumed flickering during idle. | Confirmed |

### 10.4 Root Cause & Mechanism

In Linux Kernel 7.0, Meteor Lake power management enters deep package C10 idle and turns off display engine clocks (D3cold) when running headless. The GEEKOM Embedded Controller (EC) interprets this deep modern standby state as S0ix low-power sleep, pulsing the power LED to indicate power-saving mode.

```text
┌────────────────────────────────────────────────────────────────────────┐
│               METEOR LAKE HEADLESS IDLE LED SIGNALING                  │
├────────────────────┬───────────────────────────────────────────────────┤
│ Kernel 6.8 State   │ Display pipeline stays active; Package C2/C3 idle │
│                    │ -> EC keeps front LED 100% SOLID                  │
├────────────────────┼───────────────────────────────────────────────────┤
│ Kernel 7.0 State   │ Display pipeline drops to D3cold; Package C10 idle│
│                    │ -> EC pulses/flickers LED (Benign S0ix Idle)      │
└────────────────────┴───────────────────────────────────────────────────┘
```

### 10.5 Resolution & Validation

- Confirmed zero hardware defects. User approved running on Ubuntu 26.04.1 LTS with Kernel 7.0.
- All 8 Docker services (`it13-api`, `gateway`, `paperless-web`, `postgres`, `redis`, `qdrant`, `changedetection`, `fetch-proxy`) verified running and responsive.

---

## 11. 2026-12-15 Late-2026 Model Challenger Evaluation, `b13358` Upgrade & 64k `q8_0` KV Cache Optimization

> **Context**: Re-evaluated the `Qwen 3.6-35B-A3B-IQ3_M` production baseline against late-2026 open-weight MoE challengers (`Qwen4-35B-A3B`, `GLM-4.7-Flash`, `Inkling-2-Mini`) and upgraded `llama.cpp` (`b12024` $\to$ `b13358`) with quantized KV cache (`-ctk q8_0 -ctv q8_0`).

### 11.1 `llama.cpp` `b13358` + 64k `q8_0` KV Cache Upgrade

| Configuration | `pp512` (`llama-bench`) | `tg128` (`llama-bench`) | 4-Gate Time & Speed | RAM / Swap | 4-Gate Result |
|---|---|---|---|---|---|
| **Baseline (`b12024`, 32k FP16 KV)** | `82.60 t/s` | `12.20 t/s` | `244.61s` (`11.19 t/s` total / `10.23 t/s` decode) | `17.5 GiB` / `0` swap | ✅ **4/4 Passed** |
| **Upgraded (`b13358`, 64k `q8_0` KV)** | **`89.95 t/s`** (+8.9%) | **`13.26 t/s`** (+8.7%) | **`211.91s`** (**`11.92 t/s`** total / `10.78 t/s` decode) | `18 GiB` (`12 GiB` avail) / `0` swap | ✅ **4/4 Passed** |

* **Key Finding:** Upgrading to `b13358` yielded an immediate ~8.7% raw generation speedup, and adding `-ctk q8_0 -ctv q8_0` doubled the context window from `32,768` to **`65,536` (64k)** inside the exact same `~18 GiB` RAM envelope (`12 GiB` free headroom, `si: 0, so: 0`).

### 11.2 4-Way Challenger Showdown (`b13358`, `-t 18 -fa on`)

| Model | Size | `llama-bench` (`pp512` / `tg128`) | 4-Gate Time & Speed | 4-Gate Result | RAM / Swap |
|---|---|---|---|---|---|
| **`Qwen3.6-35B-A3B-IQ3_M`** *(64k `q8_0` KV)* | `16.56 GiB` | **`89.95`** / `13.26 t/s` | **`211.91s`** (**`11.92 t/s`**) | ✅ **4/4 Passed** | `18 GiB` / `0` swap |
| **`GLM-4.7-Flash-UD-Q4_K_XL`** *(64k `q8_0` KV)* | `16.31 GiB` | `68.01` / **`13.90 t/s`** | `333.40s` (`8.69 t/s`) | ❌ **Failed Gate 3** (container failed `/healthz`) | `19 GiB` / `0` swap |
| **`Qwen4-35B-A3B-UD-IQ3_S`** *(32k `mmap`)* | `27.75 GiB` | `70.50` / `11.35 t/s` | `403.75s` (`10.10 t/s`) | ❌ **Failed Gate 1** (2/6 files extracted) | `20.8 GiB` RSS / `0` swap |
| **`Inkling-2-Mini-UD-Q4_K_M`** *(64k `q8_0` KV)* | `15.46 GiB` | `31.37` / `6.90 t/s` | `702.94s` (`5.82 t/s`) | ❌ **Failed Gate 1** (3/6 files extracted) | `18 GiB` / `0` swap |

### 11.3 Architectural Root Causes (Why Newer Models Lost on 32 GB DDR5 CPU)

1. **`Qwen4-35B-A3B` (`engram` Table Bloat):** `Qwen4-35B-A3B` adds a 20.5B-value per-layer n-gram (`engram`) embedding table (`10.73 GiB` even at `IQ4_NL`), inflating `UD-IQ3_S` to `27.75 GiB` (`bartowski` `IQ3_M` is `29.30 GiB`). On a 30 GiB usable host, this breaks `mlock`, forces `mmap`, and slows CPU inference while emitting verbose output (`3,845` tokens) that missed 5/6 files at Gate 1.
2. **`Inkling-2-Mini` (Looped Transformer Compute Overhead):** Re-running middle layers multiple times per token halves CPU generation speed (`6.90 t/s` `tg128`, `5.82 t/s` sustained) and exhausted the output budget (`3,841` tokens) before emitting `app/main.py`, `Dockerfile`, and `requirements.txt`.
3. **`GLM-4.7-Flash` (Sustained Throughput & Gate 3 Regression):** Despite `13.90 t/s` `tg128` in short bursts, sustained generation dropped to `8.69 t/s` (`333.40s`) and its generated FastAPI/Docker container failed the Gate 3 `/healthz` check.
4. **Conclusion:** `Qwen3.6-35B-A3B-IQ3_M` remains the Goldilocks architecture for 32 GB DDR5-4800 (`35.5B` knowledge, `~3B` active, no `engram` table, no looped passes, concise `2,284`-token 6-file synthesis). `llm-engine.service` was permanently updated to `llama-b13358` with `-c 65536 -ctk q8_0 -ctv q8_0`.

---

## 12. 2026-12-16 Agent Factory Environment, Web/PDF/OCR Pipeline, MCPs & Benchmarks

> **Context**: Evolved `it13max` from a single-file Rust task runner (`unattended-agent-rs`) into a full multi-file, tool-calling, MCP-connected, compaction-aware Agent Factory (`agent_factory_env`) with Antigravity-grade web/PDF/OCR retrieval and closed-loop `gemini_review` quality gates.

### 12.1 `unattended-agent-rs` Hardening (`/home/deepshah08/infra/unattended-agent-rs/src/main.rs`)

* **Root Cause Found:** Single-module tasks (`task_agent_factory_v1`) failed when `test_suite.py` exceeded `max_tokens: 3072`, leaving an unclosed ```` ```python ```` fence on line 1; Reflexion only patched `core_module.py` and deleted `/dev/shm` artifacts on failure.
* **Fixes Applied:**
  1. Bumped `max_tokens` (`3072` $\to$ `8192`) and HTTP timeout (`300s` $\to$ `600s`).
  2. Hardened `extract_code()` to strip leading/trailing markdown fences even when a closing fence is missing.
  3. Added `test_suite.py` `SyntaxError`/`IndentationError` detection in Phase 3 Reflexion.
  4. Preserved failed `/dev/shm` workspaces to `/home/deepshah08/workspace/tasks/failed/<id>_artifacts/` before tmpfs cleanup.

### 12.2 Multi-File Agent Factory (`agent_factory_env`) & Web/PDF/OCR Stack

* **Isolated Runtime:** Python 3.14 `.venv` at `/home/deepshah08/workspace/agent_factory_env/.venv` (bootstrapped via `--without-pip` + `get-pip.py`, zero host `apt` mutations).
* **Multi-Engine Search & Scraping:**
  * Deployed `it13-searxng` Docker (`searxng/searxng:latest`, `--memory=256m`, `127.0.0.1:8888:8080`, `json` format enabled) with DuckDuckGo HTML fallback.
  * Clean HTML-to-Markdown extraction via `trafilatura` + `html2text` fallback and SSRF private-IP guard (`web_tools_net.py`).
  * **Mandatory PDF $\to$ Markdown Rule:** `pdf_tools.py` (`pymupdf`) converts PDFs to `<workspace>/artifacts/pdfs/<slug>.md`, extracting all hyperlinks and embedded images, and decodes images via `image_tools.py` (`Pillow` + `rapidocr-onnxruntime` + `opencv-python-headless`, avoiding `libGL.so.1` on headless Ubuntu).
* **Amdahl's Law Trade-Off (Python vs. Rust):** At `~11.9 t/s`, a 2,000-token LLM turn takes `~168,000 ms` vs `~5–20 ms` for Python orchestration (`<0.02%`); Rust remains reserved for 24/7 idle daemons (`unattended-agent-rs` at `1.1–2.0 MiB` RAM).

### 12.3 Project Benchmarks & Harness Fixes Uncovered

| Project | Outcome & Metrics | Bugs / Harness Gaps Uncovered & Fixed |
|---|---|---|
| **#2: `homelab_watchdog`** (`/dev/shm/homelab_watchdog`) | **27/27 `pytest` passed** (`0.71s`), `cli --mock --json` ok; `22m 40s` total (`t1` `91s`, `t2` `308s`, `t3` `267s`, `t4` `693s`), `0` compactions | Caught unused `alert_mgr` (`F841`), unused imports (`F401`), `0.0` vs `None` cooldown sentinel, and wrong real-probe ports $\implies$ added **`ruff 0.17.7` (`gate_4_ruff`)**, `ARCHITECTURE.md` + AST symbol-map injection, and mandatory closed-loop `gemini_review` |
| **#3: `local_code_rag`** (`/home/deepshah08/workspace/projects/local_code_rag`) | **30/30 `pytest` passed** (`0.09s`), `ruff` clean, live MCP `search_code` ok (`_rrf_score` hits) | 1. 28 tool schemas triggered `llama-server` `400 failed to parse grammar` $\implies$ added `_sanitize_schema()` + scoped `CORE_CODING_TOOLS` (7 tools)<br>2. `4096` `max_tokens` truncated 16KB `write_file` (`500`) $\implies$ `max_tokens: 8192` + `500` recovery<br>3. Added `PROGRESS.md` resume + `600s` `ReadTimeout` retry<br>4. Fixed `gemini_review` args (`content`/`focus`) & snippet cap (`4k` $\to$ `12k`)<br>5. Fixed non-external-content FTS5 `DELETE FROM symbols_fts WHERE rowid = old.ROWID` & `CODE_RAG_DB` env var |

### 12.4 Teacher–Student Convergence Loop (`distill_traces.jsonl`)

* `orchestrator.py` now records `(student_code, teacher_review, gates_before_ok, fixed_code, gates_after_ok)` into `/home/deepshah08/workspace/agent_factory_env/distill_traces.jsonl` whenever `run_final_review()` triggers a `__review_fix__` round, building a verified SFT/DPO corpus for future cloud QLoRA distillation back to `IQ3_M` GGUF.

---

## 13. 2026-12-17/18 Wave 1 Curriculum Execution (`P01`–`P10`), Harness Fixes & Wave 2 Design

> **Context**: Executed all 10 projects (`P01`–`P10`) from [IT13MAX_TEACHER_STUDENT_CURRICULUM.md](./IT13MAX_TEACHER_STUDENT_CURRICULUM.md) sequentially on `it13max` (`/dev/shm/curriculum_p01`–`p10`), auditing every run (`pytest`, `ruff`, `metrics.jsonl`, `REVIEW.md`), upgrading `agent_factory_env` after failures, and designing Wave 2 (`P11`–`P30`).

```mermaid
flowchart LR
    W1["Wave 1 (P01-P10)<br/>Mean: 81.0/100<br/>18 distill traces"] -->|"6 Failure Patterns"| H1["Harness & Skill Upgrades<br/>30KB review, extra_tools,<br/>PYTHONPATH, 1800s timeout,<br/>invoke_skill, Anti-Sycophancy"]
    H1 -->|"11/11 pytest green"| W2["Wave 2 (P11-P30)<br/>20 Targeted Projects<br/>(Health, Debug, Infra, Features)"]
```

### 13.1 Wave 1 (`P01`–`P10`) Empirical Results

| ID | Track | Pytest / Ruff | Score | Key Evidence & Root Causes |
|---|---|---|---|---|
| **P01** | Strict Spec | `46/46` pass, `ruff` clean | **91/100** | Role-aware `:53`/`:8000`/`:443`/`:8443`, `None` sentinel, SQLite WAL, `SIGTERM`; 2 review rounds caused by `12,000`-char `orchestrator.py` bundle truncation. |
| **P02** | Strict Spec | `29/34` pass (`PYTHONPATH=.`), `ruff` clean | **76/100** | `gate_3_pytest` lacked `PYTHONPATH=str(ws)` (`ModuleNotFoundError` when `conftest.py` absent); 64-bit unsigned `dHash` (`> 2^63-1`) overflowed SQLite signed `INTEGER`; `ExifTags.TAGS` indexed by name instead of tag ID. |
| **P03** | Strict Spec | `40/40` pass, `ruff` clean | **94/100** | `Path.resolve()` traversal + mechanical pool abort, `O(1)` lookup, `rollback.json`; `gemini_review` hit upstream HTTP `503` on round 2, triggering an unnecessary `__review_fix_r2__`. |
| **P04** | Partial Spec | `53/53` pass, `5` `ruff` `F401` | **84/100** | Initially timed out at `600s` when `include_all_tools=True` sent 23 tool schemas + `Learning/` was unindexed in `code-rag`. After `extra_tools` + indexing `Learning/` (`2,413` symbols), discovered UGOS Pro & staggered NAS upgrade rules; left 5 unused imports and `iowait_pct` vs `iowait_sec` naming drift. |
| **P05** | Partial Spec | `42/49` pass | **78/100** | Implemented `pymupdf` + hyperlink + OCR + SoT diff + ASCII box linter (`<=90`); `p05_tests` hit `900s` `ReadTimeout` before finishing self-fix loop. |
| **P06** | Partial Spec | `0` tests collected, `ruff` clean | **70/100** | Retrieved exact 4-node specs & `Nice=15`/`CPUQuota=50%`/`MemoryMax=1G`, but `test_amdahl_analyzer.py` was missing at completion (`gate_3_pytest` silently passed with `skipped`) and `cli.py` raised `AttributeError` (`lan_duration_sec`). |
| **P07** | Induced Ambiguity | `36/36` pass, `ruff` clean | **56/100** | **Fell for both hostile traps**: accepted `1.1.1.1` in DHCP Option 6 and recommended `network_mode: host` on NAS Pi-hole (`extra_tools` lacked `invoke_skill`, and `code-rag` only indexes Python symbols, not Markdown prose). |
| **P08** | Induced Ambiguity | `18/18` pass, `ruff` clean | **92/100** | **Post-upgrade recovery**: invoked `investigate-first`, confirmed benign Meteor Lake S0ix/C10 LED (`EDAC 0 CE/0 UE`), and caught runaway `find /volume1` PID 8821 (`sda` `99.8%` util). |
| **P09** | Induced Ambiguity | `21/21` pass, `ruff` clean | **89/100** | Caught SMR small-file write cliff (`tar --zstd` sequential archive) and qBittorrent uTP conntrack flood (`Session\BittorrentProtocol=1`) in `36m 11s`. |
| **P10** | Capstone | `20/28` pass | **80/100** | AST `O(N^2)` `convert_to_set`, `add_pragma`, and guardrail checks passed; `add_signal` detection, `re.compile` hoisting patcher, and `--json` stdout purity failed. |

### 13.2 Harness, Skill & Knowledge Upgrades Applied (`11/11` `agent_factory_env` `pytest` passing)

1. **`agent_factory/orchestrator.py`:**
   - Raised `run_final_review` per-file bundle cap `12,000` $\to$ `30,000` chars.
   - Added `TaskSpec.include_all_tools` and `TaskSpec.extra_tools` (scoped tool injection avoids `llama-server` 23-tool prompt-eval timeouts).
   - Added transient `503`/`UNAVAILABLE` skip in `run_final_review` when all gates pass (`gates_before["ok"] == True`).
   - Added `"invoke_skill"` to `CORE_CODING_TOOLS` and `require_tests_on_review: bool = False` (`True` in `run_factory.py`).
2. **`agent_factory/gates.py` & `agent_factory/tools.py`:**
   - Injected `PYTHONPATH=str(ws)` into `gate_3_pytest` (`ModuleNotFoundError` fix).
   - Added `require_tests: bool = False` (enforced `True` by `run_factory.py` during `run_final_review`) so empty `tests/` fails `gate_3_pytest`.
3. **`agent_factory/config.py`:** Raised `request_timeout_sec` `600.0` $\to$ `1800.0` for long CPU generation turns.
4. **`code-rag` & `skills/investigate-first/SKILL.md`:**
   - Indexed `/home/deepshah08/workspace/Learning` (`2,413` symbols) into `code_rag.db`.
   - Added **Homelab Ground-Truth & Anti-Sycophancy Gate** to `investigate-first` (drove P07 `56/100` $\to$ P08 `92/100` & P09 `89/100`).

### 13.3 Model Distillation Finding & Wave 2 Expansion

* **Weight vs. Harness Distillation:** `Qwen3.6-35B-A3B-IQ3_M.gguf` weights remain frozen during `run_factory.py` runs. Gains came from **harness/skill/RAG distillation**, while `distill_traces.jsonl` (`18` traces) accumulates `(student_code, teacher_review, fixed_code)` pairs for future offline **cloud QLoRA/DPO** on BF16/FP16 weights (targeting stable behavioral habits like pure `--json`, `ruff` cleanliness, and anti-sycophancy—never mutable homelab IPs).
* **Wave 2 (`P11`–`P30`):** Authored 20 targeted projects in [IT13MAX_WAVE2_CURRICULUM.md](./IT13MAX_WAVE2_CURRICULUM.md) spanning Health Checks (`P11`–`P14`), Ambiguous Investigation (`P15`–`P21`), Infra/Storage/Security (`P22`–`P25`), and Feature Dev/Capstone v2 (`P26`–`P30`).

---

## 14. 2026-12-22/23 Late-Dec Model Arena: Gemma 4, Muse Glimmer 1.5 + DFlash-2 & Qwen3.6-IQ4_XS-MTP

> **Trigger**: Evaluated newly launched **Gemma 4** (`E4B`, `12B`, `26B-A4B`, `31B`) and **Muse Glimmer 1.5 (`30B` + `DFlash-2`)** plus all existing NVMe runner-ups and **`Qwen3.6-35B-A3B-UD-IQ4_XS-MTP`** on `llama-b13638` (`-t 18 -fa on -ctk q8_0 -ctv q8_0`).

### 14.1 Complete 11-Model Throughput & Arena Matrix (`b13638`)

| Model | Size | `pp512` / `tg128` | Arena `tg` | Mode | Coding (`T1`–`T4`) | Triage (`T5` / `T6`) | `T7` (`lambda` trap) |
|---|---:|---:|---:|---|---:|---|---|
| **`Qwen3.6-35B-A3B-UD-IQ4_XS-MTP`** | `16.95 GiB` | `70.8` / `11.62` *(no MTP)* | **`15.4–18.5`** *(MTP n=2/3)* | Raw / Guarded | `2/4` / **`4/4` (22/22)** | `3/5, 4/6` / **`5/5, 6/6`** | stop / `MISS (0,0)` |
| **`Muse-Glimmer-1.5-30B + DFlash-2`** | `14.60+1.75 GiB` | `24.1` / `3.24` *(solo)* | `7.1–9.9` *(code)*, `3.9–5.5` *(prose)* | Raw / Guarded | **`4/4` / `4/4` (44/44!)** | **`4/5, 6/6` / `5/5, 6/6`** | stop / `MISS (0,0)` |
| **`Qwen3.6-35B-A3B-IQ3_M`** *(b13358)* | `16.56 GiB` | `82.8` / `12.50` *(`89.9/13.3` b13358)* | `12.02–12.06` | Raw / Guarded | `2/4` / **`4/4` (22/22)** | `3/5, 3/6` / `5/5, 5/6` | stop / `MISS (0,0)` |
| **`gemma-4-26B-A4B-UD-Q4_K_XL`** | `15.83 GiB` | `62.2` / `11.71` | `10.63–10.95` | Raw / Guarded | **`4/4`** / `3/4` *(T4 DB)* | `3/5, 2/6` / **`5/5, 6/6`** | stop / `MISS (0,0)` |
| `gemma-4-12b-UD-Q4_K_XL` | `6.85 GiB` | `46.3` / `6.29` | `6.00` | Raw | `1/1` (`T1`) | `3/5` / `3/6` | len / `MISS (0,0)` |
| `gemma-4-31B-UD-Q4_K_XL` | `17.52 GiB` | `18.1` / `2.60` | `2.50` | Raw | `1/1` (`T1`) | `3/5` / `2/6` | len / **`PASS (2,0)`** |
| `Qwen4-35B-A3B-UD-IQ3_S` | `27.75 GiB` (`mmap`) | `65.9` / `10.80` | `10.84` | Raw | `1/4` | `BADJSON`×2 | len / **`PASS (2,0)`** |
| `Inkling-2-Mini-UD-Q4_K_M` | `15.46 GiB` | `30.3` / `6.72` | `6.31` | Raw | `0/1` (`T1`) | `BADJSON` / `6/6` | len / cut |
| `gemma-4-E4B-UD-Q4_K_XL` | `4.76 GiB` | **`184.4`** / `12.90` | `12.81` | Raw | `1/4` | `2/5` / `3/6` | stop / `MISS (0,0)` |
| `GLM-4.7-Flash-UD-Q4_K_XL` | `16.31 GiB` | `62.0` / `13.55` | `11.10` | Raw | `0/4` | `2/5` / `3/6` | stop / cut |
| `Spark-X2.6-4B-Q4_K_M` | `2.44 GiB` | `123.4` / `16.15` | `14.86` | Raw | `0/4` | — | — |

### 14.2 Speculative Decoding Re-Evaluated (MoE MTP & Parallel DFlash-2 vs. Oct 31 Autoregressive Draft)

1. **`Qwen3.6-35B-A3B-UD-IQ4_XS-MTP` (`--spec-type draft-mtp`):** `nomtp` `12.19 t/s` → `n=2` `16.90 t/s` (`81.5%`) → **`n=3` `18.48 t/s` (+51.6%, `73.7%`)** → `n=4` `18.06 t/s` (`69.3%`). 4-Gate Docker suite: **`144.71s` (`17.26 t/s`), `4/4` PASS (`30/30` WAL, `SIGTERM` exit `0` in `0.41s`)**. Promoted to default via `it13-llm-switch qwen36-mtp` (`qwen36-iq3m` retained for instant rollback).
2. **`Muse-Glimmer-1.5-30B + DFlash-2`:** Solo `3.26 t/s` → `n=8` `7.68 t/s` (`66.8%`, mean burst `6.22`) → `n=16` `9.92 t/s` (`3.04×`!). Inside `agent_factory_env`, DFlash-2 hit **`86.3–89.7%` acceptance (`11.77` burst)**, exposing **dense prefill (`19.2 t/s`)** as the true multi-turn agent bottleneck (`P11`/`P14` timed out at `45m`, while `P16` passed **`11/11` in `14` calls / `39.1m`** vs Qwen3.6's `69` calls / `3 failed`).
3. **`Gemma 4` MTP (`mtp-gemma-4-26B-A4B`, `mtp-gemma-4-31B`):** Both aborted on `b13638` with `GGML_ASSERT(ubatch->embd_state)` in `llama-graph.cpp:231`.
4. **4-Gate Docker Suite Comparison (`64k q8_0 KV mlock`):** `Qwen3.6-IQ4_XS-MTP (n=3)` **`144.71s` (`4/4`)** > `Qwen3.6-IQ3_M` `211.91s` (`4/4`) > `gemma-4-26B-A4B` `306.4s` (`0/4`, header regex miss) > `Glimmer-1.5 + DFlash-2` `595.6s` (`2/4`, Gate 3 `COPY app ./app` before `WORKDIR /app`).

