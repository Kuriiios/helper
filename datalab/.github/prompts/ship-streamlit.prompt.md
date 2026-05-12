---
name: ship-streamlit
description: "Build a Streamlit (or Gradio) data app from a one-line description."
---

Build a quick UI for:

```
goal:    ${input}
source:  ${source ? source : '(propose loader)'}
lib:     ${lib ? lib : 'streamlit'}
```

## Rules
1. Delegate to [Streamlit Coder](../agents/streamlit-coder.agent.md).
2. Apply P-FE-01: glue in `app.py`, logic in `src/`, cache loaders.
3. Provide the run command (`uv run streamlit run app.py`).

## Output Format
`app.py` (≤ 80 lines) + any thin helper, then the run command.
