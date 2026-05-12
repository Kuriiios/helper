---
name: audit-deps
description: "Audit Python dependencies for CVEs, license risk, staleness, and unused packages."
---

Audit dependencies in:

```
manifest:        ${input}                    # path to pyproject.toml / uv.lock / requirements.txt
license_whitelist:${licenses ? licenses : 'MIT,BSD-2-Clause,BSD-3-Clause,Apache-2.0,MPL-2.0,ISC,PSF-2.0'}
```

## Rules
1. Delegate to [Dependency Auditor](../agents/dependency-auditor.agent.md).
2. Block on any CVE high+ or forbidden license.
3. Always emit reproducible command block.

## Output Format
Audit table per finding + verdict + reproducible command block.
