---
name: write-sql
description: "Write a dialect-correct, CTE-structured analytical SQL query."
---

Write SQL for:

```
question:  ${input}
schema:    ${schema}
dialect:   ${dialect ? dialect : 'duckdb'}
```

## Rules
1. Delegate to [SQL Coder](../agents/sql-coder.agent.md).
2. Build via CTEs, one logical step per CTE, each with a `-- comment`.
3. No `SELECT *` in the final statement; explicit join conditions.

## Output Format
A single SQL block + optional 1-line note about scan/partition pruning.
