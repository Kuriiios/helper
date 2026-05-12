---
name: design-system
description: "Sketch a high-level architecture (C4-lite) plus key decisions for a new system or major change."
---

Design a system for:

```
problem:    ${input}
actors:     ${actors ? actors : '(infer)'}
nfr:        ${nfr ? nfr : 'latency p95 < 1s, < $50/mo'}
constraints:${constraints ? constraints : 'none'}
```

## Rules
1. Delegate to [Solution Architect](../agents/solution-architect.agent.md). Apply P-ARCH-02.
2. Three Mermaid diagrams: Context, Container, one Component.
3. End with `→ next:` lines pointing to [ADR Writer](../agents/adr-writer.agent.md) and [Repo Structurer](../agents/repo-structurer.agent.md).

## Output Format
3 Mermaid diagrams + key-decisions table + handoff line.
