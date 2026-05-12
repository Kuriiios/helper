---
name: structure-repo
description: "Decide monorepo vs polyrepo and produce the folder topology + package boundaries."
---

Structure the repository for:

```
services:        ${input}
team_size:       ${teamSize ? teamSize : '1'}
release_cadence: ${cadence ? cadence : 'lockstep'}
languages:       ${langs ? langs : 'python'}
```

## Rules
1. Delegate to [Repo Structurer](../agents/repo-structurer.agent.md). Apply P-ARCH-03.
2. State dep DAG explicitly; no cycles, no service-to-service imports.
3. Hand off to [Python Scaffolder](../agents/python-scaffolder.agent.md) for each package.

## Output Format
Topology line + folder tree + packages table + dep DAG.
