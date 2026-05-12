---
applyTo: "datalab/notebooks/**/*.ipynb"
---

# Notebook Layout Rules

Notebooks are *thin glue*. Heavy logic lives in `src/` and is `import`ed.

## Required cell structure

| # | Cell                | Content                                                                |
|---|---------------------|------------------------------------------------------------------------|
| 1 | Markdown — title    | `# <Notebook title>` + 1-line goal + date                              |
| 2 | Markdown — TOC      | Numbered list of section headings                                      |
| 3 | Code — setup        | imports, `np.random.seed(42)`, `pl.Config.set_tbl_rows(20)`            |
| 4 | Code — config       | paths, params (one cell, no scattered constants)                       |
| 5 | Markdown — § header | `## 1. <Section>`                                                      |
| … | …                   | alternate markdown header → code cell(s)                               |
| N | Markdown — summary  | bullet list: findings, decisions, follow-ups                           |

## Numbering

Filename: `NN_<slug>.ipynb` where `NN` = two-digit order (`01_eda.ipynb`, `02_features.ipynb`).

## Forbidden

- DO NOT define functions > 15 lines in a notebook — move to `src/`.
- DO NOT leave `# TODO` cells without an entry in the summary section.
- DO NOT commit notebooks with stale outputs from a different dataset version.

## Validation

Use [Notebook Builder](../agents/notebook-builder.agent.md) when creating a new notebook.
