---
name: write-dataframe
description: "Write idiomatic polars (default) or pandas dataframe code for a transformation."
---

Write dataframe code for:

```
goal:    ${input}
schema:  ${schema}
lib:     ${lib ? lib : 'polars'}
size:    ${size ? size : 'unknown'}
```

## Rules
1. Delegate to [Pandas/Polars Coder](../agents/pandas-coder.agent.md).
2. Prefer lazy polars (`pl.scan_*`) when input may exceed 100 MB.
3. Cite P-DATA-01.

## Output Format
A `# goal:` comment + minimal snippet (≤25 lines) + optional 1-line complexity/memory note.
