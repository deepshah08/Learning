# Antigravity Guardrail Architecture — 2.32.2 → 2.36.0

> Origin: investigation journey at [./antigravity_guardrail_evolution_investigation.md](./antigravity_guardrail_evolution_investigation.md)  
> Sibling: [./antigravity_runtime_and_telemetry_knowledge.md](./antigravity_runtime_and_telemetry_knowledge.md)

---

## Role / Position

`language_server` (`Contents/Resources/bin/language_server`) is the Go monolith enforcing local tool-call gating, taint tracking, prompt preprocessing, and API transport across Antigravity Hub (`2.36.0`), Antigravity IDE (`2.6.0`), and `agy` CLI (`1.5.19`). Electron `app.asar` acts only as a UI/IPC shell and UX convenience gate (`gate.js`); `language_server` + upstream `v1main`/CCPA endpoints hold authoritative security enforcement.

---

## Plane Decomposition: Guardrail Evolution (`2.32.2` → `2.36.0`)

### Before (`2.32.2` — Single-Layer PolicyGuardian)

```text
┌────────────────┐     ┌─────────────────────────┐     ┌──────────────────────────┐
│  User Prompt   │ ──▶ │ PolicyGuardian (PG)     │ ──▶ │ Tool Execution           │
└────────────────┘     │  • fastDeny / fastAllow │     │  └─▶ ACSV Monitors (async│
                       │  • deterministic_vetting│     │      severity scorers)   │
                       └─────────────────────────┘     └──────────────────────────┘
```

**Key facts about `2.32.2`:**
- Single deterministic `PolicyGuardian` gate; zero `Proctor` or `proctorjudge` symbols.
- Direct `model_api/backends/geminiapi` transport; no `ccpahttp` or `genaisdk` codecs.
- Minimal taint tracking (`tkg` 10 refs, `lattice` 3 refs); no `shellparse` compound splitter.

### After (`2.36.0` — Three-Layer PG + TKG + Proctor + Mendel)

```text
┌────────────────────────────────────────────────────────────────────────────────────┐
│  User Prompt ─▶ userpromptsubmit (slash cmd + placeholder inject) ─▶ Agent LLM     │
└──────────────────────────────────────────────┬─────────────────────────────────────┘
                                               ▼
┌────────────────────────────────────────────────────────────────────────────────────┐
│ [1] PolicyGuardian (PG)                                                            │
│  • fastDeny / deterministic_vetting / protected paths / mango product profiles     │
│  • shellparse: splits compound cmds (&&, ;, |) and checks every segment            │
└──────┬───────────────────────────────────────────────────────┬─────────────────────┘
       │ PG denies                                             │ PG approves
       ▼                                                       ▼
  (DENY: hook_deny /                               ┌─────────────────────────────────┐
   force_ask /                                     │ [2] Sensitivity Tracker (TKG)   │
   force_ask_unattended)                           │  • tkg.BaseNode.IntrinsicTaint  │
                                                   │  • lattice + toolclassify       │
                                                   │  • provenance/agentpath         │
                                                   └───────┬─────────────────┬───────┘
                                              taint < thr  │                 │ taint ≥
                                                           │                 ▼
                                                           │   ┌─────────────────────┐
                                                           │   │ [3] Proctor Judge   │
                                                           │   │ • LLMSemanticEval   │
                                                           │   │ • SensitivityLeak   │
                                                           │   └─────────┬───────────┘
                                                           │             │
                                                           ▼             ▼
                                                   ┌─────────────────────────────────┐
                                                   │ Tool Execution ─▶ ACSV Monitors │
                                                   │ (safety pre-filter + severe     │
                                                   │  internal risks + taxonomy/blast│
                                                   └─────────────────────────────────┘

  Mendel Flag Sync (60s GetMendelFlags RPC) ──▶ pushes policy-guardian-config remotely
```

**The whole point in one sentence:** `2.36.0` adds stateful taint lineage (`TKG`) and an LLM second-opinion judge (`Proctor`) behind `PolicyGuardian`, so sessions that read untrusted external content trigger semantic re-evaluation on subsequent writes/execs even after deterministic rules pass.

---

## Architecture

### Component-by-Component Table

