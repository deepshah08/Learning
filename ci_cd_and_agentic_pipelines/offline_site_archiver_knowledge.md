# Offline Site Archiver — Architecture & Knowledge Reference

> **Context**: Single Source of Truth (SoT) for the reusable `offline-site-archiver` CLI skill, GFG OS archive parity status, and local Engineering Atlas offline mirror architecture.
> **Last Verified**: 2027-01-02
> **Status**: Active / Production

---

## 1. Architecture & Components

| Component | Location | Purpose |
| :--- | :--- | :--- |
| **Reusable CLI** | `~/.gemini/config/skills/offline-site-archiver/scripts/offline_archiver.py` | Plug-and-play site-to-offline archiver (`HTML` + `Markdown` + local images + rewritten links) |
| **Agent Skill** | `~/.gemini/config/skills/offline-site-archiver/SKILL.md` | Discovery guide, flag contract, and operational rules for future sessions |
| **GFG OS Archive** | `deepshah08/antigravity_projects` → `OfflineTutor/data_buffer/gfg/os/` | 139 `.txt` files (74/74 live curriculum parity as of commit `d719904`) |
| **OS Visual Guide** | `deepshah08/a2z` → `topics/os-fundamentals/` | 29-chapter interactive canvas field guide (offline-ready, zero build step) |
| **Engineering Atlas Mirror** | Local scratch only: `~/.gemini/antigravity/scratch/engineering-atlas-offline/` | Authenticated personal mirror (887/887 pages, ~116.5 MB; **not pushed to GitHub**) |

---

## 2. CLI Contract (`offline_archiver.py`)

```bash
# Public docs / tutorial site (auto: sitemap.xml -> BFS crawl fallback)
python3 -u ~/.gemini/config/skills/offline-site-archiver/scripts/offline_archiver.py \
  --url https://example.com/docs/ \
  --out ./example-offline

# Authenticated paid site using exported JSON cookies (never logged or saved)
python3 -u ~/.gemini/config/skills/offline-site-archiver/scripts/offline_archiver.py \
  --url https://site.com/ \
  --cookies ~/Downloads/site_cookies.json \
  --include-prefix /guide/ \
  --workers 3 --delay 0.25 \
  --out ./site-offline
```

### Standard Output Layout
```text
<out>/
├── html/
│   ├── index.html                  # Searchable portal (dark/light mode)
│   └── <section>/<slug>.html       # Clean HTML with local image & relative link rewrites
├── md/
│   └── <section>/<slug>.md         # ATX Markdown mirror with source provenance header
├── assets/images/<sha1>.<ext>      # Deduplicated local image cache
├── README.md                       # Summary counts & portal link
└── manifest.json                   # Stats, failed_urls, and per-page full/partial status
```

### Key Flags
- `--discover {auto,sitemap,crawl}`: prefers `/sitemap.xml`, falls back to same-origin BFS crawl.
- `--include-prefix` / `--exclude`: repeatable path-prefix and substring filters.
- `--content-selector`: CSS selector override (defaults to `__NEXT_DATA__` `post_content` → `<article>` → `<main>`).
- `--paywall-selector`: CSS selector (default `section.paywall`) to label gated previews honestly without bypassing.
- `--workers` (default `3`) & `--delay` (default `0.2`): polite jittered concurrency plus automatic sequential retry pass.

---

## 3. Verified Archive Snapshots (2027-01-02)

### A. GeeksforGeeks OS (`OfflineTutor/data_buffer/gfg/os/`)
- **Parity**: **74 / 74** live curriculum links covered (`Page Replacement Algorithms` added via commit `d719904`).
- **Format**: Plain `.txt` corpus (139 files including quizzes, GATE PYQs, interview Qs, and some legacy nav pages).

### B. Engineering Atlas (Local Only — `engineering-atlas-offline/`)
- **Total**: **887 / 887** pages (**0 failed**), **323 / 323** images (**0 failed**), **15,726** internal links rewritten.
- **Breakdown**: **802** full unlocked pages · **85** gated preview pages (separate pass tier on origin).
- **Disk Footprint**: `html/` 86 MB · `md/` 24 MB · `assets/` 6.5 MB (**~116.5 MB total**).
- **Tracks (8)**: `system-design`, `lld`, `java`, `distributed-systems`, `backend`, `ai`, `articles`, `career-guide`.

---

## 4. Known Quirks & Resolved Rules

- **Extension-Safe URL Normalization**: Never append a trailing `/` to URLs ending in file extensions (`.html`, `.htm`). Check `r"\.[a-z0-9]{1,5}$"` before appending `/`.
- **Concurrency Soft Fallbacks**: Authenticated sites can return unauthenticated preview HTML under burst concurrency while still returning HTTP 200. Keep `--workers` low (`2–4`) and run a sequential retry pass on any `is_preview=True` pages to verify server-side access.
- **Secret & Copyright Hygiene**: Never log, commit, or embed cookie values in outputs. Never push paid third-party course archives to public GitHub repositories (`deepshah08/Learning`, `deepshah08/antigravity_projects`).

---

## 5. References & Cross-Links
- [Offline Site Archiver Investigation Journey](offline_site_archiver_investigation.md)
- [Offline Knowledge Center PWA & Scraping Pipeline](OFFLINE_KNOWLEDGE_PWA_PIPELINE.md)
- [GFG OS Missing Article Commit (`d719904`)](https://github.com/deepshah08/antigravity_projects/commit/d719904)
- [A2Z OS Fundamentals (`deepshah08/a2z`)](https://github.com/deepshah08/a2z)
