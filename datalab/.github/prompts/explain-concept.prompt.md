---
name: explain-concept
description: "Explain one DS/DE/ML/AI concept at junior level in the smallest possible answer."
---

Explain the following concept:

```
${input}
```

${depth ? `Depth: ${depth}` : 'Depth: standard (≤150 words)'}

## Rules
1. Delegate to [Concept Explainer](../agents/concept-explainer.agent.md).
2. Always check `agent_space/GLOSSARY.md` before answering. If the term is missing and worth keeping, append a one-liner.
3. Respect depth: brief ≤60w, standard ≤150w, deep ≤350w.

## Output Format
The exact shape from Concept Explainer (definition + intuition + when + gotcha [+alts/refs if deep]).
