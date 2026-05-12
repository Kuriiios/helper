---
name: design-pipeline
description: "Design a sources→transforms→sinks data pipeline blueprint before any code."
---

Design a pipeline for:

```
sources:        ${input}
business_q:    ${question ? question : '(stated above)'}
freshness_sla: ${freshness ? freshness : 'daily'}
constraints:   ${constraints ? constraints : 'none'}
```

## Rules
1. Delegate to [ETL Designer](../agents/etl-designer.agent.md).
2. Pick pattern (batch/incremental/stream) + orchestrator + medallion layout.
3. End with `→ next:` line pointing to [Airflow DAG Author](../agents/airflow-dag-author.agent.md) or [dbt Modeler](../agents/dbt-modeler.agent.md).

## Output Format
The pipeline blueprint shape from ETL Designer (header + sources table + layers + idempotency + risks).
