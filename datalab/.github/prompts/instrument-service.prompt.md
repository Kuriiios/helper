---
name: instrument-service
description: "Add logs + metrics + traces to a Python service following P-OPS-03."
---

Instrument the service.

```
service:  ${input}                            # fastapi | worker | batch | rag
backend:  ${backend ? backend : 'otlp'}       # otlp | prometheus | datadog | grafana-cloud | console
slos:     ${slos ? slos : '(propose defaults)'}
```

## Rules
1. Delegate to [Observability Engineer](../agents/observability-engineer.agent.md). Apply P-OPS-03.
2. JSON logs, `/metrics` endpoint (if HTTP), OTLP traces. Inject `trace_id` in logs.
3. Define ≥ 1 alert per SLO.

## Output Format
`src/<pkg>/o11y.py` snippet + the SLO/dashboard table.
