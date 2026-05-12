---
name: new-project
description: "Plan a brand-new project end-to-end: architecture → repo → scaffold → CI → secrets → containerise."
---

Bootstrap a new project for:

```
problem:    ${input}
nfr:        ${nfr ? nfr : 'latency p95 < 1s, < $50/mo'}
cloud:      ${cloud ? cloud : 'none'}
```

## Rules
Plan via [Orchestrator](../agents/orchestrator.agent.md). Expected chain:
1. [Solution Architect](../agents/solution-architect.agent.md) — C4-lite + key decisions
2. [Repo Structurer](../agents/repo-structurer.agent.md) — folder topology
3. [Python Scaffolder](../agents/python-scaffolder.agent.md) — uv + ruff + pyright + pytest
4. [GitHub Actions Author](../agents/github-actions-author.agent.md) — `ci.yml`
5. [Secrets Manager](../agents/secrets-manager.agent.md) — `.env`/CI/cloud matrix
6. [Docker Packager](../agents/docker-packager.agent.md) — Dockerfile per service

## Output Format
Goal + done-when + 6-row plan table + final-deliverable line. Do NOT execute the agents — only plan.
