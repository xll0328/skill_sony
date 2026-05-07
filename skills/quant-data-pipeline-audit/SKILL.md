---
name: quant-data-pipeline-audit
description: >-
  Use when inspecting or building market data, fundamentals data, alternative data, feature stores, Parquet/CSV pipelines, corporate actions, trading calendars, futures rolls, point-in-time joins, missing data handling, or data vendor ingestion for quant research.
---

# Quant Data Pipeline Audit

Use this skill when correctness of data construction is the main risk.

## Data Contract

For each dataset, establish:

- identifier schema: ticker, exchange, security ID, contract ID
- timestamp fields: event time, announcement time, effective time, ingestion time
- frequency: tick, minute, daily, monthly, quarterly
- adjustment policy: raw, forward-adjusted, backward-adjusted, total-return
- universe membership and delisting policy
- missing value policy

## Common Failure Modes

- using report period date instead of announcement date
- mixing adjusted and unadjusted prices
- silent ticker reuse or symbol changes
- survivorship bias from current constituent lists
- futures continuous contract roll leakage
- timezone/calendar mismatch
- vendor restatements changing historical values without versioning
- joining on calendar dates when market close times differ

## Audit Steps

1. Trace one sample row from raw source to feature output.
2. Verify keys are unique at the intended granularity.
3. Check date monotonicity and unexpected future timestamps.
4. Measure missingness by date, universe, sector, and source.
5. Compare random securities against raw files or vendor snapshots.
6. Confirm downstream factor/backtest code consumes the correct lagged version.

## Artifacts

Prefer deterministic audit outputs:

- schema summary
- row counts by date/source
- duplicate-key report
- missingness heatmap/table
- point-in-time join audit
- adjustment sanity checks

If a pipeline cannot prove timestamp availability, label downstream backtests as untrusted.
