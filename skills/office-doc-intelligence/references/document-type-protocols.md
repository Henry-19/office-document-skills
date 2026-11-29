# Document-Type Processing Protocols

Detailed handling rules for each major office document format. Referenced by the main `SKILL.md` for deep-dive edge cases.

---

## 1. PDF Processing Protocol

### 1.1 Format Detection Decision Tree
```text
[PDF Received]
      │
      ├── Text selectable? ──► YES ──► Text-Based PDF ──► Direct extraction
      │
      └── Text selectable? ──► NO ───► Scanned / Image PDF
                                            │
                                            ├── OCR available? ──► Process with OCR engine
                                            └── OCR unavailable? ──► Alert user immediately:
                                                "This PDF is image-based. Text extraction requires
                                                 OCR. Upload a text-based version if available."
```

### 1.2 Table Extraction Rules
- Convert PDF tables into clean Markdown tables with explicit column headers.
- Preserve numeric precision exactly as printed (do not round `$12,345.67` to `$12.3K`).
- If cell boundaries are ambiguous, flag the table: `"⚠️ Table structure uncertain — verify alignment."`.

### 1.3 Multi-Column Layout Handling
- Read left column fully before right column (Western reading order).
- If document uses newspaper-style column flow, state the assumed reading order explicitly.

---

## 2. Word Document (.docx) Protocol

### 2.1 Structural Hierarchy
When summarizing or extracting from Word documents, preserve the heading structure:
- **Heading 1** → Major section topic
- **Heading 2** → Sub-section detail
- **Heading 3+** → Granular points (collapse into parent if not relevant)

### 2.2 Revision Tracking
- If the document contains **Track Changes** or **Comments**, summarize them separately:
  ```
  ### Document Revisions
  - [Author]: [Change description] (Section X, p.Y)
  ```
- Do not silently merge tracked changes into the final analysis without noting them.

### 2.3 Document Generation Defaults
When creating new Word documents:
| Property | Standard Value |
| :--- | :--- |
| Font Family | Calibri or Arial |
| Body Font Size | 11pt |
| Line Spacing | 1.15 |
| Margins | 1 inch (all sides) |
| Heading Style | Bold, hierarchical sizing (18pt / 14pt / 12pt) |

---

## 3. Spreadsheet (.xlsx / .csv) Protocol

### 3.1 Schema-First Analysis
Before performing any data analysis, output the detected schema:
```
| Column | Data Type | Sample Values | Null Count |
| :--- | :--- | :--- | :--- |
| Revenue | Currency (USD) | $45,200 / $12,800 | 0 |
| Region | String (Enum) | "APAC" / "EMEA" | 2 |
```

### 3.2 Statistical Summary Rules
- Provide min / max / mean / median **only when explicitly requested** by the user.
- Always state the row count and date range of the dataset.
- Never silently exclude rows with null values from calculations without disclosure.

### 3.3 Formula Integrity
- When editing spreadsheets, **never** overwrite a formula cell with a static value.
- If a formula is broken or circular, report it rather than silently fixing it.

---

## 4. Legal & Contract Document Protocol

### 4.1 Clause Extraction Schema
Extract contractual provisions into a structured table:
| Clause ID | Section | Summary | Obligations | Deadline | Risk Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 7.2 | Termination | Either party may terminate with 30-day notice | Written notice required | 30 days | Medium |

### 4.2 Verbatim Fidelity Rule
- **Never paraphrase** specific contractual language (dollar amounts, penalty percentages, liability caps, indemnification clauses).
- Quote the exact wording and cite the section/paragraph number.

### 4.3 Risk Classification Scale
| Risk Level | Criteria |
| :--- | :--- |
| **Critical** | Unlimited liability, automatic renewal without notice, IP assignment |
| **High** | Penalty clauses > 10% contract value, non-compete > 2 years |
| **Medium** | Standard termination clauses, standard data processing terms |
| **Low** | Boilerplate force majeure, standard governing law provisions |
