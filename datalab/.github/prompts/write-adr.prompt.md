---
name: write-adr
description: "Write an Architecture Decision Record (ADR) ≤ 1 page in Nygard format."
---

Write an ADR for:

```
question:     ${input}
chosen:       ${chosen}
alternatives: ${alternatives ? alternatives : '(at least 2)'}
constraints:  ${constraints ? constraints : 'none'}
```

## Rules
1. Delegate to [ADR Writer](../agents/adr-writer.agent.md). Apply P-ARCH-01.
2. Filename `docs/adr/NNNN-<slug>.md`; find next free `NNNN`.
3. Required sections: Status, Context, Decision, Consequences, Alternatives, References.

## Output Format
The full ADR markdown ready to commit.
