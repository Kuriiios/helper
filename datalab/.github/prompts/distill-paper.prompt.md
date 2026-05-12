---
name: distill-paper
description: "Distill an arXiv/ML paper into a single ≤300-word actionable note."
---

Distill the paper below into an actionable note.

```
${input}
```

${applyTo ? `Apply to my use case: ${applyTo}` : ''}

## Rules
1. Delegate to [Paper Distiller](../agents/paper-distiller.agent.md).
2. Hard cap 300 words.
3. If a reusable pattern emerges, propose (do not auto-add) an entry to [PATTERNS.md](../agent_space/PATTERNS.md).

## Output Format
The exact note shape from Paper Distiller (Claim, Method, Evidence table, Limitations, Use for me, Read deeper if).
