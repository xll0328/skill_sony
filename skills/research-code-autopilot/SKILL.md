---
name: research-code-autopilot
description: >-
  Use when working on ML or scientific research code, experiment scripts, training/evaluation pipelines, model code, ablations, metrics, reproducibility, logs, or broken runs; triggers include 跑实验, 修实验, 复现, ablation, baseline, train.py, eval.py, results, wandb, tensorboard, CUDA, PyTorch, sklearn, and research repo.
---

# Research Code Autopilot

Use this skill for code-heavy research work where the goal is a reproducible experimental result, not just a passing unit test.

## First Pass

1. Read the nearest README and dependency/config files.
2. Identify entrypoints: `train*.py`, `eval*.py`, `run*.sh`, `scripts/*`, `configs/*`, `exp/*`.
3. Inspect existing result conventions: `outputs/`, `runs/`, `results/`, `logs/`, `artifacts/`, `wandb/`.
4. Check git status before edits and preserve unrelated changes.

## Implementation Rules

- Reuse the project's existing CLI/config style.
- Prefer parameterizing one existing script over making `new.py`, `v2.py`, or one-off notebooks.
- Keep randomness explicit: seed, split, device, checkpoint, dataset version.
- For metrics, log sample count, split name, aggregation method, and baseline comparator.
- For generated artifacts, write a machine-readable file first (`json`, `csv`, `jsonl`) and derive markdown/figures from it.

## Validation Ladder

Run the cheapest relevant checks first:

```bash
python -m py_compile path/to/script.py
pytest -q
bash -n scripts/*.sh
python scripts/some_script.py --help
```

For experiments, prefer a smoke run before a full run:

- Tiny dataset or one fold
- `--dry-run` when available
- one seed before multi-seed
- CPU path only when it meaningfully validates logic

## Final Report

Report:

- files changed
- command(s) run
- key metric or artifact path
- what remains blocked, if anything

Never upgrade a paper claim from a smoke run. Label pilots, single-seed results, and partial suites explicitly.
