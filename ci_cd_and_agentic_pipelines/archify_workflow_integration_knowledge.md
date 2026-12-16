# Archify & Archify-PR Workflow Integration

> **Domain:** `ci_cd_and_agentic_pipelines`
> **Source:** [tt-a1i/archify](https://github.com/tt-a1i/archify) (v3.3.5, Apache-2.0)
> **Installed:** 2026-12-15

## Overview

Archify provides validated, interactive standalone HTML diagrams, repository-backed Architecture Diagnosis, 4-style one-page Explainers, and PR/MR visual walkthroughs (`archify-pr`) for Antigravity.

## Installation Baseline

- **Scope:** Global (`--global --copy`) for `antigravity`
- **Install command:**
  ```bash
  npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent antigravity --global --copy --yes
  ```
- **Installed paths:**
  - `~/.gemini/config/skills/archify` (511 files)
  - `~/.gemini/config/skills/archify-pr` (4 files)
- **Verification:**
  ```bash
  node ~/.gemini/config/skills/archify/bin/archify.mjs doctor
  ```
  - Verified on `Node.js v26.11.1` (28/28 checks passing: all 10 diagram renderers/schemas/examples, Explainer runtime, Story playback assets, visual-check, and atomic output safety).

## Capabilities & Usage

| Capability | Trigger / Usage | Output |
|---|---|---|
| **10 Diagram Types** | Ask for `architecture`, `workflow`, `sequence`, `dataflow`, `lifecycle`, `erd`, `class`, `tree`, `timeline`, or `waterfall` | Explorable standalone HTML (dark/light themes, SVG/PNG/WebM export) |
| **Code Analysis** | Ask to map or diagnose a repository | Dependency star map, coupling analysis, and refactoring scope |
| **One-Page Explainers** | Ask to *"answer as one page"* or *"build an explainer"* | Conclusion-first 4-style HTML page with synchronized diagram walkthroughs |
| **PR / Branch Walkthroughs** | Invoke `archify-pr` or ask for a visual PR/diff walkthrough | Camo-safe dual-theme story or static diagrams for branch/PR changes |