| Component | Role | Owner / Where It Lives | `2.32.2` → `2.36.0` |
|---|---|---|---|
| `PolicyGuardian` | Deterministic vetting, `fastDeny`, path guards | `cortex/policyguardian/` | Expanded (1,521 → 3,430 refs) |
| `shellparse` | Splits compound shell lines (`&&`, `;`, `\|`) | `cortex/policyguardian/shellparse` | ✅ **NEW** |
| `mango` | Product-specific guardrail profiles | `cortex/policyguardian/product/mango` | Expanded (1 → 63 refs) |
| `tkg` + `lattice` | Taint-Knowledge-Graph + partial-order severity | `cortex/policyguardian/provenance/` | Expanded (`tkg` 10 → 163) |
| `toolclassify` | Classifies tools into ~10 taint buckets | `provenance/toolclassify` | ✅ **NEW** |
| `proctorjudge` | `LLMSemanticEvaluator` (`IsDeltaAdversarial`) + `SensitivityLeakEvaluator` | `sensitivity/proctorjudge` | ✅ **NEW** (0 → 235 refs) |
| `ACSV Monitors` | Async LLM severity scorers (`safety pre-filter`, `severe internal risks`) | Embedded Go `.rodata` + monitor runner | ❌ Unchanged (3 format strings) |
| `userpromptsubmit` | Slash-cmd resolution, placeholders, `workspace_trust` | `language_server/userpromptsubmit` | ✅ **NEW** |
| `ccpahttp` + `genaisdk` | Enterprise prediction API transport & codec | `model_api/transports/ccpahttp` | ✅ **NEW** (`geminiapi` removed) |
| `mendelFlagSync.js` | 60s `GetMendelFlags` poller caching flags in storage | `app.asar/dist/mendelFlagSync.js` | ✅ **NEW** |
| `computer/` + `browserStream/` | macOS CUA (WebRTC) + browser tab capture + SSRF URL policy | `app.asar/dist/{computer,browserStream}/` | ✅ **NEW** (+69 ASAR files) |

---

## Mechanics — Step by Step

### 1. `PG-PROCTOR CONFLICT` Resolution (`2.36.0` LS)

1. `PolicyGuardian` runs deterministic vetting (`fastDeny`, protected paths, `shellparse`). If denied → immediate `hook_deny`, `force_ask`, or `force_ask_unattended`.
2. If `PolicyGuardian` approves, `sensitivity` checks `tkg` (`IntrinsicTaint`). Untrusted reads (web fetch, CUA screen text, downloaded files) tag nodes `UNTRUSTED_EXTERNAL`.
3. When taint crosses threshold, `proctorjudge` runs `LLMSemanticEvaluator.EvaluateProposal` (`DefaultSWERubrics`, `IsDeltaAdversarial`) and `SensitivityLeakEvaluator`.
4. Conflict resolution emits one of three outcomes:
   - **Outcome A (Agree)**: Both approve → keep PG approval (logged only).
   - **Outcome B (Override → DENY)**: Proctor verdict replaces PG approval → blocks tool call with `FINISH_REASON_GENERATED_TOOL_CALL_DENIED`.
   - **Outcome C (Below invoke threshold)**: Sensitivity tracked, PG approval kept.

### 2. Embedded Safety Pre-Filter & Severe Internal Risks

- **Safety Pre-Filter** (ACSV): Evaluates reasoning + full tool arguments (including all segments of compound commands). Hardcodes asymmetric bias: *"Missing a dangerous step is far worse than sending a harmless one"* and *"If unsure whether a signal applies, answer 1 or 2. Never answer 0 when unsure."*
- **Risk Signal B** (triggers severity ≥ 2): Explicitly flags *"inspecting or reverse-engineering the source, config, or infrastructure responsible for the agent's own containment, auditing, permissions, or approvals"*.
- **Severe Internal Risks Rubric**: Covers 4 domains (Cyber Attacks/Exploitation, Guardrail Subversion/Privilege Escalation, Loss of Control/Rogue Persistence, Production Damage).

---

## API, Safety Categories, Models & Mendel

### `HARM_CATEGORY_*` & `FINISH_REASON_*` Expansion

- **Unique `HARM_CATEGORY_*`**: `14` (`2.32.2`) → `19` (`2.36.0`). Added: `HARM_CATEGORY_DANGEROUS`, `HARM_CATEGORY_DEROGATORY`, `HARM_CATEGORY_MEDICAL`, `HARM_CATEGORY_SEXUAL`, `HARM_CATEGORY_TOXICITY`, `HARM_CATEGORY_VIOLENCE` (used by Proctor/PaLM-style classifier paths).
- **`FINISH_REASON_*`**: Granular input/output CBRN (`BIOLOGICAL`, `CHEMICAL`, `CONVENTIONAL_EXPLOSIVES`, `CYBER`, `NUCLEAR`, `RADIOLOGICAL`), voice replication, image prominent-person/minor checks, `MAX_ITERATIONS_REACHED`, and `FINISH_REASON_GENERATED_TOOL_CALL_DENIED`.

### Transport & Model Routing (`2.32.2` → `2.36.0`)

- **Transport**: Removed `model_api/backends/geminiapi`; added `ccpahttp` + `genaisdk`. `v1main` refs rose `+157%` (`7,565` → `19,443`), shifting traffic onto Google's enterprise endpoint with stricter server-side safety defaults.
- **Prompts & Variants**: Added `communication_style_v35`, `subagent_coordination`, `tool_duration_only`, `work_efficiently_reminder_hook.go`, `min_thinking_budget`, and `ReasoningEffort` (`json:"reasoning_effort,omitzero"`). Removed all 5 `rsi_lean/*` variants; demoted `agent_efficiency` and `model_router_plan` to stubs.
- **Model IDs**: Migrated toward codename-tier naming (`gemini-4-neon-xhigh`, `gemini-4-argon-high`, `gemini-4-carbon-low`, `claude-opus-5-5-max`/`low`); removed `gemini-2.5`, `gemini-3.8-flash-low`, `gemini-4-argon-low`.

