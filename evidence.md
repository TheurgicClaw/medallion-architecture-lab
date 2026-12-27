# Evidence: Yahoo Finance medallion pipeline

## Run settings

| Setting | Value |
|---|---|
| Symbols | AAPL, MSFT, NVDA |
| Start | 2025-01-01 |
| End (exclusive) | 2026-12-01 |
| Catalog / schema | `workspace` / `default` |
| Prefix | `stock_pipe` |
| Bronze `batch_id` | `7f6d6ed27935765bd52171517bf5b0074f0c3fc6f8aaeeb4fe11c3f52e35566e` |
| `inject_bad_bar` / `run_storage_lab` | no / no |

## How to run
1. Create a Databricks Git folder from this repo and check out the homework branch.
2. In `01_bronze`, add `yfinance==1.9.0` under Environment → Dependencies and apply. Keep `fetch_yahoo.py` in the same folder.
3. Create a job from `job.yml`, replacing `<your-email>` in the notebook paths.
4. Click **Run now**. Bronze passes `batch_id` to Silver as a task value.

## Job run
![Job run with three successful tasks](images/job_run.png)

## Bronze snapshots
Silver was run with this same `batch_id` (passed by the job as a task value).

![Bronze snapshots for the batch](images/bronze.png)

## Published tables

| Check | Result |
|---|---|
| Silver rows | 1,437 (479 each for AAPL, MSFT, NVDA) |
| Quarantined rows | 0 (no rejects) |
| `zero_volume` warnings | 0 |
| Monthly Gold rows | 69 |
| Crossover events | 3 |

### Sample Silver rows

| Symbol | Date | Volume |
|---|---|---|
| AAPL | 2026-11-27 | 22,683,900 |
| MSFT | 2026-11-27 | 12,489,400 |
| NVDA | 2026-11-27 | 185,759,600 |

### Gold vs Silver: AAPL, March 2025

| Metric | Gold | Silver |
|---|---|---|
| Sessions | 21 | 21 |
| Total volume | 1,115,239,500 | 1,115,239,500 |

### Crossovers

| Symbol | Date | Signal | SMA 50 | SMA 200 |
|---|---|---|---|---|
| MSFT | 2026-01-21 | death_cross | 482.72 | 482.98 |
| MSFT | 2026-08-31 | golden_cross | 433.21 | 431.17 |
| NVDA | 2026-11-27 | death_cross | 202.28 | 202.68 |

![Query output](images/tables.png)

## Replay
Silver and Gold were rerun with the same `batch_id`, without refetching.

| Table | Before | After | Result |
|---|---|---|---|
| Silver | 1,437 | 1,437 | SAME |
| Quarantine (batch) | 0 | 0 | SAME |
| Monthly Gold | 69 | 69 | SAME |
| Crossovers | 3 | 3 | SAME |

![Replay output](images/replay.png)

## Inline checks (`05_checks`)
These use made-up rows, separate from the live tables.

- Weekend bar with fractional volume: `weekend_session` only.
- Weekday bar with fractional volume: `fractional_volume`.
- Zero-volume bar: accepted, 1 session, 0 volume.
- Golden and death cross: one of each, with previous and current SMAs.
- Warm-up and same-side rows: no signal.

![Silver rules and crossover events](images/checks1.png)
![Warm-up and same-side rows](images/checks2.png)
