# Evidence
## Run settings
symbols: AAPL,MSFT,NVDA | start: 2025-01-01 | end (exclusive): 2026-12-01
catalog: ___ | schema: ___ | prefix: stock_pipe | batch_id: ___
inject_bad_bar: no | run_storage_lab: no

## How to run
Import job.yml as a Databricks job (fix notebook paths), then Run now.

## Job run
(screenshot: three green tasks, Bronze batch ID)

## Published tables
(screenshots: Silver counts per ticker, sample dates and volumes, quarantine counts, zero_volume warning, AAPL March 2025 match, crossover table)

## Replay
(screenshot: four SAME lines, empty duplicates table)

## Inline checks (05_checks)
(screenshots: Silver rules, rollup, golden/death cross with previous and current SMAs, warm-up and same-side rows)
