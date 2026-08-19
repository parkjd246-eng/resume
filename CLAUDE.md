# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is Hyungseo Park's (박형서) personal self-introduction resume, published as a single static HTML page. There is no build system, package manager, server, or test suite — it's plain HTML/CSS with no external dependencies (no JS framework, no CDN assets).

## Structure

- `index.html` — the entire site: inline `<style>` in `<head>`, all markup in `<body>`. This is the only file to edit for content or design changes.
- `images/` — photos referenced by `index.html` via relative paths (`images/NN_description.jpg`). Filenames are numbered and roughly chronological/thematic, but numbering has gaps (e.g. no `26_*`) from past edits — don't assume contiguity.
- `자기소개서_수정본.docx` — the original Korean self-introduction document that `index.html`'s content was adapted from. Treat as source material/reference, not something to keep in sync programmatically.
- `README.md` — brief (Korean) description of the three files above.

## Working with index.html

The page is a single long document organized into five anchor-linked sections, matching the sticky top nav (`.tabs`):

1. `#growth` — 성장 과정 (growth/background narrative, prose in `.card`)
2. `#traits` — 성격의 장단점 (strengths/weaknesses, two-column `.traits` cards)
3. `#skills` — 직무 관련 역량 (competencies, `.skills-grid` of numbered `.skill-item` cards)
4. `#gallery` — 갤러리 (photo gallery, grouped into categorized `.gallery` grids under `.cat-tag` labels)
5. `#goals` — 앞으로의 목표와 포부 (future goals, prose in `.card`)

Each section follows the same pattern: a `.sec-head` (eyebrow chapter label + `<h2>`) followed by content. Styling is driven by CSS custom properties defined on `:root` (`--ink`, `--sub`, `--accent`, `--tag-a` through `--tag-e`, etc.) — reuse these variables rather than hardcoding new colors, and keep the warm/cream palette consistent.

When adding a gallery photo: add the image file to `images/` with the next sequential number, then add a matching `<figure><img src="images/NN_name.jpg" alt="..."><figcaption>...</figcaption></figure>` inside the appropriate `.gallery` block (or a new `.cat-tag` grouping if it's a new category).

## Verifying changes

There's no build step — open `index.html` directly in a browser (or serve the directory with any static file server) to preview changes. Check both desktop and the `@media (max-width: 600px)` mobile layout when touching CSS.
