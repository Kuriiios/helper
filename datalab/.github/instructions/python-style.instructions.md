---
applyTo: "datalab/**/*.py, datalab/**/pyproject.toml"
---

# Python Style Rules

## Required toolchain

| Tool        | Version / config                                                         |
|-------------|--------------------------------------------------------------------------|
| Python      | 3.11 (pin in `.python-version`)                                          |
| Env mgr     | `uv` (preferred) or `pip-tools`                                          |
| Lint+format | `ruff` (rules: `E,F,I,UP,B,SIM,RUF`); `ruff format` replaces `black`     |
| Types       | `pyright` strict (`strictMode: true`)                                    |
| Tests       | `pytest`, `pytest-cov`; `hypothesis` for property tests                  |

## Style

- Type-annotate every public function. Return types required.
- Prefer `pathlib.Path` over `os.path`. Prefer `pydantic` v2 models over `dict` for structured data.
- Use `dataclass(slots=True, frozen=True)` for value objects when no validation needed.
- Logging: `logging.getLogger(__name__)`, never `print` outside notebooks.
- Async: any I/O-bound function used in FastAPI routes is `async def`.

## Forbidden

- DO NOT use `pandas` row-wise `apply` when a vectorised op exists.
- DO NOT mutate function arguments.
- DO NOT catch bare `Exception` (use specific exception types).
- DO NOT commit secrets — use `.env` + `pydantic-settings`.

## Validation

Run [Code Reviewer](../agents/code-reviewer.agent.md) before committing non-trivial Python.
