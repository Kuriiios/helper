---
name: eval-rag
description: "Run RAG quality eval comparing baseline vs candidate on a frozen gold set."
---

Evaluate the RAG chain.

```
chain_entrypoint: ${input}
gold_set:         ${gold ? gold : 'tests/data/gold.jsonl'}
candidate_label:  ${candidate ? candidate : 'v_next'}
```

## Rules
1. Delegate to [RAG Evaluator](../agents/rag-evaluator.agent.md).
2. Use the same gold set for baseline and candidate.
3. Apply default thresholds (faithfulness ≥ 0.85, context_recall ≥ 0.80, answer_relevance ≥ 0.80).

## Output Format
The eval report shape (header + metrics table with Δ + verdict + worst-3 cases).
