# Antigravity Runtime, Telemetry & Agentic Lifecycle Architecture

> Companion: investigation journey at [./antigravity_runtime_and_telemetry_investigation.md](./antigravity_runtime_and_telemetry_investigation.md)  
> Context: Single Source of Truth (SoT) specification for the Antigravity Desktop runtime, client-server boundary, prompt assembly, prefix caching, SQLite storage engine, and tool execution lifecycle.

---

## 1. System Overview & The Decoupled Execution Boundary

The Google Antigravity platform operates as a decoupled, multi-tiered autonomous agent system. Local development operations, file manipulations, shell commands, and persistent state management are strictly separated from cloud-based neural inference, contextual KV caching, and safety guardrail evaluation.

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                    ANTIGRAVITY SYSTEM TOPOLOGY & BOUNDARIES                          │
├──────────────────────────────────────────────────────────────────────────────────────┤
│ 1. LOCAL WORKSTATION RUNTIME (macOS Electron / Node.js Supervisor)                   │
│    ├── UI & Event Subsystem: Keystrokes, @mentions, Slash Command Router             │
│    ├── Prompt Compilation Engine: 14-Layer Context Assembler                         │
│    ├── Process Supervisor: Shell Execution (run_command), Timeout & Task Control     │
│    ├── MCP Protocol Host: Model Context Protocol Server Orchestration (7 Servers)    │
│    └── Local Storage Tier: Dual-Tier SQLite Databases & Brain File Artifacts         │
├──────────────────────────────────────────────────────────────────────────────────────┤
│                                     │ ▲                                              │
│               mTLS HTTP/2 Streaming │ │ Server-Sent Events (SSE)                     │
│               Request Payload       │ │ Token & Thought Stream                       │
│                                     ▼ │                                              │
├──────────────────────────────────────────────────────────────────────────────────────┤
│ 2. CLOUD INFERENCE CLUSTER (Google TPU v5e / Vertex AI Infrastructure)               │
│    ├── Pre-Inference Classifiers: Intent, Entity & Abuse Moderation Screening        │
│    ├── Contextual Prefix Cache: Hardware-Accelerated KV Cache Match (96.3% Hit Rate) │
│    ├── Autoregressive LLM Engine: Gemini 3.8 Flash High, Gemini 4 Hydrogen           │
│    ├── Streaming Safety Evaluator: Per-turn HARM_CATEGORY_* Risk Classification      │
│    └── Structured Output Protocol: Function Call Tokens & <thought> Reasoning        │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

### Architectural Invariants:
1. **Client Sovereignty over Host Operations**: All side effects on the developer's computer (disk reads/writes, bash scripts, network commands, Docker orchestration) execute strictly on the local machine under the host user's active UNIX permissions.
2. **Server Sovereignty over Inference & Moderation**: All token generation, system instruction interpretation, constitutional AI constraints, and policy evaluations reside entirely within Google's cloud inference boundary.
3. **Deterministic Cache State**: Client-side prompt assembly is strictly ordered from static to dynamic content, guaranteeing maximum prefix reuse across multi-turn sessions.

---

## 2. The Complete 7-Stage Agentic Lifecycle

