---
name: research-start-routing
description: >-
  High-sensitivity router adapted from selinawei/Research-Start__Skills-for-efficiency-and-accuracy. Use automatically for 科研启动, research start, 继续科研, 科研进度, project progress tracking, algorithm checker, 算法审查, 科研代码检查, experiment registry, pipeline tracking, ISSUES.md, PROGRESS.md, EXPERIMENTS.csv, research task execution, or AI research coding workflow management.
---

# Research Start Routing

Use this as the broad router for research-code workflow management adapted to Codex.

## Routes

- Project state, progress logs, pipeline, experiments registry: `research-progress-tracker`.
- Algorithm correctness, boundary cases, numerical issues, implementation vs paper: `research-algorithm-checker`.
- Concrete research coding task execution: `research-task-executor` or `research-code-autopilot`.
- GPU/CUDA/training health: `server-gpu-diagnosis`, `training-check`, or `monitor-experiment`.

## Codex Safety Adaptation

The upstream Claude skills suggest automatic commits and exact trigger words. In this Codex setup:

- Trigger broadly from natural language.
- Do not auto-commit or push unless the user explicitly asks.
- When committing is requested, follow the Lore Commit Protocol in `AGENTS.md`.
- Preserve artifacts such as `PROGRESS.md`, `PIPELINE.md`, `EXPERIMENTS.csv`, and `ISSUES.md` when useful.
- Prefer direct local verification over status-only reports.
