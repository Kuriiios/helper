---
name: review-my-code
description: "Review Python data/ML/API code for correctness, performance, security, and leakage."
---

Review the code below.

```
${input}
```

${focus ? `Focus: ${focus}` : 'Focus: all (correctness, perf, security, leakage, style, tests)'}

## Rules
1. Delegate to [Code Reviewer](../agents/code-reviewer.agent.md).
2. For ML code, also invoke [ML Leakage Detector](../agents/ml-leakage-detector.agent.md) and merge findings.
3. Verdict must be one of SHIP | SHIP-WITH-FIXES | BLOCK; no critical findings allowed in SHIP.

## Output Format
Verdict line + counts + findings table (`# / Sev / file:line / Finding / Fix`).
