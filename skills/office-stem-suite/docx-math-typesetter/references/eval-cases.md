# Eval Cases — docx-math-typesetter

> Scope: Generates publication-grade Word (.docx) with native editable OMML equations, MathType compatibility, non-splitting tables, and page-break hygiene. Use when generating a Word document containing math formulas, fractions, exams, or MathType-editable equations.

1. **Scenario 1 (Primary Workflow Pressure):** User requests a deliverable covered by `docx-math-typesetter` under time pressure.
   - **RED (without skill):** Method
   - **GREEN (with skill):** Best For

2. **Scenario 2 (Edge Case & Quality Gate):** Task hits a common failure mode or boundary condition.
   - **RED (without skill):** Raw `$...$` or `\frac` strings inside `<w:t>` nodes in `word/document.xml`.
   - **GREEN (with skill):** :---
