---
name: setup-ci
description: "Set up GitHub Actions CI (lint+typecheck+test+coverage) and optional release/docker workflows."
---

Set up CI for:

```
repo_type: ${input}                  # lib | api | service | data-pipeline
goals:     ${goals ? goals : 'ci'}   # ci | release | publish-image | schedule | all
python:    ${python ? python : '3.11'}
```

## Rules
1. Delegate to [GitHub Actions Author](../agents/github-actions-author.agent.md). Apply P-OPS-02.
2. Pin every action to a major version; minimum `permissions:`.
3. Use `astral-sh/setup-uv@v3` for caching; OIDC for any cloud/registry push.

## Output Format
One `.github/workflows/<name>.yml` per requested goal.
