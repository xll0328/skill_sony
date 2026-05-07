---
name: supervisor-skills-routing
description: 'Use when the user gives a broad paper-help request and the stage is not yet explicit, including "论文卡壳", "逻辑断了", "动机没讲清楚", "帮我看 idea", "帮我搭论文骨架", "写 Introduction", "设计 Figure 1", "投稿前自查", "benchmark 论文怎么写", or "怎么用 AI 做科研". Route to the right local Supervisor skill: `idea-evaluator`, `tech-paper-template`, `intro-drafter`, `benchmark-paper-template`, `figure-designer`, `pre-submission-reviewer`, or `vibe-research-workflow`.'
---

# Supervisor Skills Routing

Use this skill as the entry point when the user clearly wants research-paper help, but their current stage is broad or mixed.

## Routing Rules

- If the user is deciding whether an idea is worth doing, route to `idea-evaluator`.
- If the user needs a technical paper's story, logic chain, or methodology skeleton, route to `tech-paper-template`.
- If the user is blocked on the Introduction, route to `intro-drafter`.
- If the paper is a benchmark or evaluation paper, route to `benchmark-paper-template`.
- If the user needs figure planning, chart choice, or figure audit, route to `figure-designer`.
- If the user wants pre-submission review, proofreading, or a last-pass audit, route to `pre-submission-reviewer`.
- If the user is asking how to use Codex or other AI tools during a research workflow, route to `vibe-research-workflow`.

## Fast Classifier

Classify the request by the smallest artifact that will unblock the user:

- `idea`: scope, novelty, feasibility, worth doing
- `skeleton`: whole-paper logic before prose
- `intro`: Introduction story or six-paragraph flow
- `benchmark`: benchmark or evaluation paper design
- `figure`: Figure 1, method overview, experiment plot, chart type
- `review`: submission audit, proofread, checklist
- `workflow`: AI-assisted coding, writing, figure, tool choice

If the stage is still ambiguous, ask one short question about the current artifact or bottleneck, then route.

## Source

Adapted for Codex from HKUSTDial/Supervisor-Skills, CC-BY-4.0:
https://github.com/HKUSTDial/Supervisor-Skills
