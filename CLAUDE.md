# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repo is a personal self-introduction resume (자기소개서) for 박형서 (Hyungseo Park), published as a single static HTML page. It has no build system, package manager, or dependencies — it's meant to be opened directly in a browser.

- `자기소개서_수정본.docx` — the original source document the resume content is drawn from
- `index.html` — the entire site: structure, styling, and content all live in this one file
- `images/` — photos used in the page's gallery and hero banner

## Development workflow

There is no build/lint/test tooling in this repo. To preview changes, simply open `index.html` directly in a browser (e.g. `open index.html` or a "Live Server"-style extension). There are no commands to run.

## Architecture of `index.html`

The page is a single self-contained HTML file with an inline `<style>` block (no external CSS/JS/frameworks). It's structured as:

1. **CSS custom properties** (`:root`) define the color palette (`--ink`, `--bg`, `--accent`, `--tag-a` through `--tag-e`, etc.) — reuse these variables rather than hardcoding new colors when styling new elements.
2. **Sticky top nav** (`.topbar`) with anchor links to each section below.
3. **Hero banner** (`#top`) — full-bleed background photo (`images/32_hero_park.jpg`) with a gradient overlay, profile photo, name, and tag pills.
4. **Content sections**, each following the same pattern: an `.eyebrow` + `<h2>` header (labeled "Chapter 01"–"05") followed by one or more `.card` elements:
   - `#growth` — 성장 과정 (background/growth narrative)
   - `#traits` — 성격의 장단점 (strengths/weaknesses), laid out as a `.traits` grid of two cards
   - `#skills` — 직무 관련 역량 (skills), laid out as a `.skills-grid` of numbered `.skill-item` cards
   - `#gallery` — photo gallery, grouped into categories via `.cat-tag` labels, each followed by a `.gallery` grid of `<figure>` elements pointing at `images/NN_description.jpg`
   - `#goals` — 앞으로의 목표와 포부 (future goals)
5. **Footer** with copyright.

Color-coded tags (`.tag-a`/`.cat-a` through `.tag-e`/`.cat-e`) are used consistently to visually group related content (chapter accents, hero tags, and gallery category labels all draw from the same 5-color set).

## Conventions

- Content is in Korean; keep new copy consistent in tone/language with the existing sections.
- Gallery images follow a `NN_description.jpg` naming convention (zero-padded two-digit prefix, snake_case description) and are referenced by relative path `images/NN_description.jpg`. When adding a photo, place it in `images/` following this naming pattern and add a corresponding `<figure>` (with `alt` text and `<figcaption>`) inside the appropriate category's `.gallery` block, or start a new category with a `.cat-tag` if it doesn't fit an existing one.
- Section anchors (`id="growth"`, `id="skills"`, etc.) are linked from the `.tabs` nav in the topbar — keep nav links and section IDs in sync if sections are renamed or reordered.
- Styling is done via existing CSS classes/variables already defined in the `<style>` block; avoid introducing inline styles or new ad-hoc colors outside the defined palette.
