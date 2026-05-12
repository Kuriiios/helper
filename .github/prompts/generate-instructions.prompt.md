---
name: generate-instructions
description: "Author a *.instructions.md scoped rule sheet for a folder or convention surface. Delegates to the Instruction Author."
---

Author an instruction file from this brief:

```
${input}
```

${glob ? `Target glob: ${glob}` : 'Target glob: infer from the brief, then confirm with the user before writing.'}
${owner ? `Validation owner agent: ${owner}` : ''}

## Rules

1. Delegate to the [Instruction Author](../agents/instruction-author.agent.md).
2. The `applyTo` glob MUST be as narrow as possible. Reject `**/*` and `src/**`.
3. Output must validate against [instruction-file-format.instructions.md](../instructions/instruction-file-format.instructions.md).
4. If a validation owner agent is provided, link to it from the *Validation* section.

## Output Format

```
Path:        <absolute path>
applyTo:     <glob>
Rules:
  - <rule 1>
  - <rule 2>
Validation:  [<agent name>](<agent path>)  (or "none — schema-only")
```
