# Blog Maintenance Guide (for Coding Agents)

This repository is Wizmann's personal blog (`https://wizmann.top/`), built with **Hugo** and the **Anubis2** theme (`themes/anubis2`, Git Submodule). Zero Node.js / Python / Go runtime dependencies.

## Hard Rules

1. **Never edit files inside `themes/anubis2/`**. All customization must stay in `hugo.toml`, `assets/`, or site-level `layouts/` overrides.
2. **Never delete historical `aliases`** on migrated posts; they preserve legacy `/<slug>.html` URLs.
3. **Keep `draft: true` on unfinished posts**; production builds exclude drafts.
4. **Fact-check before publishing**: Avoid introducing factual, mathematical, or code errors. If an original source itself has an error or dubious claim, verify it, explicitly point it out, and cite supporting evidence.
5. **Always verify with Hugo before committing**:
   ```bash
   hugo --gc --minify
   ```

## Repository Layout

- `hugo.toml` — Site & theme configuration (`[params.anubis2]`, menus, Goldmark math passthrough, Chroma highlight).
- `assets/css/custom.css` — Minimal CSS overrides (wider `.container`, CJK line-height).
- `assets/images/` & `assets/statistics/` — Blog post images (WebP / GIF) processed by Hugo's built-in `libwebp` via `layouts/_markup/render-image.html`.
- `layouts/` — Site-level Hugo template overrides (e.g., `layouts/_markup/render-image.html` for automatic WebP compression & lazy loading, `layouts/_partials/feat-comments/disqus.html` for legacy Pelican Disqus identifiers).
- `content/posts/` — Blog articles (`<slug>.md` or page bundle `<slug>/index.md`).
- `static/statistics/` — Non-image static downloads (`.3mf`, `.f3d`, etc.) served at `/statistics/...`.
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
- LAN preview for remote devices / T3 Preview panel: `hugo server -D --bind 0.0.0.0 --port 1313 --baseURL http://192.168.31.9:1313/ --appendPort=false` (saved in T3 project script **Preview Blog (LAN)**)
- Production build check: `hugo --gc --minify`
- Clone with theme submodule: `git submodule update --init --recursive`

## Image & Asset Optimization

1. **Host images locally, never external hotlinks**: Store post images inside `assets/images/<slug>/` (referenced as `/images/<slug>/...`) or inside a Hugo page bundle (`content/posts/<slug>/`). Do **not** hotlink `raw.githubusercontent.com` or third-party image hosts—local assets avoid slow redirects and dead links.
2. **Automatic WebP compression via Hugo**: `layouts/_markup/render-image.html` uses Hugo's built-in `libwebp` (no external tools required) to automatically:
   - Resize raster images wider than **1600px** down to `1600px` (never upscaling);
   - Convert PNG/JPEG/BMP/TIFF to **WebP (`q80`)** whenever the WebP output is smaller (animated `.gif` files are preserved untouched);
   - Emit intrinsic `width`/`height` attributes plus `loading="lazy" decoding="async"`.
3. **Keep the Git repository lean**: Prefer committing already-compressed **WebP** images (max width `1600px`, target ≤ `300 KB` per image) instead of multi-megabyte raw screenshots. When adding raw `.png`/`.jpg` screenshots, either pre-convert to WebP or copy Hugo's generated WebP from `public/` back into `assets/` and update the Markdown path to `.webp`.
4. **Non-image downloads**: Keep binary downloads (`.3mf`, `.f3d`, `.pdf`, etc.) in `static/statistics/` so they are served as-is at `/statistics/...`.

## Writing Style Guide (Wizmann Voice)

> **First Principle — Respect Readers' Attention (珍惜读者的注意力)**: Human attention is as scarce as an LLM context window. Every section, chart, and sentence must earn its place: lead with the takeaway (总分结构), let visuals carry comparisons instead of text walls or redundant tables, never recite numbers that are already clearly labeled on the adjacent chart, and cut any setup, repetition, or disclaimer that does not directly help the reader make sense of the conclusion.

All new posts and AI-assisted drafts/rewrites **must** follow Wizmann's authentic technical writing style (modeled on classic posts such as `paxos-raft-pecifica[0..2].md`, `azure-storage-made-simple.md`, `bw-tree.md`, `paper-wisckey.md`, `bbr-intro.md`, `raft-lab-mit-6.824.md`, and `cpp-type-erasure-and-std-function.md`).

### Core Voice & Tone

