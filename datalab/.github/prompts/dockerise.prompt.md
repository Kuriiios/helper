---
name: dockerise
description: "Produce a multi-stage Dockerfile + .dockerignore for a Python app."
---

Containerise the following app.

```
type:       ${input}                # fastapi | worker | streamlit | jupyter | cli
entrypoint: ${entrypoint ? entrypoint : '(infer from type)'}
python:     ${python ? python : '3.11'}
sys_deps:   ${sysDeps ? sysDeps : 'none'}
```

## Rules
1. Delegate to [Docker Packager](../agents/docker-packager.agent.md). Apply P-OPS-01.
2. Multi-stage required; non-root user; no `latest` tag.
3. Include `.dockerignore`.

## Output Format
`Dockerfile` + `.dockerignore` (+ optional `docker-compose.yml`).
