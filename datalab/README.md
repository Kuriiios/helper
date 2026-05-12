# Datalab

Personal **Python-first data workshop**. Not a Next.js app — a portable toolkit of agents, prompts, and reusable Python scaffolds for my work as a junior Data Consultant / Data Scientist / AI Dev.

## What lives here

| Path                      | Purpose                                                              |
|---------------------------|----------------------------------------------------------------------|
| `.github/agents/`         | Specialised AI personas (one mandate each, ≤80 lines, token-thrifty) |
| `.github/prompts/`        | Reusable parameterised commands that orchestrate agents              |
| `.github/instructions/`   | Auto-applied rule sheets (Python style, notebook layout, data shape) |
| `.github/agent_space/`    | Long-term shared memory between agents (curated, versioned)          |
| `src/`                    | Reusable Python modules (RAG, embeddings, eval harness)              |
| `notebooks/`              | Working notebooks (kept thin — logic lives in `src/`)                |
| `data/`                   | Local datasets (gitignored except `data/samples/`)                   |

## Stack

- Python 3.11, `uv` for envs, `ruff` + `pyright` for lint/type, `pytest` for tests
- Data: `polars` (preferred) / `pandas`, `duckdb`, `pyarrow`
- ML: `scikit-learn`, `xgboost`, `lightgbm`, `pytorch` (when needed)
- LLM/RAG: `sentence-transformers`, `chromadb` / `qdrant-client` / `pgvector`, `litellm`
- API: `FastAPI` + `pydantic` v2
- Frontend (lightweight): `streamlit` / `gradio`; only reach for Next.js when a real UI is needed

## How to use the agents

Open a Copilot Chat in this folder and invoke an agent or prompt by name. Each agent is single-purpose; chain them via the `[Orchestrator](.github/agents/orchestrator.agent.md)` when a task spans multiple steps.

Always-read shared memory: [agent_space/MEMORY.md](.github/agent_space/MEMORY.md), [GLOSSARY.md](.github/agent_space/GLOSSARY.md), [PATTERNS.md](.github/agent_space/PATTERNS.md).