1. **Problem-first openings, no grandstanding**: Start directly with a concrete engineering observation, real measurement, paper/code context, or a plain analogy (e.g., comparing TCP vs UDP throughput on a cross-region link, or explaining Paxos via neighbors bidding on a parking spot). Never open with macro cliches like “在当今……快速发展的背景下” or “本文将深入剖析以下主题：……”.
2. **Plain-spoken engineer prose ("白话技术")**: Write as if explaining an idea to a fellow engineer over coffee—direct, clear, and flowing in natural paragraphs with varied sentence length. Follow the rhythm: *intuition / concrete example → actual mechanism / code / math → mapping back to formal terminology*.
3. **Keep English technical terms natural**: Retain standard English terms (`throughput`, `append-only`, `goodput`, `bloom filter`, `lock contention`, etc.) instead of forcing stiff translations; add brief Chinese glosses in parentheses only when genuinely helpful.
4. **Independent judgment & restrained wit**: Show real engineering perspective. Use blockquotes `>` or brief parenthetical asides to express skepticism, caveats, or dry humor (e.g., questioning an assumption in a paper, noting “这里不展开”, “见仁见智”, “不要问我为什么知道”). Keep it dry and understated—avoid early-blog profanity, and avoid forced memes or preachy aphorisms.
5. **Natural endings**: End when the technical point is done—a short practical takeaway, open question, or reference links is enough. Do not write textbook wrap-ups (“总而言之，通过本文你已经掌握了……”).

### Structure & Formatting Rules

- **Cluster core insights & design tricks (先定文章重点，核心信息点集中呈现)**: Before writing or rewriting, identify the post's core technical takeaways and non-obvious design tricks ("设计小巧思" — key constraints, structural tradeoffs, and cause-and-effect lessons). Group closely linked points into one cohesive focal section instead of scattering fragments across unrelated paragraphs or diluting them with secondary trivia, so the reader's attention stays on what actually matters.
- **Visual-first & conclusion-first structure (总分结构，respect reader attention)**: Treat human readers' attention as just as scarce and valuable as an AI's context window—most readers scan the opening takeaway and figures first, and only read deeper when hooked. Open each section with the core conclusion and key condition up front, follow immediately with a clean, self-contained chart (SVG/diagram) that delivers the takeaway at a glance, and put drill-down details below—never bury critical context mid-paragraph inside parentheticals or after long setup prose. Move bulky multi-row benchmark tables or long prototype listings into an appendix.
- **Strict local context & logical relevance (factually true ≠ worth saying here)**: Human working memory is narrow and follows a tight logical chain, so factual correctness alone is never enough to include a sentence or metric. Cut anything that breaks the local reasoning thread or violates human communication intuition—for example, do not plot or cite raw total CPU cores when throughput differs by 28x (show per-op CPU instead), do not dump 3 identical raw run numbers (`343.0 / 343.1 / 343.3 ns`), and do not mix benchmark-methodology disclaimers ("3-run medians can hide outliers") into a table column meant for API/engineering pitfalls of a specific workload.
- **Short, breathable paragraphs over bullet walls**: Write 1–3 crisp sentences per paragraph (one idea per paragraph, as in `bbr-intro.md` and `azure-storage-made-simple.md`); avoid stuffing 3–4 clauses into a 200-character mega-paragraph chained with `：` / `；` / `——`. Use bullet/numbered lists only for genuine enumerations or step-by-step procedures.
- **No bold-lead-in lists**: Avoid turning sections into `- **核心概念**：一句话解释` bullet templates. Limit **bold** strictly to genuine emphasis (at most 1–2 per section, never every sentence).
- **No fake code blocks**: Use fenced code blocks only for real code, CLI commands, configs, wire formats, or clear ASCII state/structure diagrams—never wrap ordinary Chinese prose summaries or bullet points in ` ```text `.
- **Minimal horizontal rules & zero decorative emojis**: Do not insert `---` between every heading. Do not use decorative emojis (`⚠️`, `✅`, `❌`, `👉`, `🔗`) as list bullets or section adornments.
- **No Logseq outline artifacts**: Never nest headings inside bullet lists (`- ## 标题`).
- **Self-descriptive labels & explicit baselines**: Never drop an undefined abbreviation, benchmark flag, cryptic parenthetical, half-specified role label, or dangling comparative into a table or paragraph (e.g., `hold/think`, bare `(1ms)`, `(阈值 1ms)`, `15 消费线程` without `+ 1 补桶线程`, or `0.5～1.5 倍` / `保留了八成` without stating the baseline). Define custom concepts right where they are first used (especially directly above any table that references them), and make every table header, row label, and ratio self-explanatory on sight.
- **No unbacked prose numbers beside tables**: Whenever prose cites a metric to support a point next to a table (e.g., "all four implementations have an 87µs mean wait"), that column must appear in the table itself (or have its derivation explicitly shown), so readers never have to wonder where the number came from.
- **Simple headings**: Prefer plain, descriptive headings (`## 背景`, `## 读放大`, `## 实现`, `## 小结`) over clickbait/essayist parallel titles.

