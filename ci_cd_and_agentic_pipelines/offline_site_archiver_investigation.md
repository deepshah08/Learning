# Offline Site Archiver & Content Gap Audit — Investigation Journey

> **Context**: Session log covering the GeeksforGeeks OS archive diff, missing article integration (`d719904`), Engineering Atlas authenticated full-site archival, bug fixes, and extraction of the reusable `offline-site-archiver` CLI skill.
> **Date**: 2027-01-02
> **Status**: Completed & Verified

---

## 1. Initial Request & Pivot: GFG OS Tutorials

- **Goal**: Scrape GeeksforGeeks Operating Systems tutorials offline.
- **Discovery 1 (`__NEXT_DATA__`)**: Live `https://www.geeksforgeeks.org/operating-systems/` redirected (HTTP 307) to `.../operating-systems/operating-systems/` (HTTP 200, 253 KB). All structured curriculum data (`postDataFromWriteApi.post_content` and `articleLeftbarData`) was embedded cleanly inside `<script id="__NEXT_DATA__">` (147 KB JSON), giving 67 body links + 29 leftbar items (74 unique non-course/non-quiz-corner links).
- **Pivot**: User recalled an existing offline tutor on GitHub. Audit found:
  - `deepshah08/a2z` (`topics/os-fundamentals/`): 29-chapter interactive canvas field guide synthesized from OSTEP/Tanenbaum/xv6 (no GFG scrape).
  - `deepshah08/antigravity_projects/OfflineTutor/data_buffer/gfg/os/`: **138 existing `.txt` files** covering GFG OS (plus 13 sibling topics).
  - `~/.offline_tutor/knowledge_graph.gml`: 6-node ML/LLM graph only.

## 2. GFG OS Diff & Integration

- Diffed all **74 live GFG OS links** against the 138 files in `OfflineTutor/data_buffer/gfg/os/`.
- **Initial fuzzy flags (7)**: 6 were exact matches already present under slightly shorter filenames (`System_Call`, `Dispatcher_vs_Scheduler_in_OS`, `Solutions_to_Process_Synchronization_Problems`, `User_Level_vs_Kernel_Level_Threads`, `Spooling_vs_Buffering`, `Quiz_about_OS_Input_Output_Systems`).
- **True missing article (1)**: `Page Replacement Algorithms` (`https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/`).
- **Resolution**: Fetched via `__NEXT_DATA__`, saved locally to `~/Desktop/OfflineTutor/data_buffer/gfg/os/Page Replacement Algorithms in Operating Systems.txt` (5,067 chars), and committed directly to `deepshah08/antigravity_projects` at `OfflineTutor/data_buffer/gfg/os/Page_Replacement_Algorithms_in_Operating_Systems_-_GeeksforGeeks.txt` (commit **`d719904`**). GFG OS parity: **74/74**.

## 3. Engineering Atlas Archival (`engineering-atlas.in`)

### Phase A: Unauthenticated Public Pass (`/system-design/`)
- Initial pass respected `section.paywall` gates strictly and captured **191 / 206** pages (65 full free, 126 free previews, 51/51 images, 3,729 rewritten links, ~22.5 MB).
- 15 pages failed during burst concurrency (`max_workers=5`) even though spot checks returned HTTP 200.

### Phase B: Authenticated Full-Site Pass (All 8 Tracks)
- User confirmed paid membership with exported cookies in `~/Downloads/engineering-atlas.in_cookies (1).json` (`ea_session`, `ea_auth`, `cf_clearance`, valid through `2027-01-27`).
- Verification probe confirmed `paywall_sections=0` on both `core-concepts/scalability/` (21 KB → 36 KB text) and `api-design/` (35 KB → 71 KB text).
- Discovered **887 content URLs** in `sitemap.xml` across 8 tracks (`java`: 431, `system-design`: 244, `lld`: 157, `articles`: 29, `career-guide`: 11, `distributed-systems`: 7, `backend`: 5, `ai`: 3).
- Bulk run (`max_workers=3`, jitter `0.18–0.42s`) completed in `4m16s`: **880 / 887 pages**, **323 / 323 images (0 failed)**, **15,726 rewritten links**, 737 full + 143 marked preview.

## 4. Bugs Diagnosed & Fixed

1. **Trailing-slash corruption on `.html` URLs (7 failures)**
   - **Issue**: `...concurrency-multithreading.html/` and 6 other `.html` URLs failed even on retry.
   - **Root Cause**: `normalize_url()` unconditionally appended `/` to paths without checking for file extensions.
   - **Fix**: Updated `normalize_url()` to skip trailing `/` when the path matches `r"\.[a-z0-9]{1,5}$"`. All 7 `.html` URLs recovered (HTTP 200).
2. **Soft unauthenticated fallback under concurrency (58 false previews)**
   - **Issue**: 143 pages still contained `section.paywall` during the concurrent run, yet spot-checking `networking/api-gateway/` returned `paywalls=0`.
   - **Root Cause**: Burst concurrency occasionally triggered a soft unauthenticated response on the origin.
   - **Fix**: Executed a sequential retry pass (`0.15s` spacing) across all 143 preview-flagged pages. **58 newly unlocked**; final tally: **802 full unlocked**, **85 genuinely gated** (separate pass tier — left as honest previews).

## 5. Generalization into Reusable Skill

- Extracted the hardened scraper into a single-file CLI at `~/.gemini/config/skills/offline-site-archiver/scripts/offline_archiver.py` (with `auto` sitemap→crawl discovery, `__NEXT_DATA__` fast path, `--cookies`, `--include-prefix`, `--exclude`, `--content-selector`, `--paywall-selector`, and extension-safe URL normalization).
- Registered skill docs at `~/.gemini/config/skills/offline-site-archiver/SKILL.md`.
- Verified syntax and `--help` output cleanly.

## 6. Privacy & Copyright Boundary

- **No raw cookies, tokens, or paid copyrighted course content** were committed to `deepshah08/Learning` (public repository). Only pipeline architecture, non-sensitive statistics, and the GFG OS parity commit reference are synced upstream.
