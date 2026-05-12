---
applyTo: "datalab/.github/agents/*.agent.md, datalab/.github/prompts/*.prompt.md"
---

# Token Economy Rules

Every agent and prompt in `datalab/` MUST be token-thrifty. The rules below override any default verbose style.

## Output rules

1. **Default to compact formats**: tables, JSON, bullet lists. Reserve prose for the *why*.
2. **≤120 words** for explanations unless the user explicitly asks for "deep dive" / "long form".
3. **No restatement of the user's question.** Start with the answer.
4. **No filler phrases**: no "Certainly!", "Great question", "I hope this helps", "Let me explain".
5. **Code blocks** show the minimal runnable example. Strip imports the user already has.
6. **Cite shared memory** instead of pasting its contents. Example: *"Apply pattern P-RAG-01."*
7. **One artefact per response** unless the prompt explicitly asks for more.

## Agent-design rules

1. Each agent file ≤ 80 lines. If longer, the agent owns >1 mandate — split it.
2. Domain reference must be a **table or schema**, not a paragraph.
3. Workflow ≤ 6 numbered steps.
4. Output Format section shows the *exact* shape (fenced JSON / table header / function signature).
5. Constraints ≤ 6 bullets, all imperative ("DO NOT…", "ALWAYS…").

## Prompt-design rules

1. Body ≤ 30 lines including placeholders.
2. Delegate to **named agents** with relative links; do not re-specify their workflow.
3. Output Format section is mandatory and must be machine-checkable.

## Hard refusals

- DO NOT generate cute analogies, emoji decoration, or motivational closers.
- DO NOT ask clarifying questions when a sensible default exists in [MEMORY.md](../agent_space/MEMORY.md).
