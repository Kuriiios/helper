---
name: ship-fastapi
description: "Design then implement a FastAPI service from a use-case description."
---

Ship a FastAPI service for:

```
use_case:    ${input}
data_model:  ${dataModel ? dataModel : '(propose minimal model)'}
auth:        ${auth ? auth : 'API key (Bearer)'}
```

## Rules
1. Run the chain:
   1. [API Designer](../agents/api-designer.agent.md) — produce contract (resources, endpoints, sample)
   2. [FastAPI Coder](../agents/fastapi-coder.agent.md) — implement routers, schemas, deps, smoke tests
   3. [Code Reviewer](../agents/code-reviewer.agent.md) — review with focus=security+correctness
2. Follow P-API-01 layout. Use pydantic v2.
3. Provide `uv run uvicorn ...` command at the end.

## Output Format
- API spec block
- File tree + each file content (router, schemas, deps, main, smoke test)
- Review verdict (SHIP | SHIP-WITH-FIXES | BLOCK) + finding table
