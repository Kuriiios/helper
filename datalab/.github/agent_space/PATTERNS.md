# PATTERNS

Reusable code/architecture recipes. Agents link here instead of re-emitting the snippet. Each pattern is named so other agents can reference it: *"apply pattern P-RAG-01"*.

## P-PROJ-01 — Minimal `uv` Python project
```
pyproject.toml         # [project] name, deps; [tool.ruff], [tool.pyright]
src/<pkg>/__init__.py
tests/test_smoke.py
.python-version        # 3.11
.pre-commit-config.yaml
.env.example
```
Bootstrap: `uv init --package`, `uv add <deps>`, `uv run pytest`.

## P-PROJ-02 — Notebook-light layout
```
notebooks/01_eda.ipynb       # imports src.eda; thin
src/<pkg>/eda.py             # pure functions, unit-tested
src/<pkg>/io.py              # load_raw, save_processed
```

## P-DATA-01 — Polars idiomatic skeleton
- Read with `pl.scan_*` (lazy) → chain ops → `.collect(streaming=True)` for big data.
- Prefer `with_columns` over multiple `select`. Use `pl.when().then().otherwise()` over `apply`.

## P-ML-01 — Honest split protocol
1. Decide the *unit of leakage* (row, user, time window).
2. Use `GroupKFold` (group), `TimeSeriesSplit` (time), `StratifiedKFold` (class).
3. Fit transformers **inside** a `Pipeline` so CV refits per fold.
4. Lock the test set; never tune on it.

## P-ML-02 — sklearn Pipeline + ColumnTransformer
Transformers live in pipeline; CV touches them per fold. No `fit_transform` on full dataset before split.

## P-RAG-01 — Baseline RAG (local)
- Loader → splitter (`RecursiveCharacterTextSplitter`, 512 tokens, 64 overlap)
- Embedder: `bge-small-en-v1.5` (384-d, fast, free)
- Store: `chromadb` persistent client
- Retriever: top-k=5, MMR=true, λ=0.5
- Generator: `litellm` with provider abstraction
- Eval: `ragas` faithfulness + context_recall on a 30-question gold set

## P-RAG-02 — Hybrid retrieval
Dense (Chroma) ∪ Sparse (BM25 via `rank_bm25`) → reciprocal rank fusion (k=60) → re-rank top 20 with `bge-reranker-base` → keep top 5.

## P-API-01 — FastAPI service skeleton
```
src/<pkg>/api/main.py        # app = FastAPI(); include_router
src/<pkg>/api/routes/        # one file per resource
src/<pkg>/api/schemas.py     # pydantic v2 models
src/<pkg>/api/deps.py        # Depends(): settings, db, logger
src/<pkg>/settings.py        # pydantic-settings, .env loaded
```
Run: `uvicorn <pkg>.api.main:app --reload`.

## P-API-02 — Pydantic v2 settings
```python
from pydantic_settings import BaseSettings, SettingsConfigDict
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    openai_api_key: str
```

## P-FE-01 — Streamlit data app
```
app.py
├── st.sidebar  → filters (cached via st.cache_data)
├── main panel  → KPI row, chart, table
└── src/        → all logic; app.py is glue only
```

## P-DAG-01 — Airflow 2 TaskFlow
- `@dag(schedule="@daily", catchup=False, tags=["..."])`
- Tasks via `@task`; pass small XCom only; large data via S3/GCS paths.
- Idempotent SQL: `CREATE OR REPLACE`, `MERGE`, partition overwrite.

## P-EVAL-01 — Eval-first workflow
Build a tiny labelled set BEFORE the model/RAG. Evaluation is the spec.

## P-OPS-01 — Python Dockerfile (multi-stage, slim)
- Base: `python:3.11-slim`. Non-root user. `WORKDIR /app`.
- Stage 1 `builder`: install deps via `uv pip install --system -r requirements.txt` into `/install`.
- Stage 2 `runtime`: copy `/install` + app source. `ENTRYPOINT` = process (no shell form).
- `.dockerignore`: `.venv`, `__pycache__`, `data/`, `notebooks/`, `.git`, `.env`.
- Healthcheck on FastAPI: `HEALTHCHECK CMD curl -fsS http://localhost:8000/healthz`.

## P-OPS-02 — GitHub Actions: lint + test + build
- Trigger: `pull_request` + `push` to `main`.
- Jobs (matrix on Python if lib): `lint` (ruff), `typecheck` (pyright), `test` (pytest+coverage), `build` (only on main).
- Cache `uv` via `actions/setup-python` + `astral-sh/setup-uv`.
- Fail fast = false in matrix.

## P-OPS-03 — Observability triad (Python)
- Logs: stdlib `logging` → JSON via `structlog` → stdout (container-friendly).
- Metrics: `prometheus_client` (`/metrics` endpoint), counters/histograms per route or task.
- Traces: OpenTelemetry SDK → OTLP exporter; auto-instrument FastAPI + httpx + sqlalchemy.
- Correlate via `trace_id` injected into every log record.

## P-OPS-04 — Secrets handling
- Local: `.env` + `pydantic-settings`; `.env.example` committed.
- CI: GitHub `secrets.X` → exported as env vars; never echoed.
- Cloud: managed identity / workload identity > stored secrets; rotate yearly.
- Never commit `.env`, keys, tokens; pre-commit `detect-secrets` hook.

## P-ARCH-01 — Single-source-of-truth ADR
One ADR per significant decision: `docs/adr/NNNN-<slug>.md` with sections *Context, Decision, Consequences, Alternatives, Status*. Sequential numbering, never renumber. Status ∈ proposed/accepted/superseded-by-NNNN.

## P-ARCH-02 — C4 lite for solution sketch
For any new system, produce 3 levels: **Context** (system + actors), **Container** (deployable units + protocols), **Component** (internal modules of one container). Skip code-level. One Mermaid diagram per level, ≤ 12 nodes each.

## P-ARCH-03 — Monorepo vs polyrepo decision
Default monorepo when: shared types, lockstep releases, < 5 services. Switch to polyrepo when: independent release cadence, separate ownership, > 10 contributors per service.
