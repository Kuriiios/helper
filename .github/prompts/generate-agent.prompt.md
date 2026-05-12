---
name: generate-agent
description: "Draft a single *.agent.md file for an existing app from a one-line role brief. Delegates to the Agent Architect."
---

Draft a new agent file for the following role brief:

```
${input}
```

${app ? `Target app folder: ${app}` : 'Target app folder: ask the user before writing.'}

## Rules

1. Delegate the full draft to the [Agent Architect](../agents/agent-architect.agent.md).
2. The output must validate against [agent-file-format.instructions.md](../instructions/agent-file-format.instructions.md): front matter (`name`, `description`, `tools`, `argument-hint`) and body sections (Identity, Mandate, Domain reference, Workflow, Output Format, Constraints).
3. Save the file to `${app}/.github/agents/<role-kebab>.agent.md`.
4. After writing, append a row to `${app}/.github/copilot-instructions.md`'s *Agent Delegation* table.

## Output Format

```
Path:    <absolute path of new agent file>
Role:    <one-line scope statement>
Tools:   [read, search, …]
Index:   updated → <app>/.github/copilot-instructions.md
```
