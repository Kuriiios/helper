---
name: generate-prompt
description: "Author a *.prompt.md reusable command for an app. Delegates to the Prompt Author."
---

Author a prompt file from this command brief:

```
${input}
```

${app ? `Target app folder: ${app}` : ''}
${delegates ? `Should delegate to: ${delegates}` : ''}

## Rules

1. Delegate to the [Prompt Author](../agents/prompt-author.agent.md).
2. The prompt must have ONE primary purpose and ONE primary output.
3. `${input}` is mandatory; document any additional named placeholders in the Rules section.
4. Every step in the prompt's body must link to the agent that owns it.
5. Output must validate against [prompt-file-format.instructions.md](../instructions/prompt-file-format.instructions.md).

## Output Format

```
Path:         <absolute path>
Placeholders: [${input}, …]
Delegates to: [Agent A](path), [Agent B](path)
Output:       <one-line description of the artefact>
```
