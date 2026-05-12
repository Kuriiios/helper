---
name: handle-secrets
description: "Design secret handling across local, CI, and cloud environments."
---

Handle secrets for:

```
envs:    ${input}                              # local, ci, staging, prod (any subset)
cloud:   ${cloud ? cloud : 'none'}             # azure | aws | gcp | none
secrets: ${secrets ? secrets : '(infer from app)'}
```

## Rules
1. Delegate to [Secrets Manager](../agents/secrets-manager.agent.md). Apply P-OPS-04.
2. Prefer managed/workload identity over stored keys.
3. Always include `.env.example` and `detect-secrets` pre-commit hook.

## Output Format
Secrets matrix + `settings.py` + `.env.example` + pre-commit excerpt.
