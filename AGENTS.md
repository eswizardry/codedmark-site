# codedmark-site — Company Website (`https://codedmark.com/`)

> Single source of truth for Antigravity, Claude Code, Codex, and Gemini CLI (`CLAUDE.md` and `GEMINI.md` symlink here). Org governance (`~/CodeDMark/codedmark-org/AGENTS.md`) overrides on conflict.

## 1. Stack & Commands

Static company site built with **Astro 5 + Tailwind CSS 3 + TypeScript** (`@astrojs/sitemap`).

```bash
npm run dev
npm run check
npm run build
```

## 2. Brand & Copy Rules

- **Official Brand Identity v4:** `#1A1A1C` background, `#FFFFFF` `<`, `#3DBA6B` checkmark (`public/favicon.svg`, `codedmark-ops/03-brand/logo/V4/`).
- **SEO:** Every page must declare a canonical URL and per-page `og:url`.
- **Copy:** Plain-spoken, human, zero em-dashes, no AI slop. CodeDMark is not VAT-registered (never claim `ใบกำกับภาษี`).
- **Deploy:** Never deploy manually; merge via PR to `main` after `npm run check && npm run build` passes and Bancha approves production changes.
