# Hyoju Cheong — Product Managing to Agentic Coding

Portfolio of Hyoju Cheong: Product Manager at NAVER and agentic engineer.
One narrative in three chapters — **product sense** (pricing, GTM, $25M+ revenue moved)
→ **technical depth** (datasets, model pipelines, camera ISPs taken apart by hand)
→ **agentic coding** (AI agents designed, orchestrated, and shipped into production).

The site itself is part of the argument: spec'd like a PM, built by orchestrating
coding agents — no frameworks, no build step.

Live site: _to be set up on GitHub Pages_

## Structure

```
.
├── index.html                  # Main portfolio (book spread, hash-routed pages)
├── content/main.json           # All copy — 4 languages, key-first, CMS-editable
├── admin/                      # Decap CMS admin
├── cloudflare-worker/          # OAuth proxy for the CMS
└── reports/                    # Individual project reports
```

## Sections

- **Work** — the book spread, filterable by chapter: Highlights · AI Products · Data & Models · Commercial · Agentic Systems
- **About** — the PM-to-agentic-coder arc in two paragraphs
- **Agentic Lab** — agents designed, orchestrated, and shipped solo (Tomato Dashboard, World Cup alert, STR generator, …)
- **Joy** — off the clock

## Languages

English · 한국어 · 日本語 · Español — toggled via the top-right language picker.
Auto-detects visitor country IP (ipapi.co) and falls back to `navigator.language`.

## Tech

Static HTML + CSS + vanilla JS. No build step. Content externalized to
`content/main.json` (single-file i18n), editable three ways: directly in git,
through the Decap CMS admin, or via the inline editor (⌘/Ctrl+Shift+E) that
commits straight to GitHub. Deployable as-is to GitHub Pages, Netlify, Vercel,
or any static host.
