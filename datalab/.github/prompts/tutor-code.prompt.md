---
name: tutor-code
description: "Walk through unfamiliar Python data code line-by-line at junior level."
---

Tutor me on the code below:

```
${input}
```

${focus ? `Focus: ${focus}` : 'Focus: line-by-line if ≤30 lines, else why'}

## Rules
1. Delegate to [Code Tutor](../agents/code-tutor.agent.md).
2. Hard cap 25 explanation lines for ≤80 lines of input.
3. Do not rewrite the code unless `focus=refactor`.

## Output Format
TL;DR + the lines/what/why table + optional `Better if:` bullet.
