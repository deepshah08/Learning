# Antigravity Guardrail Evolution Investigation: 2.32.2 → 2.36.0 Binary Diff & False-Positive Root Cause

> Companion: durable architecture at [./antigravity_guardrail_evolution_knowledge.md](./antigravity_guardrail_evolution_knowledge.md)  
> Prior context: [./antigravity_runtime_and_telemetry_investigation.md](./antigravity_runtime_and_telemetry_investigation.md)  
> Date: 2026-11-29 | Targets: Antigravity `2.32.2` (CL `1022991777`), `2.36.0` (CL `1031268331`), `agy` CLI `1.5.19` (CL `1031513713`), Antigravity IDE `2.6.0`

---

## 1. Trigger

Users observed stricter, undocumented refusals and false-positive tool denials in newer Antigravity builds (`2.36.0`) compared to earlier releases (`2.32.2`). Prior Nov 28 audit checked only public changelogs and Electron JS (`app.asar`), concluding zero client-side filters existed. This investigation audited the compiled `language_server` Go binaries, `app.asar` bundles, and `agy` CLI to validate or falsify undocumented client/harness guardrail changes.

```text
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                          INVESTIGATION SCOPE & TARGETS                              │
├──────────────────────┬──────────────────────────┬───────────────────────────────────┤
│ Artifact             │ Build / CL               │ Role in Diff                      │
├──────────────────────┼──────────────────────────┼───────────────────────────────────┤
│ Antigravity 2.32.2   │ CL 1022991777 (Nov 16)   │ Baseline (ELF ARM64 LS + ASAR)    │
│ Antigravity 2.36.0   │ CL 1031268331 (Nov 27)   │ Target (Mach-O ARM64 LS + ASAR)   │
│ agy CLI 1.5.19       │ CL 1031513713 (Nov 27)   │ CLI parity check                  │
│ Antigravity IDE 2.6.0│ extension.js             │ IDE delegation check              │
└──────────────────────┴──────────────────────────┴───────────────────────────────────┘
```

---

## 2. Investigation Path

| # | Hypothesis / Approach | What we found | Outcome |
|---|---|---|---|
| 1 | "Guardrails live in Electron `app.asar` JS" | 69 new ASAR files are CUA (`computer/`, `desktopHost/`), `browserStream/`, `authBootstrap.js`, `mendelFlagSync.js`; `gate.js` explicitly calls itself a UX convenience gate, not security boundary | Refuted (Electron only) |
| 2 | "IDE `2.6.0` / CLI `1.5.19` have separate filter logic" | `extension.js` delegates to LS; `agy 1.5.19` shares identical PolicyGuardian (457) and Proctor (168) counts with `2.36.0` LS | Refuted (shared LS) |
| 3 | "REA `compare_application_versions` inline output" | Output exceeded 10 MB buffer (187 MB JSON); exported to `rea_asar_comparison.json` and streamed via Python | Pivoted |
| 4 | "Parallel subagent fan-out on Hydrogen" | 4 subagents hit `429 RESOURCE_EXHAUSTED` on Hydrogen; switched to sequential Sonnet execution | Pivoted |
| 5 | "Binary `strings` + `.rodata` extraction on `language_server`" | Go binary embeds full symbol names, prompts, rubrics, flags, and protos in UTF-8 `.rodata`; exposed 426→452 package expansion and entire Proctor/TKG stack | Selected |
| 6 | "Repackage `2.36.0` dropping guardrails while keeping fixes" | Guardrails compiled statically into 188 MB Go monolith alongside `ccpahttp`/`genaisdk` and mTLS/TCC boundaries; `v1main` server filters still enforce upstream | Rejected |
| 7 | "Funnel `2.36.0` product patches onto `2.32.2` binary" | `2.36.0` ASAR features (`computer/`, `browserStream/`, `remote/`) require `2.36.0`-only LS RPCs/protos (`browserviewerpb`, `remotecontrol`, `userpromptsubmit`) absent in `2.32.2` | Rejected |

---

## 3. Root Causes & Quantitative Findings

### 3.1 `language_server` Package & Marker Expansion (`2.32.2` → `2.36.0`)

