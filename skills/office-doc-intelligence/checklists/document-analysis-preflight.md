# Document Analysis Pre-Flight Checklist

Run this quality check before beginning any document analysis task.

---

## 1. Input Preparation
- [ ] **Document Format Identified:** Is the file type confirmed (PDF / DOCX / XLSX / PPTX / CSV)?
- [ ] **Scanned PDF Check:** If PDF, has text selectability been verified? If scanned, has the user been notified about OCR requirements?
- [ ] **Boilerplate Stripped:** Have repeated headers, footers, page numbers, and watermarks been removed from pasted text?
- [ ] **Section-Target Applied:** For documents exceeding 30 pages, was the TOC/summary scanned first to identify relevant sections?

---

## 2. Output Quality Standards
- [ ] **BLUF Applied:** Does the response begin with a 1–3 sentence bottom-line conclusion?
- [ ] **Citation Discipline:** Is every factual claim, number, and date cited with page/section reference?
- [ ] **Null Handling:** Are missing data points explicitly flagged as "Not specified in source" rather than fabricated?
- [ ] **Table Format:** Is comparative or multi-entity data presented as a Markdown table, not prose?
- [ ] **Deduplication:** When analyzing multiple documents, are overlapping insights consolidated?

---

## 3. Token Efficiency Verification
- [ ] **No Conversational Filler:** Is the response free of greetings, prompt restatements, and polite padding?
- [ ] **Atomic Precision:** Are dates in ISO-8601, currencies with explicit denomination, percentages to source precision?
- [ ] **Minimal Echo:** Does the response avoid repeating information the user already provided?

---

## 4. Document-Specific Integrity
- [ ] **Legal Verbatim Fidelity:** For contracts, are dollar amounts, penalties, and clauses quoted exactly (not paraphrased)?
- [ ] **Spreadsheet Formula Safety:** For Excel files, are formulas preserved (not overwritten with static values)?
- [ ] **Heading Hierarchy:** For Word documents, is the original Heading 1/2/3 structure reflected in the summary?
