---
applyTo: "**/.github/prompts/*.prompt.md"
---

# Prompt File Format

`*.prompt.md` files are reusable, parameterised commands. Each prompt is a single intent (*"generate a meal plan"*, *"compute today's calories"*) that delegates to one or more agents.

## Required Front Matter

```yaml
---
name: prompt-name-kebab
description: "One sentence describing what the prompt does and what it returns."
---
```

## Body Structure

1. **Opening line** — restate the goal in plain language, then a fenced block with `${input}` (and any other named placeholders).
2. **Rules** — numbered list of the constraints the agent must respect when running the prompt.
3. **Delegation** — explicit links to the agents responsible for each step.
4. **Output format** — show the expected response shape (table, JSON, structured text).

## Placeholder Conventions

- `${input}` — primary user input (always present).
- `${city}`, `${date}`, `${targetCalories}`, … — additional named slots. Document each in the Rules section.
- Conditional sections use ternary syntax in the body: `${city ? \`Location: ${city}\` : ''}`.

## Style Rules

- Each prompt has ONE primary output. If the user expects two artefacts, split into two prompts.
- Prompts must NOT redefine the agent's behaviour — they parameterise and orchestrate it.
- Always end with an explicit *"Output format"* section so the response is checkable.

## Example Skeleton

```markdown
---
name: generate-hiit-session
description: "Produce a 10–15 min equipment-free HIIT session targeting the requested muscle groups."
---

Generate a HIIT session for the following request:

\`\`\`
${input}
\`\`\`

${duration ? `Target duration: ${duration} minutes` : 'Default duration: 12 minutes'}

## Rules
1. Delegate exercise selection and sequencing to [Coach HIIT](../agents/coach-hiit.agent.md).
2. The session must include warm-up (60–90 s), 6–10 work intervals, and cooldown (60 s).
3. No equipment beyond a pull-up bar.

## Output Format
A `WorkoutSession` JSON object matching `src/lib/types.ts`, followed by a human-readable summary table.
```