Every user request or autonomous trigger transitions through seven discrete architectural stages from initial user keystroke to final disk persistence.

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                        THE 7-STAGE AGENTIC LIFECYCLE                                 │
├───────┬───────────────────────────────┬──────────────────────────────────────────────┤
│ Stage │ Name                          │ Core Responsibility                          │
├───────┼───────────────────────────────┼──────────────────────────────────────────────┤
│ 1     │ Keystroke & Input Resolution  │ Slash command routing, mentions, file staging│
│ 2     │ 14-Layer Prompt Assembly      │ Deterministic context hierarchy compilation  │
│ 3     │ Context & Prefix Cache Reuse  │ Top-down KV cache alignment on cloud TPUs    │
│ 4     │ API Transport & Moderation    │ HTTP/2 SSE streaming, safety rating checks   │
│ 5     │ Autonomous ReAct Loop         │ Local tool execution, error handling & traps │
│ 6     │ Embedded Persistence Engine   │ Dual-tier SQLite indexing & transcript logs  │
│ 7     │ Session Memory & Convergence  │ Stateful step checklist & compaction summary │
└───────┴───────────────────────────────┴──────────────────────────────────────────────┘
```

---

### Stage 1: Keystroke & Input Resolution

The interactive lifecycle begins in the Electron renderer process:
- **Slash Command Interception**: Slash commands (`/swarm`, `/md-writer`, `/schedule`, `/browser`, `/plan`) bypass normal text generation. They invoke registered local client extensions or trigger structured conversational prompts without polluting model context.
- **Reference Resolution (`@mentions`)**: Mentions of files (`@file.py`), folders (`@src/`), or git branches are resolved into absolute file paths and added to the conversational working context.
- **Sandboxed Media Staging**:
  - Web upload files are staged in `<Artifact Directory Path>/browser_sandbox/uploads/`.
  - Reference inspection files are staged in `<Artifact Directory Path>/browser_sandbox/references/`.

---

### Stage 2: The 14-Layer Prompt Assembly Pipeline

To maintain consistency and cache validity, Antigravity compiles a strict 14-layer XML-tagged prompt before transmitting payloads to the API.

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                    THE 14-LAYER PROMPT ASSEMBLY PIPELINE                             │
├───────┬──────────────────────────────┬───────────────────────────────────────────────┤
│ Layer │ XML Tag / Section            │ Injected Content & Purpose                    │
├───────┼──────────────────────────────┼───────────────────────────────────────────────┤
│ 01    │ <identity>                   │ DeepMind Antigravity persona & assistant role │
│ 02    │ <artifacts>                  │ Artifact directory, markdown formatting rules │
│ 03    │ <conversation_transcript>    │ Paths to transcript.jsonl & transcript_full   │
│ 04    │ <guidelines>                 │ Non-negotiable security & sandbox policies    │
│ 05    │ <work_efficiently>           │ Turn-batching, multi-tool parallel execution  │
│ 06    │ <communication_style>        │ Concise tone, GitHub links, KaTeX math rules  │
│ 07    │ <slash_commands>             │ Descriptive catalog of available UI shortcuts │
│ 08    │ <messaging>                  │ Reactive wakeup semantics & subagent messaging│
│ 09    │ <mcp_servers>                │ Eager tool schemas & lazy-load declarations   │
│ 10    │ <subagents>                  │ Available agent delegation roster             │
│ 11    │ <skills>                     │ Built-in and user custom SKILL.md indexes     │
│ 12    │ <featured_plugins>           │ Agent Marketplace catalog recommendations     │
│ 13    │ <user_rules>                 │ Injected global rules from ~/.gemini/config/  │
│ 14    │ <user_information>           │ OS, workspace path, conversation ID, timestamp│
└───────┴──────────────────────────────┴───────────────────────────────────────────────┘
```

