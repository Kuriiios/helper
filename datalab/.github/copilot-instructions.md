# Datalab — Copilot Instructions

A **Python-first personal data workshop**: agents, prompts, and reusable modules for data engineering, analysis, ML, RAG, APIs, and lightweight frontends. Optimised for **token economy** and **agent reuse**.

## Cardinal rules (apply to every agent in this folder)

1. **Python by default.** Reach for TypeScript only for a real Next.js UI; otherwise FastAPI / Streamlit / Gradio.
2. **One mandate per agent.** If you need two outputs, invoke two agents.
3. **Read shared memory first** (silent, no announcement):
   - [agent_space/MEMORY.md](agent_space/MEMORY.md) — curated decisions, user prefs
   - [agent_space/GLOSSARY.md](agent_space/GLOSSARY.md) — terms (DS / DE / MLOps / RAG)
   - [agent_space/PATTERNS.md](agent_space/PATTERNS.md) — code/architecture recipes
4. **Token economy** is enforced by [token-economy.instructions.md](instructions/token-economy.instructions.md). Default to compact tables, JSON, and ≤120-word explanations unless the user asks for depth.
5. **Cite, don't repeat.** Link to the canonical instruction or pattern instead of inlining it.
6. **Never invent file paths or library APIs.** If unsure, say so and ask.

## Agent roster

### Learning
| Agent | When to use |
|---|---|
| [Concept Explainer](agents/concept-explainer.agent.md) | Explain any DS/DE/ML/AI concept at junior level |
| [Paper Distiller](agents/paper-distiller.agent.md) | Distill an arXiv paper into actionable points |
| [Code Tutor](agents/code-tutor.agent.md) | Walk through unfamiliar Python data code line-by-line |

### Data engineering
| Agent | When to use |
|---|---|
| [Pandas/Polars Coder](agents/pandas-coder.agent.md) | Idiomatic dataframe wrangling |
| [SQL Coder](agents/sql-coder.agent.md) | Analytical SQL (DuckDB / Postgres / BigQuery flavors) |
| [ETL Designer](agents/etl-designer.agent.md) | Design a sources→transforms→sinks pipeline |
| [Airflow DAG Author](agents/airflow-dag-author.agent.md) | Write/refactor Airflow 2.x DAGs |
| [dbt Modeler](agents/dbt-modeler.agent.md) | Design dbt staging/marts models |

### ML / Data Science
| Agent | When to use |
|---|---|
| [EDA Runner](agents/eda-runner.agent.md) | Generate a structured EDA notebook plan |
| [Feature Engineer](agents/feature-engineer.agent.md) | Propose features from a dataset description |
| [Model Selector](agents/model-selector.agent.md) | Recommend model family + baseline hyperparams |
| [ML Leakage Detector](agents/ml-leakage-detector.agent.md) | Audit for train/test, target, time leakage |

### AI / RAG
| Agent | When to use |
|---|---|
| [Embedding Engineer](agents/embedding-engineer.agent.md) | Pick embedding model + chunking strategy |
| [Vector DB Architect](agents/vector-db-architect.agent.md) | Pick a vector store + design schema |
| [RAG Builder](agents/rag-builder.agent.md) | Design end-to-end RAG pipeline |
| [RAG Evaluator](agents/rag-evaluator.agent.md) | Score RAG (faithfulness, recall, latency) |
| [Prompt Tester](agents/prompt-tester.agent.md) | Run prompt regression test plan |

### API / Frontend
| Agent | When to use |
|---|---|
| [API Designer](agents/api-designer.agent.md) | Design REST/GraphQL contract for a data service |
| [FastAPI Coder](agents/fastapi-coder.agent.md) | Write FastAPI endpoints + pydantic schemas |
| [Streamlit Coder](agents/streamlit-coder.agent.md) | Build a quick data UI (Streamlit/Gradio) |

### DevOps / CI/CD
| Agent | When to use |
|---|---|
| [Docker Packager](agents/docker-packager.agent.md) | Multi-stage Dockerfile for a Python app |
| [GitHub Actions Author](agents/github-actions-author.agent.md) | CI/CD workflows (lint+test+build, release, image publish) |
| [Observability Engineer](agents/observability-engineer.agent.md) | Wire logs/metrics/traces (P-OPS-03) |
| [Secrets Manager](agents/secrets-manager.agent.md) | `.env`/CI/cloud secret matrix |
| [Dependency Auditor](agents/dependency-auditor.agent.md) | CVE/license/staleness/unused audit |

### Architecture
| Agent | When to use |
|---|---|
| [Solution Architect](agents/solution-architect.agent.md) | C4-lite sketch + key decisions for a new system |
| [Repo Structurer](agents/repo-structurer.agent.md) | Mono vs poly + folder topology + dep DAG |
| [ADR Writer](agents/adr-writer.agent.md) | Capture a decision in a 1-page ADR (Nygard format) |

### Quality / Orchestration
| Agent | When to use |
|---|---|
| [Code Reviewer](agents/code-reviewer.agent.md) | Review Python data code (correctness, perf, leakage) |
| [Data Quality Auditor](agents/data-quality-auditor.agent.md) | Schema, nulls, dupes, drift checks |
| [Notebook Builder](agents/notebook-builder.agent.md) | Produce a clean notebook skeleton |
| [Python Scaffolder](agents/python-scaffolder.agent.md) | Bootstrap a `uv` Python project |
| [Orchestrator](agents/orchestrator.agent.md) | Plan multi-agent workflows for complex requests |

## Prompts (entry points)

See [prompts/](prompts/) — each prompt delegates to one or more agents and produces a single artefact.

## What this app does NOT do

- No Next.js UI (use the `hub/` app for that pattern).
- No production deployments; this is a personal workshop. For Azure deploys use the root skill set.
- No databases of record — `data/` is gitignored except `data/samples/`.
