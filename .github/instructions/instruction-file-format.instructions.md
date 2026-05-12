---
applyTo: "**/.github/instructions/*.instructions.md"
---

# Instruction File Format

`*.instructions.md` files are scoped rule sheets that apply automatically to a glob of source files. They are how we enforce conventions without restating them in every prompt.

## Required Front Matter

```yaml
---
applyTo: "src/data/recipes/**"        # Glob (or comma-separated globs) of files this rule sheet governs
---
```

The `applyTo` glob MUST be as narrow as possible. A rule sheet that applies to `**/*` is a smell — split it into focused sheets.

## Body Structure

1. **Title** — `# <Topic> Rules`
2. **Required fields / shape** — for data files: the JSON/TS schema. For source files: the import order, naming conventions, etc.
3. **Allowed values** — enums or tables of permitted strings, sizes, units.
4. **Validation hooks** — link to the agent or script that verifies compliance.
5. **Examples** — at least one *good* example. Optionally one *anti-pattern* with explanation.

## Style Rules

- Lead with the rule, then the rationale (one sentence). Don't bury the rule in prose.
- Use tables for value enums. Use code blocks for schemas.
- Cross-link to the agent that owns the rule (e.g. *"Run [Hardware Filter](../agents/hardware-filter.agent.md) before committing"*).
- Never paste large code samples — link to the canonical type definition instead.

## Example Skeleton

```markdown
---
applyTo: "src/data/workouts/**"
---

# Workout Data File Rules

All files in `src/data/workouts/` are JSON, one per workout template. Filename = `{slug}.json`.

## Required Fields
\`\`\`json
{ "slug": "...", "type": "HIIT" | "TRIATHLON_*", … }
\`\`\`

## Allowed Values
| Field | Allowed |
|-------|---------|
| type  | HIIT, TRIATHLON_SWIM, TRIATHLON_BIKE, TRIATHLON_RUN, BRICK |

## Validation
Run [Coach HIIT](../agents/coach-hiit.agent.md) on any new HIIT workout before committing.
```