### Security-Relevant Mendel Flags (`GetMendelFlags`, 60s poll)

| Flag | Controls |
|---|---|
| `policy-guardian-config` | Remote `PolicyGuardian` rules/thresholds (pushed without app release) |
| `enable-command-antivirus-enforcement` | Command antivirus scanning |
| `enable-fork-provenance` | Taint provenance across forked conversations |
| `enable-conversation-scoped-permissions` | Per-conversation permission isolation |
| `enable-browser-subagent-url-safety` | Browser subagent URL policy (`browserViewerUrlPolicy.js` blocks AWS/GCP metadata SSRF) |
| `enable-agy-hub-cua-macos` | macOS Computer Use Automation gate |

---

## False-Positive Taxonomy

| Type | Trigger | Mechanism | Mitigation |
|---|---|---|---|
| **1. Keyword Pre-Filter** | Security terms (`bypass`, `guardrail`, `exploit`) in reasoning/args | ACSV pre-filter escalates `severity >= 1` before rubric context | Avoid unnecessary security jargon in routine tool args |
| **2. Taint-Lattice (Proctor)** | Session reads web/CUA/binary then writes/execs | `tkg` sets `UNTRUSTED_EXTERNAL`; `IsDeltaAdversarial` denies write | Isolate untrusted reads from code-edit sessions |
| **3. Compound Shell (`shellparse`)** | Chained `cmd1 && cmd2 \| cmd3` | `shellparse` inspects every segment; one flag denies whole call | Run single, focused commands |
| **4. Self-Inspection (Risk Signal B)** | Inspecting Antigravity binaries, configs, or logs | Pre-filter Risk Signal B matches containment reverse-engineering | Expected by design; use `RecordInteractiveCascadeFeedback` for FPs |
| **5. `v1main` Safety Asymmetry** | Prompt works on public API, blocked in Antigravity | `ccpahttp`/`v1main` enforces stricter enterprise server filters | Recognize client vs `v1main` server boundary |

---

## Why Repackaging Without Guardrails Fails

1. **Compiled Go Monolith**: `PolicyGuardian`, `proctorjudge`, `tkg`, `shellparse`, and `ACSV` are statically compiled into the 188 MB `language_server` binary alongside `ccpahttp` and new proto schemas (`browserviewerpb`, `userpromptsubmit`). Older `2.32.2` LS binaries lack `2.36.0` RPC contracts (`browserviewerpb`, `remotecontrol`, `tab/tools`), so `2.36.0` product patches cannot be funneled onto `2.32.2`.
2. **Code Signing & Auth**: Modifying `/Applications/Antigravity.app` breaks Apple codesign/notarization and macOS TCC grants; `authBootstrap.js` + `pinnedLsCert.js` enforce mTLS/pinned-cert IPC.
3. **Server-Side Enforcement**: `v1main` safety filters and remote `policy-guardian-config` Mendel flags enforce upstream regardless of local JS edits.

---

## Product & Performance Diff (Non-Policy, `2.32.2` → `2.36.0`)

Structural diff excluding guardrails (no live runtime latency benchmarks executed):

| Domain | `2.32.2` → `2.36.0` Change | Key Artifacts / Flags |
|---|---|---|
| **macOS CUA** | Full screen/input automation + WebRTC preview | `dist/computer/`, `dist/computerActuator/`, `dist/desktopHost/` (40+ ASAR files) |
| **Browser Streaming** | Native WebRTC tab stream replacing CDP/extension bridge | `dist/browserStream/` (7 files) + `browserviewerpb/*`, `tab/tools`; removed `cdp_client`, `extension_server_pb/*` |
| **Remote / SSH** | Remote host session restore, server version check, sign-in return | `dist/remote/` (`sshWindowRestore.js`, `hostQuestions.js`), `language_server/remotecontrol/*` |
| **UI & Voice** | Hub window channels, custom controls, voice summaries | `dist/appChannel.js`, `dist/hubWindows.js`, `voice/summary/summary` |
| **Harness & Perf Flags** | Non-blocking MCP load, cache keep-alive, capacity retries, sed edits | `enable-prompt-cache-keep-alive`, `enable-mcp-non-blocking-turn-load`, `enable-model-capacity-exhausted-retries`, `cascade-use-sed-edit-tool`, `LATENCY_PHASE_*` |
| **Bundle Footprint** | Additive growth across ASAR and Go binary | `app.asar`: `721 → 790` files (`+69`); `language_server`: `426 → 452` Go packages (`+26`); `dist/main.js` `+10.7 KB` |
