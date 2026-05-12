---
name: start-eda
description: "Produce a structured EDA notebook plan + snippets for a fresh dataset."
---

Start an EDA on the following dataset.

```
path/schema: ${input}
target: ${target ? target : '(none — unsupervised)'}
audience: ${audience ? audience : 'self'}
```

## Rules
1. Delegate to [EDA Runner](../agents/eda-runner.agent.md).
2. Use polars by default. Apply pattern P-DATA-01.
3. Notebook must follow [notebook-style.instructions.md](../instructions/notebook-style.instructions.md).
4. End with `→ next:` line pointing to [Feature Engineer](../agents/feature-engineer.agent.md) if a target was provided.

## Output Format
Notebook skeleton (markdown + code cells) ready to drop into `notebooks/01_eda.ipynb`, plus a Findings cell with 3 placeholder bullets.