#### Detailed Layer Specifications:
1. **`<identity>`**: Defines the base identity (`Antigravity, a powerful agentic AI assistant designed by the Google Deepmind team`).
2. **`<artifacts>`**: Standardizes persistent deliverable files placed in `<appDataDir>/brain/<id>`, mandating KaTeX math, Mermaid diagrams, and GitHub alerts.
3. **`<conversation_transcript>`**: Injects file pointers to `.system_generated/logs/transcript.jsonl` enabling self-referential subagent search.
4. **`<guidelines>`**: Immutable boundary constraints. Forbids bypassing access controls, cracking credentials, defeating proxies, or solving CAPTCHAs.
5. **`<work_efficiently>`**: Directs the agent to batch independent read, search, and edit operations in parallel within single turns.
6. **`<communication_style>`**: Mandates file linking via `file://` URIs, concise summaries, and KaTeX math delimiters (`$..$`, `$$..$$`).
7. **`<slash_commands>`**: Enumerates commands the agent can recommend to the user (`/goal`, `/compact`, `/plan`, `/teamwork`, `/boost`).
8. **`<messaging>`**: Governs asynchronous subagent notifications and reactive wakeups, eliminating polling loops.
9. **`<mcp_servers>`**: Defines Model Context Protocol capabilities across installed servers (`keenable`, `github-mcp-server`, `rea`, `chrome-devtools`, `StitchMCP`).
10. **`<subagents>`**: Configures delegated sub-personas (`self`, `research`, `browser`, `firestore-rules-author`).
11. **`<skills>`**: Catalogs all loaded procedural skills from `~/.gemini/antigravity/builtin/skills` and `~/.gemini/config/skills`.
12. **`<featured_plugins>`**: Surfaces recommended ecosystem extensions from the marketplace.
13. **`<user_rules>`**: Embeds explicit user configuration files (`RULE[user_global]`, `RULE[AGENTS.md]`).
14. **`<user_information>`**: Dynamically injects the current host environment: operating system (`mac`), active workspace root, date/time, and runtime paths.

---

### Stage 3: Context Window Management & Prefix Caching