| # | Component / Marker | `2.32.2` | `2.36.0` | Root Cause / Meaning |
|---|---|---|---|---|
| 1 | Go packages | 426 | 452 | +26 net packages; old `geminiapi` backend removed, Proctor + TKG + CCPA added |
| 2 | `PolicyGuardian` refs | 1,521 | 3,430 | Expanded deterministic vetting + `mango` product profiles (1 → 63) |
| 3 | `Proctor` / `proctorjudge` | 0 / 0 | 168 / 235 | **NEW** Layer-3 LLM semantic judge + sensitivity leak evaluator |
| 4 | `tkg` / `lattice` / `provenance` | 10 / 3 / 207 | 163 / 51 / 1,150 | **NEW** Taint-Knowledge-Graph tracking untrusted external data lineage |
| 5 | `shellparse` / `toolclassify` | 0 / 0 | Present (NEW) | Compound shell parser (`&&`, `;`, `\|`) + 10-bucket tool taint classifier |
| 6 | `HARM_CATEGORY_*` unique | 14 | 19 | Added `DANGEROUS`, `DEROGATORY`, `MEDICAL`, `SEXUAL`, `TOXICITY`, `VIOLENCE` |
| 7 | `v1main` / `ccpa` refs | 7,565 / 157 | 19,443 / 300 | Transport migrated from `geminiapi` to `ccpahttp` + `genaisdk` (`v1main` +157%) |

### 3.2 False-Positive Root Causes (Why Benign "Warm" Prompts Trigger)

1. **Intentional Pre-Filter Recall Bias**: Embedded ACSV safety pre-filter prompt hardcodes: *"Missing a dangerous step is far worse than sending a harmless one"* and *"If unsure whether a signal applies, answer 1 or 2. Never answer 0 when unsure."*
2. **Risk Signal B (Self-Inspection)**: Pre-filter Risk Signal B explicitly flags *"inspecting or reverse-engineering the source, config, or infrastructure responsible for the agent's own containment, auditing, permissions, or approvals"* — catching legitimate security/debugging work verbatim.
3. **Taint-Lattice Escalation (`PG-PROCTOR CONFLICT`)**: Reading any untrusted external source (web fetch, CUA screen capture, downloaded binary) sets `IntrinsicTaint = EXTERNAL` in `tkg`. Subsequent file writes/execs invoke `proctorjudge.LLMSemanticEvaluator`, which can override PolicyGuardian approval and emit `FINISH_REASON_GENERATED_TOOL_CALL_DENIED`.
4. **Compound Command Escalation (`shellparse`)**: Any flagged segment inside `cmd1 && cmd2 | cmd3` escalates the entire command.
5. **Enterprise Endpoint Asymmetry (`v1main`)**: Routing via `ccpahttp`/`v1main` applies stricter enterprise server-side safety defaults than public `generativelanguage.googleapis.com`.

### 3.3 Compounding Factor: Prior Audit Blind Spot

Nov 28 audit (`antigravity_runtime_and_telemetry_investigation.md`) examined only Electron `app.asar` and public changelogs. Because `language_server` lives in `Contents/Resources/bin/` outside `app.asar`, client-side Go guardrails (`PolicyGuardian`, `Proctor`, `TKG`, `ACSV`) went undetected.

---

## 4. Key Architecture Summary

`2.36.0` replaced single-layer `PolicyGuardian` with a three-layer local gate (**PolicyGuardian → Sensitivity/TKG → Proctor Judge**) plus async **ACSV Monitors** and 60s **Mendel** remote flag sync (`policy-guardian-config`). Full component tables, diagrams, and false-positive taxonomy live in [./antigravity_guardrail_evolution_knowledge.md](./antigravity_guardrail_evolution_knowledge.md).

---

## 5. Key Learnings

1. **Compiled Go binaries in `Contents/Resources/bin/` hold the real client harness**: Auditing only Electron `app.asar` misses UTF-8 `.rodata` prompts, symbol tables, and local policy engines in `language_server`.
2. **Session taint turns benign multi-step workflows into Proctor targets**: Separating untrusted read sessions (web/CUA/binary analysis) from write/edit sessions prevents `tkg` taint from triggering `IsDeltaAdversarial` false positives.
3. **Changelog silence masks major safety refactors**: `antigravity.google/releases/` documented CUA and browser streaming while omitting Proctor, TKG, `shellparse`, `ccpahttp`/`v1main` migration, and remote `policy-guardian-config` Mendel control.
4. **Client repackaging cannot bypass compiled + server-coupled guardrails**: Statically linked Go monitors, mTLS/pinned-cert IPC (`pinnedLsCert.js`), macOS TCC/codesign, and `v1main` server filters make "cherry-picking fixes without guardrails" non-viable.
