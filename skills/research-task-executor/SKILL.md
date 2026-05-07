---
name: research-task-executor
description: >-
  Adapted high-sensitivity Research-Start task executor. Use for 科研启动-执行, execute research task, implement experiment, research coding task, continue implementation, build evaluation script, fix research pipeline, run ablation, or complete an AI/ML research-code task end to end.
---

# Research Task Executor

Use this for concrete AI/ML research-code tasks.

## Execution Flow

1. Understand the target outcome and local project context.
2. Inspect existing code, scripts, configs, and result artifacts before editing.
3. Choose the smallest complete implementation that preserves existing project patterns.
4. Implement with focused changes.
5. Verify with tests, smoke runs, static checks, or log/result inspection.
6. Update progress, pipeline, experiment registry, or issue tracker when useful.

## Chain Check

Before finalizing, verify:

- input format and availability
- processing steps and state changes
- output format and downstream expectations
- affected scripts/configs
- experiments or metrics needed to validate the claim

## Codex Rules

- Do not auto-commit or push unless explicitly requested.
- Do not add dependencies unless necessary or requested.
- Record failed runs if they affect research decisions.
- Keep implementation claims tied to actual verification output.
