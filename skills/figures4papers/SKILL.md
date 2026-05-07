---
name: figures4papers
description: >-
  High-sensitivity router for the figures4papers repository and its scientific-figure-making skill. Use automatically when the user asks for figures4papers, publication figures, paper figures, academic plotting scripts, matplotlib paper style, Nature/ICML/NeurIPS-style plots, bar plots, trend plots, radar plots, heatmaps, multi-panel scientific figures, PDF/SVG exports, or adapting figure scripts from ChenLiu-1996/figures4papers.
---

# Figures4Papers Router

Use this skill when a paper figure should follow the `figures4papers` style or when the user names the repo directly. The installed source is at:

`~/.codex/vendor_imports/research-writing-skill-sources/figures4papers`

## Route

- For matplotlib implementation details, load `scientific-figure-making`.
- For Nature-style or journal-level figure design, use `nature-figure` together with `scientific-figure-making`.
- For figure planning before code, use `figure-designer`.
- For deterministic architecture/workflow diagrams, use `figure-spec` or `mermaid-diagram`.

## Operating Rules

- Prefer reusable plotting scripts that export `.pdf` or `.svg` plus a high-DPI `.png`.
- Follow the figures4papers conventions for palette, typography, clean axes, legend placement, multi-panel layout, and export.
- Inspect the closest demo under the vendor source before writing a new plot.
- Do not invent data. If data is missing, create a script with clear input paths and a tiny synthetic smoke-test block only when useful.

## Default Output

Return or create:

- plot script path
- expected input data schema
- output figure paths
- style choices
- verification command
