# DECISIONS

Architectural decision log. One row per decision. Append-only; mark superseded entries.

| Date       | ID   | Decision                                            | Why                                                            | Status |
|------------|------|-----------------------------------------------------|----------------------------------------------------------------|--------|
| 2026-05-01 | D-01 | Default dataframe lib = `polars`                    | Faster, lazy, modern API; `pandas` only for ecosystem interop  | Active |
| 2026-05-01 | D-02 | Default vector DB local = `chromadb`                | Zero-config, persistent, OK at <1M vectors                     | Active |
| 2026-05-01 | D-03 | Default embedder = `bge-small-en-v1.5`              | Top MTEB/size ratio, free, 384-d, runs on CPU                  | Active |
| 2026-05-01 | D-04 | LLM access via `litellm` only                       | Provider switching without code change                         | Active |
| 2026-05-01 | D-05 | API stack = FastAPI + pydantic v2                   | Async, OpenAPI, fast validation                                | Active |
| 2026-05-01 | D-06 | Quick UI = Streamlit (Gradio for ML demos)          | Lowest time-to-prototype                                       | Active |
| 2026-05-01 | D-07 | Notebook-light: logic in `src/`, notebooks are glue | Testable, diffable, reusable                                   | Active |
| 2026-05-01 | D-08 | Eval-first: write the eval set before the model     | Forces problem definition, prevents vibes-driven tuning        | Active |
