---
name: ml-project
description: "Plan a full supervised ML project from dataset to reviewed baseline."
---

Plan a supervised ML project on:

```
dataset:  ${input}
target:   ${target}
task:     ${task ? task : 'binary'}
deadline: ${deadline ? deadline : '1 week'}
```

## Rules
1. Delegate to [Orchestrator](../agents/orchestrator.agent.md). Expected chain:
   EDA Runner → Feature Engineer → ML Leakage Detector → Model Selector → Code Reviewer
2. Each step must state inputs + handoff artefact.
3. Final deliverable: trained baseline + leakage-clean feature pipeline + review verdict.

## Output Format
Goal + done-when line + 5-row plan table + final-deliverable line.
