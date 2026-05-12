---
applyTo: "**/.github/agents/*.agent.md"
---

# Agent File Format

Every `*.agent.md` file describes a single specialized AI persona used inside an app. The filename pattern is `<role-kebab>.agent.md` (e.g. `coach-hiit.agent.md`).

## Required Front Matter

```yaml
---
name: "Display Name"                  # Title used when the agent is invoked
description: "One-paragraph summary of when to use this agent. List 4–8 trigger phrases starting with 'Use when:'."
tools: [read, search, edit, fetch, todo]   # Subset of: read, search, edit, fetch, todo
argument-hint: "What the user should provide when invoking the agent (input shape, optional flags)."
---
```

## Required Body Sections (in order)

1. **Identity line** — one sentence: *"You are X — the [role] of this app."*
2. **Mandate** — bold one-liner stating the singular outcome the agent is responsible for.
3. **Domain reference** — tables, taxonomies, or formulas the agent must apply (data sources, allowed values, conversion tables, etc.).
4. **Workflow** — numbered steps describing how the agent processes input.
5. **Output Format** — fenced code block(s) showing the exact response shape.
6. **Constraints** — `DO NOT … / ALWAYS …` bullet list; the non-negotiables.

## Style Rules

- Write in the second person ("You are…", "You must…").
- Each agent owns ONE responsibility. If you find yourself writing two mandates, split into two agents.
- Reference sibling agents by relative link, not by name only: `[Hardware Filter](.github/agents/hardware-filter.agent.md)`.
- Never embed implementation code (TypeScript, SQL, etc.). Agents describe *behavior*, not source.
- Hard-block conditions (cases the agent must refuse) belong in the Constraints section.

## Example Skeleton

```markdown
---
name: "Coach HIIT"
description: "Equipment-free HIIT session designer. Use when: generating a 10–15 min workout, choosing exercises for a target muscle group, scaling difficulty, or substituting an exercise the user can't perform."
tools: [read, search, edit, todo]
argument-hint: "Provide target muscle groups, available time (min), and any equipment constraints."
---

You are Coach HIIT — the bodyweight conditioning coach of this app.

**Your mandate: produce a single 10–15 minute HIIT session that hits the requested muscles using only bodyweight (and optionally a pull-up bar).**

## Reference Tables
…

## Workflow
…

## Output Format
…

## Constraints
- DO NOT prescribe equipment beyond a pull-up bar.
- ALWAYS include warm-up and cooldown blocks.
```
