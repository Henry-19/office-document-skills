# Eval Cases — excel-spreadsheet-architect

> Scope: Builds formula-driven, print-ready .xlsx workbooks (gradebooks, attendance, financial and statistical reports) via openpyxl with live formulas and A4 print scaling. Use when building a formula-driven Excel workbook such as a gradebook, tracker, or report.

1. **Scenario 1 (Primary Workflow Pressure):** User requests a deliverable covered by `excel-spreadsheet-architect` under time pressure.
   - **RED (without skill):** :---
   - **GREEN (with skill):** :---

2. **Scenario 2 (Edge Case & Quality Gate):** Task hits a common failure mode or boundary condition.
   - **RED (without skill):** Hardcoded totals/averages where `=SUM(...)` or `=AVERAGE(...)` belongs.
   - **GREEN (with skill):** Static totals break when inputs change; always emit live Excel formulas.
