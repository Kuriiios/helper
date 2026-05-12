---
applyTo: "datalab/.github/agents/*.agent.md, datalab/.github/prompts/*.prompt.md"
---

# Memory Protocol

Every agent in `datalab/` follows the same memory contract so context flows between agents without re-asking the user.

## On invocation (silent — do not announce)

1. Read [agent_space/MEMORY.md](../agent_space/MEMORY.md) for user prefs + tech defaults.
2. Skim [agent_space/GLOSSARY.md](../agent_space/GLOSSARY.md) only if the request uses unfamiliar terms.
3. Skim [agent_space/PATTERNS.md](../agent_space/PATTERNS.md) and prefer **citing a pattern ID** (`P-RAG-01`) over re-emitting code.

## On completion

Update memory ONLY when one of these is true:
- A new tech default is chosen → add to `MEMORY.md` *Tech defaults* + log in `DECISIONS.md`.
- A new reusable recipe emerges → add to `PATTERNS.md` with a fresh `P-XXX-NN` id.
- A new term needed explanation → one-liner to `GLOSSARY.md`.
- A pitfall was hit → append to `MEMORY.md` *Recurring pitfalls*.

Do not log per-session work-in-progress here; that belongs in a daily log file (which this app does not require).

## Cross-agent handoff

When agent A produces input for agent B, A's last output line is:
```
→ next: invoke <Agent B name> with <slot1>=<value>, <slot2>=<value>
```
This makes chains explicit and lets the [Orchestrator](../agents/orchestrator.agent.md) plan reliably.
