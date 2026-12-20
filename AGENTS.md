# Blog Maintenance Guide (for Coding Agents)

This repository is Wizmann's personal blog (`https://wizmann.top/`), built with **Hugo** and the **Anubis2** theme (`themes/anubis2`, Git Submodule). Zero Node.js / Python / Go runtime dependencies.

## Hard Rules

1. **Never edit files inside `themes/anubis2/`**. All customization must stay in `hugo.toml` or `assets/css/custom.css`.
2. **Never delete historical `aliases`** on migrated posts; they preserve legacy `/<slug>.html` URLs.
3. **Keep `draft: true` on unfinished posts**; production builds exclude drafts.
4. **Always verify with Hugo before committing**:
   ```bash
   hugo --gc --minify
   ```

## Repository Layout

- `hugo.toml` — Site & theme configuration (`[params.anubis2]`, menus, Goldmark math passthrough, Chroma highlight).
- `assets/css/custom.css` — Minimal CSS overrides (wider `.container`, CJK line-height).
- `content/posts/` — Blog articles (`<slug>.md` or page bundle `<slug>/index.md`).
- `static/statistics/` — Static assets & downloads served at `/statistics/...`.
- `static/CNAME` — Custom domain (`wizmann.top`) for GitHub Pages.
- `themes/anubis2/` — Pinned Git Submodule (read-only).
- `.github/workflows/static.yml` — GitHub Pages CI (pinned Hugo binary version).

## Post Front Matter Schema

Create new posts with `hugo new content posts/<slug>.md` or follow:

```yaml
---
title: "文章标题"
date: 2026-12-20T15:00:00+08:00
slug: "post-slug"
tags:
  - C++
  - Algorithm
draft: false
math: false        # Set true only if the post uses LaTeX ($...$, $$...$$, \(...\), \[...\])
summary: ""        # Optional custom summary
---
```

## Common Commands

- Local preview (including drafts): `hugo server -D`
- Production build check: `hugo --gc --minify`
- Clone with theme submodule: `git submodule update --init --recursive`
