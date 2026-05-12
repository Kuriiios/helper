# MEMORY — Datalab

> Curated, distilled long-term memory shared by every agent in this app. Read at session start. Update when something is worth remembering in a week.

## User profile

- **Role:** Junior Data Consultant / Data Scientist / AI Dev.
- **Strengths to grow:** ML modelling, RAG pipelines, FastAPI services, data-eng tooling.
- **Wants:** Python-first, learn-by-doing, token-efficient agent answers.
- **Default tone:** concise, junior-friendly, *show the why before the syntax*.

## Tech defaults (deviate only on explicit request)

| Concern              | Default                                                       |
|----------------------|---------------------------------------------------------------|
| Env / packaging      | `uv` (preferred) or `pip-tools`                               |
| Lint / format        | `ruff` (lint+format), `pyright` strict, `pre-commit`          |
| Tests                | `pytest`, `hypothesis` for property tests                     |
| Dataframes           | `polars` (default), `pandas` when interop required            |
| Local SQL            | `duckdb`                                                      |
| Vector DB (local)    | `chromadb` (zero-config) or `qdrant` (more features)          |
| Vector DB (Postgres) | `pgvector`                                                    |
| Embeddings (local)   | `sentence-transformers` `BAAI/bge-small-en-v1.5`              |
| Embeddings (hosted)  | `text-embedding-3-small` (OpenAI) via `litellm`               |
| LLM gateway          | `litellm` (provider-agnostic)                                 |
| API                  | `FastAPI` + `pydantic` v2                                     |
| Quick UI             | `streamlit`                                                   |

## Conventions

- **Notebook = thin.** All non-trivial logic lives in `src/` modules and is imported.
- **Reproducibility:** every notebook starts with `np.random.seed(42)` and pinned deps.
- **Data hygiene:** raw data → `data/raw/` (read-only); derived → `data/interim/`; final → `data/processed/`.
- **No hardcoded secrets.** `.env` + `pydantic-settings`.

## Decision log links

See [DECISIONS.md](DECISIONS.md) for *why* a default was chosen.

## Recurring pitfalls (do NOT repeat)

- Train/test leakage from group/time-correlated splits.
- Embedding chunks larger than the embedding model's `max_seq_length` (truncated silently).
- Pandas `apply` on row axis when a vectorised op exists.
- Missing `await` on async FastAPI calls.
- Forgetting to evaluate RAG with a frozen test set before tuning.
