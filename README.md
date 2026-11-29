# Office & STEM Document Skills (`Henry-19/office-document-skills`)

Production-grade AI Agent Skills for executive document intelligence (PDF/DOCX/XLSX), STEM typesetting (Typst, XeLaTeX, native Word OMML equations, live-formula Excel), and Canva-ready 16:9 PowerPoint & Draw.io diagrams.

Compatible with **Google Antigravity**, **Claude Code**, **Cursor**, **Codex**, and any agent supporting [`skills.sh`](https://skills.sh).

[![skills.sh](https://img.shields.io/badge/skills.sh-6_Skills-0a0a0a?style=for-the-badge)](https://skills.sh)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

---

## Quick Install

```bash
# Install all 6 Office & Document skills
npx skills add Henry-19/office-document-skills --all -g

# Or pick interactively
npx skills add Henry-19/office-document-skills -g
```

---

## Included Skills (6)

| Skill | Description | Path |
| :--- | :--- | :--- |
| **`office-doc-intelligence`** | BLUF executive intelligence extraction for PDF, Word, and Excel with zero-hallucination citations. | [`skills/office-doc-intelligence`](skills/office-doc-intelligence) |
| **`presentation-diagram-architect`** | Canva-ready 16:9 `.pptx` pitch decks and native Draw.io (`mxGraph`) architecture diagrams. | [`skills/presentation-diagram-architect`](skills/presentation-diagram-architect) |
| **`office-stem-orchestrator`** | Routes STEM document tasks across Word OMML, Typst/XeLaTeX PDF, and live-formula Excel. | [`skills/office-stem-suite/office-stem-orchestrator`](skills/office-stem-suite/office-stem-orchestrator) |
| **`docx-math-typesetter`** | Native Microsoft Word (`.docx`) documents with editable OMML equations and clean academic styling. | [`skills/office-stem-suite/docx-math-typesetter`](skills/office-stem-suite/docx-math-typesetter) |
| **`pdf-academic-typesetter`** | Publication-grade STEM PDFs using `Typst` and `XeLaTeX` with zero raw-LaTeX leaks. | [`skills/office-stem-suite/pdf-academic-typesetter`](skills/office-stem-suite/pdf-academic-typesetter) |
| **`excel-spreadsheet-architect`** | Financial and engineering `.xlsx` models with live formulas, structured sheets, and audit formatting. | [`skills/office-stem-suite/excel-spreadsheet-architect`](skills/office-stem-suite/excel-spreadsheet-architect) |

---

## Related Skill Suites by `Henry-19`

- **[`agent-governance-skills`](https://github.com/Henry-19/agent-governance-skills)** — Execution velocity, stage-gates, token optimization & YAGNI (5 skills)
- **[`software-engineering-skills`](https://github.com/Henry-19/software-engineering-skills)** — 6-agent dev squad, Rust systems/FFI, AST graphs, RLS, CLI harnesses & UI/UX (12 skills)
- **[`office-document-skills`](https://github.com/Henry-19/office-document-skills)** *(this repo)* — BLUF document intelligence, STEM Word/Typst/Excel & PPTX/Draw.io decks (6 skills)
- **[`media-content-skills`](https://github.com/Henry-19/media-content-skills)** — 9-stage social video pipeline & 2D character continuity bible (10 skills)

---

## License

MIT — see [LICENSE](LICENSE).
