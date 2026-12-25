# Eval Cases — office-doc-intelligence

> Scope: Applies BLUF executive communication, token-optimized input/output discipline, and citation-grounded structured extraction to PDF/Word/Excel processing and generation. Use when processing, summarizing, comparing, or generating office documents.

1. **Scenario 1 (Primary Workflow Pressure):** User requests a deliverable covered by `office-doc-intelligence` under time pressure.
   - **RED (without skill):** :---
   - **GREEN (with skill):** :---

2. **Scenario 2 (Edge Case & Quality Gate):** Task hits a common failure mode or boundary condition.
   - **RED (without skill):** Claims without page/section citations or rounded financial numbers.
   - **GREEN (with skill):** Scan the TOC first and extract only relevant sections to cut input tokens.
