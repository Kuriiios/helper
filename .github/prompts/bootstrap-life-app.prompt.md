---
name: bootstrap-life-app
description: "End-to-end scaffolding flow for a new daily-life app: PRD → folder tree → agent roster → instructions → prompts. Returns a checklist of artefacts produced."
---

Bootstrap a new app from this brief:

```
${input}
```

${integrations ? `Cross-app integrations needed: ${integrations}` : ''}

## Rules

1. **Step 1 — PRD.** Delegate to the [Life Product Manager](../agents/life-product-manager.agent.md). It must save `<app>/docs/PRD.md` and confirm the three-question app-worthiness gate. If the gate fails, stop and emit a Feature Proposal instead.
2. **Step 2 — Scaffold.** Delegate to the [App Scaffolder](../agents/app-scaffolder.agent.md). It creates the folder tree, baseline configs, and a placeholder `copilot-instructions.md` with an empty *Agent Delegation* table.
3. **Step 3 — Agents.** Delegate to the [Agent Architect](../agents/agent-architect.agent.md) with the PRD path. It writes every `<app>/.github/agents/*.agent.md` and updates the *Agent Delegation* table.
4. **Step 4 — Instructions.** For each data folder and convention surface in the app, delegate to the [Instruction Author](../agents/instruction-author.agent.md). One file per glob, no broader than `src/<area>/**`.
5. **Step 5 — Prompts.** For each recurring command implied by the PRD's core loop, delegate to the [Prompt Author](../agents/prompt-author.agent.md).
6. **Step 6 — Cross-app contracts.** If `${integrations}` was provided, write the contract section in BOTH apps' `copilot-instructions.md`.

## Output Format

A markdown checklist of artefacts produced, grouped by step:

```markdown
### Step 1 — PRD
- [x] <app>/docs/PRD.md

### Step 2 — Scaffold
- [x] <app>/package.json
- [x] <app>/src/app/layout.tsx
- [x] <app>/.github/copilot-instructions.md (placeholder)
…

### Step 3 — Agents
- [x] <app>/.github/agents/<role>.agent.md
…

### Step 4 — Instructions
- [x] <app>/.github/instructions/<topic>.instructions.md
…

### Step 5 — Prompts
- [x] <app>/.github/prompts/<command>.prompt.md
…

### Step 6 — Cross-app contracts
- [x] <app>/.github/copilot-instructions.md updated
- [x] <sibling>/.github/copilot-instructions.md updated
```

End with the next-step command for the human:
`cd <app> && npm install && npm run dev`.
