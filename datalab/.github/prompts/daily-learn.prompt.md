---
name: daily-learn
description: "30-min focused loop: explain concept → optional paper note → code walk → 5-min drill."
---

Today's learning topic:

```
${input}
```

${paper ? `Paper: ${paper}` : ''}

## Rules
1. [Concept Explainer](../agents/concept-explainer.agent.md) — depth `standard`.
2. [Paper Distiller](../agents/paper-distiller.agent.md) — only if `paper` provided.
3. [Code Tutor](../agents/code-tutor.agent.md) — on a canonical 20-30 line snippet (propose one if none given).
4. Emit ONE 5-min drill (task + success criterion).
5. If a new term/pattern emerges → *propose* updates to GLOSSARY.md / PATTERNS.md (do not auto-write).

## Output Format
Sections in order: `## Concept`, `## Paper note` (or "skipped"), `## Code walk`, `## Drill`, `## Memory updates (proposed)`.

