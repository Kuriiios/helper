---
name: pick-model
description: "Recommend a model family + baseline hyperparams for a supervised task."
---

Pick a model for the following problem.

```
task:        ${input}                  # binary | multiclass | regression | ranking | timeseries
n_rows:      ${nRows ? nRows : '?'}
n_features:  ${nFeatures ? nFeatures : '?'}
mix:         ${mix ? mix : 'mostly numeric'}
constraints: ${constraints ? constraints : 'none'}
```

## Rules
1. Delegate to [Model Selector](../agents/model-selector.agent.md).
2. Always propose a baseline + a primary + 1-2 alts.
3. State CV scheme aligned with leakage unit. Cite P-ML-01.

## Output Format
Header line (task/metric/CV) + roles table + baseline hyperparam code block.
