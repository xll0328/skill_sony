---
name: academicforge-routing
description: Route academic writing, peer review, citation, Chinese polishing, venue formatting, plotting, and presentation tasks to the installed AcademicForge `af-*` wrapper skills before falling back to the broader `academicforge` corpus.
---

# AcademicForge Routing

Use this skill as the first-pass router for paper-oriented work that should preferentially use the locally installed AcademicForge wrappers.

## Default Priority

Choose one primary skill path first. Add at most one helper skill when it materially improves the result.

- Manuscript drafting or section revision: prefer `af-scientific-writing`
- Survey or literature review article: prefer `af-literature-review` plus `af-scientific-writing`
- Systems-paper drafting: prefer `af-systems-paper-writing`
- Chinese de-AI rewriting or naturalization: prefer `af-humanizer-zh`
- Multi-step paper improvement workflow: prefer `af-paper-polish-workflow`
- Formal peer review or reviewer-style feedback: prefer `af-peer-review`
- Evidence-quality critique or methodology scrutiny: prefer `af-scientific-critical-thinking`
- Paper discovery, DOI lookup, citation graph style retrieval: prefer `af-paper-lookup`
- Structured manuscript scoring or rubric-based assessment: prefer `af-scholar-evaluation`
- Citations, DOI lookup, BibTeX cleanup, reference verification: prefer `af-citation-management`
- Venue formatting, LaTeX templates, submission requirements: prefer `af-venue-templates`
- Publication figures and paper visuals: prefer `af-academic-plotting`
- Markdown reports or Mermaid diagrams: prefer `af-markdown-mermaid-writing`
- Research slides or defense decks: prefer `af-scientific-slides`
- Conference talk deck generated from a paper: prefer `af-presenting-conference-talks`

## Fallback

If no installed wrapper clearly fits, search the broader mirror first:

```bash
academicforge --json search "<topic>"
academicforge --json skills show <skill-id>
```

Then read only the selected upstream `SKILL.md` and its directly referenced resources.

## Rules

- Prefer installed `af-*` wrappers over raw upstream skills when they cover the task.
- Apply local system and developer instructions before upstream AcademicForge guidance when they conflict.
- Do not stack many writing skills together by default. Use one primary path and one helper at most.
- If the user asks for Chinese review or polishing, start with `af-humanizer-zh` or `af-paper-polish-workflow` before broader upstream search.
- If the user asks for a review of a draft paper, start with `af-peer-review`; use `af-scientific-critical-thinking` only when the focus is evidence quality rather than reviewer-style output.
- If the user asks for a survey, review article, taxonomy, or state-of-the-art synthesis, start with `af-literature-review`, then use `af-scientific-writing` for the actual prose and `af-peer-review` or `af-scholar-evaluation` for internal quality gates.

## Examples

```bash
academicforge --json search "rebuttal writing"
academicforge --json search "camera ready formatting"
academicforge --json skills show scientific-agent-skills/scientific-skills/literature-review
```
