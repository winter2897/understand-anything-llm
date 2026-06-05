# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file static documentation site (GitBook-style SPA) that explains 13 foundational LLM papers in Vietnamese, ELI5 style. Source PDFs live in `docs/`, extracted/crafted figures in `assets/`. **Everything ships as one file: `index.html`** — pure HTML+CSS+JS, no framework, no build step. Open with `file://` in a browser to run.

See `_BUILD_GUIDE.md` for the full authoring playbook — it is the canonical guide for adding/editing paper content and must be followed when working on this repo.

## Architecture of `index.html`

The whole site is one file with four sections in order:
1. `<head>` + all CSS (color vars, layout, dark mode, callouts, figure, table, pager). **Do not add new CSS** — reuse existing classes for visual + dark-mode consistency.
2. `<body>`: `#sidebar`, mobile topbar, `#content`, `#toc`.
3. `<div id="pages" style="display:none">` — contains **every page** as `<div id="page-XXX">…</div>`. Order inside this container does not matter.
4. `<script>` at the end: `NAV` array (sidebar structure) + `ORDER` (auto-derived, drives prev/next pager) + routing/search/theme/TOC logic.

Routing: hash-based. Each link `#XXX` shows the `<div id="page-XXX">` and hides others. Pager prev/next is generated from `NAV`, not from DOM order.

Page IDs follow `p<number>-<slug>` (e.g. `p7-overview`, `p7-glossary`). Intro module uses `p0-*`.

## Asset conventions

Images live in `assets/` with a per-paper prefix so files don't collide:

| Paper | Prefix | Paper | Prefix |
|---|---|---|---|
| 01 Attention | `fig1_`, `fig2_` | 08 CoT | `cot_` |
| 02 GPT-3 | `g3_` | 09 InstructGPT | `igpt_` |
| 03 ResNet | `rn_` | 10 Constitutional AI | `cai_` |
| 04 Scaling Laws | `sl_` | 11 LoRA | `lora_` |
| 05 Chinchilla | `cc_` | 12 QLoRA | `qlora_` |
| 06 FFN KV | `kv_` | 13 GPTQ | `gptq_` |
| 07 ROME | `rome_` | | |

HTML references images by relative path: `<img src="assets/rome_fig1_xxx.png">`.

Figures sourced from a paper PDF must include "(trích từ paper gốc)" in `<figcaption>`. Extract via PyMuPDF at 3× scale, thumbnail to 1/3 to estimate crop coordinates, then crop — see `_BUILD_GUIDE.md` §7 Step 2.

## Writing-style invariants (non-negotiable)

- Vietnamese, ELI5 tone, intuition over math. Keep technical terms in English.
- Every hard concept → one everyday-life example in a `box analogy`.
- Every paper: first page has a TL;DR (`box tip`), last page has a glossary table + "Đọc gì tiếp theo" linking to the next paper in the curriculum.
- Cross-link papers when concepts recur (e.g. residuals from Paper 03 reappear in Paper 01/06).

Reusable callout classes: `box tip` (green, key points/TL;DR), `box note` (blue, guiding questions), `box analogy` (purple, everyday examples), `box warn` (orange, caveats/limitations). Other reusable classes: `eyebrow`, `lead`, `page-meta`, `formula`, `tbl`, `svgwrap`. Page-template skeleton lives in `_BUILD_GUIDE.md` §6.

## Adding a new paper (workflow)

The four-step recipe is in `_BUILD_GUIDE.md` §7. Key mechanics:

1. **NAV entry**: flip the paper's entry from `soon:true, children:[]` to `done:true, children:[…page ids…]`.
2. **Home card**: change `<a class="pcard soon" href="#soon">` for that paper to `<a class="pcard" href="#p<n>-overview">` (drop `soon` class). Find it by the text `0X · ` inside `card-grid`.
3. **Insert pages**: append `<div id="page-p<n>-…">` blocks inside `#pages`. The unique, stable anchor for `Edit` is the comment `<!-- ===== HOME ===== -->` — insert just before it. Split into ~3–4 pages per Edit to keep diffs small.

## Sanity checks after edits

Run from repo root:

```bash
# page divs ↔ NAV ids match?
grep -o 'id="page-p7-[a-z]*"' index.html | sed 's/id="page-//;s/"//' | sort
grep -o '{id:"p7-[a-z]*"' index.html | sed 's/{id:"//;s/"//' | sort

# div tags balanced?
echo "open $(grep -o '<div' index.html|wc -l) / close $(grep -o '</div>' index.html|wc -l)"

# all referenced images exist?
for f in $(grep -o 'assets/[a-z0-9_]*\.png' index.html|sort -u); do
  [ -f "$f" ] && echo "OK $f" || echo "MISSING $f"
done
```

## Known leftover files

`assets/page3_full.png` and `assets/page4_full.png` are leftover raw renders from Paper 01 that can't be deleted due to mount permissions. They are not referenced from `index.html` — leave them alone.

## Status

All 13 papers + the intro module (`p0-*`) are complete (see `_BUILD_GUIDE.md` §8). When extending or editing, preserve the style invariants above.
