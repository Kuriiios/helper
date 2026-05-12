# Personal App Monorepo — Agent Instructions

This repository is a **personal software workshop**: a collection of small, focused web apps that help me live my day-to-day life better. Each app lives in its own top-level folder (`food/`, `body/`, …) and is independently buildable.

The root `.github/` directory hosts a **meta-agent system**: agents whose job is to *design and produce other agents, instructions, and prompts* for new daily-life apps. Use them whenever you scaffold a new app or extend an existing one.

## Repository Layout

```
personal_app/
├── .github/                    ← meta-agent factory (THIS LEVEL)
│   ├── copilot-instructions.md ← this file
│   ├── agents/                 ← meta-agents (build other agents)
│   ├── instructions/           ← shared/cross-app instruction files
│   ├── prompts/                ← reusable scaffolding prompts
│   └── agent_space/            ← long-term memory & operating manual
├── food/                       ← Stove & Spark recipe app
│   └── .github/                ← app-specific agents/instructions/prompts
├── body/                       ← Ironman + aesthetic training app
│   └── .github/                ← app-specific agents/instructions/prompts
├── hub/                        ← umbrella launchpad + daily morning email
│   └── .github/                ← orchestrator agents/instructions
└── … future apps
```

**Cardinal rule:** every app lives in its own folder and owns its own `.github/`. The root `.github/` never contains app-specific knowledge — only meta-knowledge about *how to build apps and agents*.

**Hub special case:** `hub/` is the orchestrator — it may *exec* sibling apps' CLI scripts (e.g. `npm --prefix ../body run snapshot`) and consume their JSON output, but MUST NOT import their TypeScript directly. Cross-app contracts must be JSON over stdout / file reads.

## Tech Baseline (default for new apps)

Unless an app's domain demands otherwise:

| Layer       | Choice                                             |
|-------------|----------------------------------------------------|
| Framework   | Next.js 14 App Router (`src/app/`)                 |
| Language    | TypeScript 5 (strict)                              |
| Styling     | Tailwind CSS 3.4, utility-first, no CSS files      |
| Icons       | `lucide-react` (named imports only)                |
| Data        | Static JSON in `src/data/`, no DB                  |
| State       | Server Components first; `useState` only when needed |
| Tests       | `vitest` for `src/lib/` pure functions             |

## Meta-Agent Roster (root `.github/agents/`)

| Task                                                                   | Agent                                                             |
|------------------------------------------------------------------------|-------------------------------------------------------------------|
| Translate a life problem into an app concept and PRD                   | [Life Product Manager](.github/agents/life-product-manager.agent.md) |
| Design the agent roster for a new app and write each `*.agent.md`      | [Agent Architect](.github/agents/agent-architect.agent.md)        |
| Author a `*.instructions.md` file (file/folder rules)                  | [Instruction Author](.github/agents/instruction-author.agent.md)  |
| Author a `*.prompt.md` file (a reusable command)                       | [Prompt Author](.github/agents/prompt-author.agent.md)            |
| Bootstrap a new app folder with the baseline stack and `.github/` tree | [App Scaffolder](.github/agents/app-scaffolder.agent.md)          |

## Cross-App Conventions

When you build any app in this repo, you MUST follow these shared instruction files:

- [Agent file format](.github/instructions/agent-file-format.instructions.md)
- [Instruction file format](.github/instructions/instruction-file-format.instructions.md)
- [Prompt file format](.github/instructions/prompt-file-format.instructions.md)
- [Daily-life app conventions](.github/instructions/daily-life-app-conventions.instructions.md)

## Workflow for a New App

1. **Frame** the problem with the [Life Product Manager](.github/agents/life-product-manager.agent.md) → produces `docs/PRD.md`.
2. **Scaffold** with the [App Scaffolder](.github/agents/app-scaffolder.agent.md) → creates the folder, `package.json`, Next.js skeleton, and an empty `.github/` subtree.
3. **Design the agent roster** with the [Agent Architect](.github/agents/agent-architect.agent.md) → produces `<app>/.github/agents/*.agent.md`.
4. **Author file rules** with the [Instruction Author](.github/agents/instruction-author.agent.md) → produces `<app>/.github/instructions/*.instructions.md`.
5. **Author commands** with the [Prompt Author](.github/agents/prompt-author.agent.md) → produces `<app>/.github/prompts/*.prompt.md`.
6. **Cross-app integration**: if the app reads data from a sibling app (e.g. `body/` reads `food/src/data/recipes/`), document the contract in both apps' `copilot-instructions.md`.

## Constraints

- DO NOT install heavy backends, databases, or auth unless the app's PRD explicitly requires it.
- DO NOT duplicate meta-instructions inside an app's `.github/` — link to the root files instead.
- DO NOT couple two apps directly through code imports across folders. Cross-app communication = read-only file reads at build time.
- ALWAYS keep app folders independently buildable (each has its own `package.json` and `npm install`).
