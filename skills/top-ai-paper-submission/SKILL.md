---
name: top-ai-paper-submission
description: "Top AI conference paper submission autopilot and router. Use automatically when the user casually asks to push a paper toward NeurIPS, ICML, ICLR, ACL, EMNLP, CVPR, ICCV, ECCV, KDD, TMLR, OpenReview, CMT, ARR, or top-tier AI/ML/NLP/CV submission quality; trigger on phrases like 顶会写作, 顶会投稿, 冲顶会, 冲 NeurIPS/ICML/ICLR/ACL, submission-ready, 投稿前最后检查, 论文终稿冲刺, 帮我把 paper 搞到顶会水平, 帮我看看这篇paper, 帮我看看这篇论文, 帮我看看这篇 paper/论文, paper继续推进, paper 继续推进, 准备投稿, 能不能投, 这篇能中吗, 能不能中, 中稿概率, 高调中稿, 质量够吗, 不像终稿, 参考文献寡淡, 审稿人会怎么喷, reviewer risk, OpenReview submission, CMT submission, camera-ready, author response, rebuttal, or any broad request to inspect, harden, polish, compile, package, or rebut an AI paper for a serious venue."
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit, Agent, Skill
---

# Top AI Paper Submission

Treat this as the default high-level workflow for serious AI-paper writing and submission work. The user may speak casually; do not require exact skill names. Phrases like "帮我看看这篇 paper", "继续推进 submission", "这质量够吗", "不像终稿", or "审稿人会怎么喷" should trigger this workflow when the surrounding context is an AI/ML/NLP/CV/research paper. Infer the stage from local files, user wording, and available evidence, then route to the smallest set of existing paper skills that can move the paper forward.

## Default Behavior

Start by identifying the active artifact:
- If a directory, `.tex`, PDF, review file, result table, W&B/log path, or OpenReview/CMT form is mentioned, inspect it directly.
- If the user gives only a broad request, search the current project for likely paper roots: `main.tex`, `paper/`, `submission/`, `reviews`, `rebuttal`, `results`, `figures`, `references.bib`.
- Keep outputs directly usable: edited source, compiled PDF, submission checklist, OpenReview/CMT field text, reviewer-risk map, rebuttal comments, or experiment/action tables in the project folder.

## Route By Stage

Use these installed skills as sub-workflows. Invoke only the relevant subset; do not run the full chain when a narrower stage is obvious.

| User intent / stage | Primary route |
| --- | --- |
| Idea novelty, "有没有人做过", related work gap | `novelty-check`, `research-lit`, `semantic-scholar`, `arxiv` |
| Experiment design, ablations, reviewer-facing validation | `experiment-plan`, `ablation-planner` |
| Results are available, claims are unclear | `result-to-claim`, `analyze-results`, then `paper-claim-audit` when drafting claims |
| Full draft generation from notes/report | `paper-writing`, with `academicforge-routing` or `af-scientific-writing` for section prose |
| Existing manuscript needs top-venue hardening | `pre-submission-reviewer`, `auto-paper-improvement-loop`, `nature-polishing` when prose polishing is explicitly requested |
| Citation, bibliography, reference weakness | `citation-audit`, `research-lit`, `af-citation-management` |
| Figures/tables are weak | `figure-designer`, `paper-figure`, `nature-figure`, `af-academic-plotting` |
| LaTeX/PDF/submission packaging | `paper-compile`, then venue-specific checklist and upload/source boundary checks |
| OpenReview/CMT form filling | Inspect the live/form text if provided, then produce copy-pastable fields keyed to that form |
| Reviews/rebuttal/author response/meta-review | `rebuttal`, `analyze-results`, `ablation-planner`, with strict existing-evidence boundaries |

## Quality Gates

For a paper to be called `submission-ready`, verify at least:
- The PDF compiles from the active source tree.
- Page limits and venue-specific exclusions are checked from the actual compiled PDF.
- No undefined citations/references remain.
- Main quantitative claims match available result artifacts, or unresolved placeholders are clearly marked.
- Bibliography entries are real and used in contexts they support.
- Reviewer-risk notes exist for major weak points.

If any gate is not run, say exactly what remains unverified. Do not label a paper final or submission-ready when the evidence is missing.

## Writing Posture

- Improve argument structure before surface prose when the paper feels thin.
- Strengthen claim-to-evidence alignment rather than adding generic polish.
- Preserve strict boundaries between real results, placeholders, and debugging-only reference values.
- Prefer concrete artifacts in the project directory over chat-only advice.
- When the user asks "能中吗", answer with reviewer-risk diagnosis and the next work items, not vague encouragement.