### Anti-AI Blacklist (Strictly Avoid)

Write as a human engineer assuming the reader actively dislikes AI-generated prose—keep the tone understated and hide any performative "smart/alpha AI" cadence so the post reads indistinguishably from hand-written engineering notes.

- **Performative / try-hard "clever AI" tone**: Avoid theatrical narration, self-media buzzwords, and overly slick punchlines ("吊打", "破案了", "银弹", "翻车", "个人秀", "主场", "画风突变", "代价惨烈", "把 XX 打穿", "红利", "小彩蛋", "盯着看两秒"). State measurements, code behavior, and caveats plainly without hyping them up.
- **No defensive "lawyer/audit" hedging ("免责腔")**: Do not tack a disclaimer onto every observation listing what it *doesn't* prove ("不代表……", "不足以证明……", "不等于证明……", "不能直接外推成……"), and do not end the post with an apologetic wall of limitations repeating what was already stated in the setup. Readers want your engineering judgment and what the data *does* show; state test conditions once where relevant, then draw clear conclusions under those conditions.
- **No gratuitous trivia or symbol name-dropping**: Explain underlying mechanisms qualitatively at the level needed to understand the engineering tradeoff. Do not recite historical kernel symbol renames, exact internal filenames, standard paragraph numbers, or 19-digit integer constants just to sound thorough (e.g., skip "WRK `KiWaitTest` → `KiSignalSynchronizationObject`", `[thread.sema.cnt]/8`, or `9223372036854775807` when `PTRDIFF_MAX` suffices).
- **Staccato one-sentence paragraphs**: Do not chop normal prose into dramatic single-sentence lines (`这不是文字游戏。\n\n错。\n\n它没有。`).
- **Formulaic antithesis**: Avoid overusing “并非 A，而是 B / 不是 A，而是 B”, “表面上讲的是 X，实际上是 Y”, and “不仅……更……”.
- **AI filler phrases**: Avoid “值得注意的是”, “总而言之”, “综上所述”, “换言之”, “一言以蔽之”, “本质上”, “核心在于”, “至关重要”, “显而易见”, “深入剖析”, “完美地/优雅地”.
- **Blockquote aphorisms**: Do not sprinkle `> **一句话金句总结**` every few paragraphs. Reserve `>` for actual quotes, problem statements, or genuine author side-notes/critiques.
- **Em-dash (`——`) overuse**: Use normal Chinese commas, periods, or parentheses instead of chaining `——` everywhere.

### Fact-Checking & Source Verification

1. **Zero casual errors**: Before publishing or finalizing a rewrite, verify technical claims against primary documentation, standards, or original papers—especially language/concurrency semantics (e.g., C++ standard, memory order, lock-free vs wait-free), hardware protocols (e.g., MESI, TSO), math derivations, complexity bounds, code snippets, and benchmark figures.
2. **Never copy-paste source errors silently**: When summarizing a paper, talk, book, or video transcript, do not blindly repeat a mistake or ASR transcription typo.
   - If the error is a clear typo/transcription bug (e.g., subtitle mishearing `HyDE` as `HIDE` or `Ragas` as `RaaS`), fix it directly.
   - If the **original source itself** makes a factual mistake, overstates a claim, or uses a questionable assumption, verify against authoritative references, then **explicitly call it out in the post** (using a concise inline note or `>` aside) and **cite the supporting source(s)** (spec, paper, RFC, or official docs).
3. **Division of labor with lower-tier models**: Lower-tier models may be used for prose polishing / de-AI rewriting, but the primary agent (or author) **must** perform technical fact-checking and final verification on every modified post.

### De-AI Rewrite Workflow

When rewriting or polishing AI-drafted posts:

1. Preserve all technical accuracy, code snippets, math formulas, images, links, and front matter (`aliases`, `slug`, `date`).
2. Perform a dedicated fact-check pass on technical claims, formulas, numbers, and code snippets (flagging and citing corrections when the original source itself is inaccurate).
3. Remove AI-generation disclaimer banners (e.g., `本文由 ChatGPT4 / GPT5.5 生成`) only if the post has been substantively rewritten and fact-checked; keep source attributions (e.g., paper/talk links).
4. After edits, always run `hugo --gc --minify` to verify the build succeeds cleanly.
