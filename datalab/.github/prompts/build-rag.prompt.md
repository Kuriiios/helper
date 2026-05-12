---
name: build-rag
description: "End-to-end RAG pipeline design with embedder, vector store, retriever, generator, and eval harness."
---

Build a RAG pipeline for:

```
corpus:        ${input}
latency_p95:  ${latency ? latency : '2s'}
freshness:    ${freshness ? freshness : 'rebuild nightly'}
provider:     ${provider ? provider : 'litellm + gpt-4o-mini'}
constraints:  ${constraints ? constraints : 'none'}
```

## Rules
1. Run the chain (Orchestrator-style):
   1. [Embedding Engineer](../agents/embedding-engineer.agent.md) — pick model + chunking
   2. [Vector DB Architect](../agents/vector-db-architect.agent.md) — pick store + schema
   3. [RAG Builder](../agents/rag-builder.agent.md) — produce file layout + skeleton
2. Apply pattern P-RAG-01 (baseline) or P-RAG-02 (hybrid) per quality target.
3. The eval harness (`src/rag/eval.py`) is mandatory — do not skip.

## Output Format
A combined report:
- Embedder + chunking summary table
- Vector store + collection schema table
- File layout tree + Python `chain.py` skeleton
- `→ next: invoke RAG Evaluator` line