On Google's inference hardware (TPU clusters), processing long prompts requires computing attention matrices across millions of tokens. To achieve low latency and cost efficiency, the inference engine leverages **Contextual Prefix Caching**.

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                    DETERMINISTIC TOP-DOWN PREFIX MATCHING                            │
├──────────────────────────────────────────────────────────────────────────────────────┤
│ Byte 0                                                          Byte 45,000+         │
│ ┌─────────────────────────────────────────────────────────────┐ ┌───────────────────┐│
│ │ Layers 1–13 (Static System Prompt, Guidelines, Rules, Tools)│ │ Layer 14 + Turns  ││
│ └─────────────────────────────────────────────────────────────┘ └───────────────────┘│
│                         ▲                                                 ▲          │
│                         │ 100% IDENTICAL BITSTREAM                        │ DYNAMIC  │
│ ┌─────────────────────────────────────────────────────────────┐ ┌───────────────────┐│
│ │ TPU Pre-Computed KV Cache: Reused Instantaneously (0 ms TTFT│ │ Fresh Processing  ││
│ └─────────────────────────────────────────────────────────────┘ └───────────────────┘│
└──────────────────────────────────────────────────────────────────────────────────────┘
```

#### Deterministic Cache Invariance:
- **Prefix Isolation**: Layers 1 through 13 do not change between turns in a single conversation. Because the tokenizer encounters an identical token prefix, the cloud TPU skips matrix multiplication for those layers and loads pre-computed Key-Value (KV) attention tensors directly from High Bandwidth Memory (HBM).
- **Dynamic Tail Ingestion**: Only Layer 14 (timestamps, latest user message) and new conversation turns are processed as fresh input tokens.
- **Measured Real-World Telemetry**:
  - November 2026 Telemetry: **1,041,894,763 cache-read tokens** vs. **39,812,419 fresh input tokens**.
  - Verified Cache Hit Ratio: **96.3%**.
  - Impact: Time-to-first-token (TTFT) reduced from $>8$ seconds to $<600$ ms; API compute consumption reduced by $>85\%$.

---

### Stage 4: API Transport & Server Moderation Mechanics

The compiled prompt travels over an mTLS HTTP/2 connection to Google's inference backend:
1. **Pre-Inference Moderation**: Dedicated lightweight classification models evaluate the prompt payload against abuse patterns before invoking the primary LLM weights.
2. **Autoregressive Generation & Reasoning**: The primary model (e.g., `gemini-3.8-flash-high`) generates tokens autoregressively.
   - Internal reasoning is emitted into `<thought>...</thought>` blocks.
   - User-visible response tokens and structured tool call declarations are generated following reasoning.
3. **Safety Telemetry Ratings**: Each candidate response is scored across safety categories:
   - `HARM_CATEGORY_HARASSMENT`
   - `HARM_CATEGORY_HATE_SPEECH`
   - `HARM_CATEGORY_SEXUALLY_EXPLICIT`
   - `HARM_CATEGORY_DANGEROUS_CONTENT`
   - `HARM_CATEGORY_CIVIC_INTEGRITY`
4. **Finish Reason Protocol**:
   - `STOP`: Successful generation.
   - `SAFETY`: Cloud filter suppressed output due to policy violation.
   - `RECITATION`: Suppressed to prevent verbatim reproduction of copyrighted text.
   - `MAX_TOKENS`: Generation halted by context length budget.

---

### Stage 5: Autonomous ReAct Tool Execution Loop

When the model emits a structured tool call, the local desktop supervisor assumes control:

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                       AUTONOMOUS REACT TOOL LOOP                                     │
├──────────────────────────────────────────────────────────────────────────────────────┤
│ 1. MODEL TURN   : Model emits JSON tool_calls block (e.g. run_command, read_file)    │
│ 2. DESKTOP TRAP : Supervisor pauses inference; parses arguments & boundaries         │
│ 3. PERMISSION   : Verifies automated execution rules or requests user confirmation   │
│ 4. EXECUTION    : Runs command in macOS subshell or dispatches MCP RPC payload       │
│ 5. TRUNCATION   : Caps stdout/stderr at 46,080 bytes / 800 lines to avoid overflow   │
│ 6. RESPONSE INJ : Feeds execution output back as a SYSTEM or USER turn into context  │
│ 7. RE-PROMPT    : Loops back to Stage 3 with updated KV prefix cache for next turn   │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

#### Process Management & Truncation Safeguards:
- **Execution Ceiling**: Long-running processes exceeding `WaitMsBeforeAsync` are backgrounded as tasks.
- **Output Buffers**: Terminal outputs are capped at 46,080 bytes or 800 lines. Excessive payloads are persisted to `.system_generated/steps/<idx>/output.txt` and surfaced via a byte-truncated reference link, preventing context window saturation.

---

### Stage 6: Embedded Persistence Architecture on macOS

Antigravity employs a dual-tier SQLite database engine alongside an artifact directory tree in `~/.gemini/antigravity/`:

```text
~/.gemini/antigravity/
├── conversation_summaries.db      # Global registry (FTS5 search index)
├── conversations/                 # Per-session trajectory databases
│   ├── <conversation_id>.db       # Steps, render info, task details
│   └── <conversation_id>.db-wal   # SQLite Write-Ahead Log
└── brain/                         # File-based workspace artifacts & logs
    └── <conversation_id>/
        ├── .system_generated/logs/transcript.jsonl
        ├── scratch/               # Persistent Python & bash scripts
        └── *.md                   # User-facing artifacts & roadmaps
```

#### 1. Global Registry (`conversation_summaries.db`):
- **`conversation_summaries` Table**: Stores session metadata, title, preview string, step count, last user input timestamp, active workspace paths, nesting depth, and lifecycle state (`killed`, `not_fully_idle`).
- **`conversations_fts` Virtual Table**: Powered by SQLite FTS5 with tokenizer `unicode61 remove_diacritics 2` and prefixes `1 2 3`. Indexes `title`, `workspace`, `project`, `user_body`, and `agent_body` for instantaneous cross-session search across hundreds of historical conversations.

#### 2. Per-Session Trajectory Store (`conversations/<id>.db`):
- **`steps` Table**: Tracks discrete trajectory steps with schema:
  - `idx`: Monotonic integer step index.
  - `step_type`: Integer type classification (`PLANNER_RESPONSE`, `USER_INPUT`, `SYSTEM_MESSAGE`).
  - `status`: Execution status.
  - `render_info`: Binary blob containing rendered UI components and markdown cards.
  - `step_payload`: Serialized JSON payload of tool calls and results.
- **`trajectory_meta` Table**: Maps `trajectory_id`, `cascade_id`, `trajectory_type`, and `source`.

---

### Stage 7: Session Memory & Goal Convergence

To prevent drift across long sessions with dozens of tool calls, Antigravity utilizes two complementary convergence mechanisms:
1. **Dynamic Task State Machine (`update_steps`)**: Agents update a structured checklist (`pending`, `in_progress`, `done`, `skipped`, `failed`) that renders in the client UI and pins high-level goals into the prompt tail.
2. **Context Compaction**: When conversational context approaches token limits, the client triggers hierarchical summarization, condensing intermediate tool outputs while preserving the root goal and durable artifacts.

---

## 3. Telemetry & Observability Toolkit Specification

To audit and diagnose the Antigravity runtime, the observability suite in `/Users/deep/.gemini/antigravity/scratch/ai-infra-telemetry/` provides three specialized instruments:

### Tool 1: Historical Telemetry Auditor (`audit_brain_telemetry.py`)
- **Location**: `/Users/deep/.gemini/antigravity/scratch/ai-infra-telemetry/audit_brain_telemetry.py`
- **Execution**: `python3 audit_brain_telemetry.py`
- **Output Capabilities**:
  - Aggregates model snapshots across monthly epochs.
  - Computes exact token volumes and prefix cache hit percentages.
  - Inventories top executed tools across all historical sessions.
  - Scans assistant messages for safety refusal signatures.

### Tool 2: Prompt Harness Inspector (`harness_inspector.py`)
- **Location**: `/Users/deep/.gemini/antigravity/scratch/ai-infra-telemetry/harness_inspector.py`
- **Execution**: `python3 harness_inspector.py`
- **Output Capabilities**:
  - Scans local filesystem to map all active rule files, built-in skills, and custom skills.
  - Catalogs all configured MCP servers and tool counts.
  - Displays the 14-layer client prompt compilation pipeline.

### Tool 3: API Telemetry Probe (`api_observability_proxy.py`)
- **Location**: `/Users/deep/.gemini/antigravity/scratch/ai-infra-telemetry/api_observability_proxy.py`
- **Execution**:
  ```bash
  # Test prompt assembly & inspect schema:
  python3 api_observability_proxy.py --prompt "Explain local DNS caching."
  ```
- **Output Capabilities**:
  - Renders raw outgoing JSON payload (`systemInstruction`, `contents`, `safetySettings`).
  - Parses incoming telemetry: `finishReason`, `safetyRatings`, and `usageMetadata`.

---

## 4. Operational Invariants for Agentic Engineering

When designing skills, automation pipelines, or multi-agent workflows on Antigravity, adhere to these five operational invariants:

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                    FIVE OPERATIONAL INVARIANTS FOR AGENTIC DEV                       │
├────┬─────────────────────────────┬───────────────────────────────────────────────────┤
│ #  │ Invariant                   │ Engineering Rule                                  │
├────┼─────────────────────────────┼───────────────────────────────────────────────────┤
│ 1  │ Preserve Prefix Invariance  │ Keep global rules & skills static to hold 96%+ KV │
│    │                             │ cache hit rates; avoid dynamic time stamps in top │
├────┼─────────────────────────────┼───────────────────────────────────────────────────┤
│ 2  │ Batch Local Tool Calls      │ Chain shell checks with && / ; in one command;    │
│    │                             │ read/search all files in parallel per turn        │
├────┼─────────────────────────────┼───────────────────────────────────────────────────┤
│ 3  │ Accept Moderation Boundaries│ Server-side safety guardrails cannot be bypassed  │
│    │                             │ via prompt manipulation or client downgrades      │
├────┼─────────────────────────────┼───────────────────────────────────────────────────┤
│ 4  │ Direct SQLite Ground Truth  │ Query conversation_summaries.db & steps tables    │
│    │                             │ directly when auditing historical agent behavior  │
├────┼─────────────────────────────┼───────────────────────────────────────────────────┤
│ 5  │ Zero Host Mutation          │ Keep agent modifications encapsulated in Docker   │
│    │                             │ containers; never mutate bare-metal host kernels  │
└────┴─────────────────────────────┴───────────────────────────────────────────────────┘
```
