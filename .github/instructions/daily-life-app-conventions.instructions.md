---
applyTo: "**/src/**/*.{ts,tsx,json}"
---

# Daily-Life App Conventions

These rules apply to every app in this monorepo (`food/`, `body/`, …). They exist so I can context-switch between apps without re-learning project structure.

## Stack (default; deviate only when the PRD requires it)

| Layer     | Choice                                          |
|-----------|-------------------------------------------------|
| Framework | Next.js 14 App Router                           |
| Language  | TypeScript 5 strict                             |
| Styling   | Tailwind 3.4 utility-first                      |
| Icons     | `lucide-react`, named imports only              |
| Data      | Static JSON in `src/data/`                      |
| Tests     | `vitest` for pure functions in `src/lib/`       |

## Folder Layout (every app)

```
<app>/
├── package.json
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── src/
│   ├── app/                # Routes (Server Components by default)
│   ├── components/         # Client + presentational components
│   ├── lib/                # Pure logic, types, deterministic generators
│   ├── data/               # JSON datasets
│   └── __tests__/          # Vitest specs for src/lib/
├── docs/                   # PRD, ARCHITECTURE, samples
└── .github/
    ├── copilot-instructions.md
    ├── agents/
    ├── instructions/
    └── prompts/
```

## Code Rules

- **Server Components by default.** Add `"use client"` only when using hooks or browser APIs, and place it at the very top of the file.
- **All shared types live in `src/lib/types.ts`.** Never re-declare a domain type in a component file.
- **Pure functions only in `src/lib/`** (no React, no fetch). They must be unit-testable in isolation.
- **No external runtime data fetching.** All datasets are imported statically from `src/data/`.
- **Slug = filename.** A data record with `slug: "foo-bar"` lives at `src/data/<dir>/foo-bar.json`.

## Cross-App Reads

When app A reads data from app B's data folder (e.g. `body/` reading `../food/src/data/recipes/`):

- Use a typed loader in `<app>/src/lib/<sibling>-bridge.ts` that imports from a relative path.
- Document the contract in BOTH apps' `copilot-instructions.md` (which fields are read, what happens if the sibling is missing).
- Never write into a sibling app's folder.

## Tailwind Rules

- No custom CSS files for component styles.
- `globals.css` contains only `@tailwind base/components/utilities`.
- Add design tokens to `tailwind.config.ts` (`extend`, never override).
- Each app may define its own brand color tokens (e.g. `brand-green` for food, `brand-iron` for body).
