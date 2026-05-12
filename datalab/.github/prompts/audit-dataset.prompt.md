---
name: audit-dataset
description: "Run a six-dimension data quality audit on a dataset and emit a reproducible report."
---

Audit the following dataset.

```
path/connection: ${input}
expected_schema: ${schema ? schema : 'infer from snapshot'}
reference_for_drift: ${reference ? reference : '(none)'}
```

## Rules
1. Delegate to [Data Quality Auditor](../agents/data-quality-auditor.agent.md).
2. Cover all six dimensions: schema, completeness, uniqueness, validity, consistency, drift.
3. Always emit a runnable Python script alongside the report.

## Output Format
DQ table per dimension + verdict (PASS | PASS-WITH-WARN | FAIL) + reproducible polars script.
