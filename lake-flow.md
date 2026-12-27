```mermaid
flowchart TD
  Y[Yahoo Finance] --> B[(stock_pipe_bronze)]
  B -- batch_id --> V[Baseline row checks]
  V -- pass --> W{Weekend?}
  W -- no --> F{Fractional volume?}
  F -- no --> C{Conflicting key?}
  V -- "fail: reason + batch_id" --> Q[(stock_pipe_quarantine)]
  W -- "weekend_session + batch_id" --> Q
  F -- "fractional_volume + batch_id" --> Q
  C -- "conflicting_bar_key + batch_id" --> Q
  C -- no --> S[(stock_pipe_silver)]
  C -- "accepted, volume = 0" --> Z[zero_volume warning count]
  S --> M[Monthly rollup] --> GM[(stock_pipe_gold_monthly)]
  S --> A[SMA 50 and SMA 200] --> GC[(stock_pipe_gold_crossovers)]
  E1[Inline check: Sat 2025-03-01, volume 10.5] -.-> W
  E2[Inline check: 2025-03-04, volume 0] -.-> C
```

- Inline check, weekend bar: baseline pass → weekend → quarantine as `weekend_session`.
- Inline check, zero volume: passes all checks → warning counted → Silver → Gold (1 session, 0 volume).
