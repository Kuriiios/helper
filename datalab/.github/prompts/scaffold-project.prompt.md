---
name: scaffold-project
description: "Bootstrap a fresh Python project (uv + ruff + pyright + pytest + pre-commit)."
---

Scaffold a Python project.

```
name: ${input}
template: ${template ? template : 'lib'}      # lib | cli | api | notebook
python:   ${python ? python : '3.11'}
```

## Rules
1. Delegate to [Python Scaffolder](../agents/python-scaffolder.agent.md).
2. Apply pattern P-PROJ-01.
3. End with the bootstrap command list.

## Output Format
File tree + each config file content + the bootstrap command block.
