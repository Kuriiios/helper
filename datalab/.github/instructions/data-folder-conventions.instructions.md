---
applyTo: "datalab/data/**"
---

# Data Folder Conventions

Local-only data, never pushed except `data/samples/`.

## Layout

```
data/
├── raw/         # immutable inputs, read-only after landing (gitignored)
├── interim/     # intermediate transforms (gitignored)
├── processed/   # final analysis-ready datasets (gitignored)
├── external/    # third-party reference data (gitignored)
└── samples/     # tiny committed samples for tests + notebook demos (≤ 1 MB total)
```

## Rules

- **Filename = `<dataset>_<YYYYMMDD>.<ext>`** (e.g. `customers_20260501.parquet`).
- **Format priority**: `parquet` > `csv` > `json`. Use `csv` only for human handoff.
- **Schema doc**: every dataset in `samples/` has a sibling `<dataset>.schema.md` listing columns, types, units, nullability.
- **No PII** in `samples/`. Hash or fake before committing.

## Validation

Run [Data Quality Auditor](../agents/data-quality-auditor.agent.md) on any dataset before reusing it.
