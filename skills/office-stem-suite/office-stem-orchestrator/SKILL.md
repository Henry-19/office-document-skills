---
name: office-stem-orchestrator
description: >-
  Routes office, STEM, academic, presentation, and K-12 curriculum tasks to the
  exact specialist skill (Word OMML, Typst/XeLaTeX PDF, Excel, PowerPoint/Draw.io,
  K-12 5512, or anti-slop prose). Use at the start of any office/STEM document task.
license: MIT
compatibility: Python (python-docx, openpyxl, latex2mathml, mathml2omml), Typst, LibreOffice, PptxGenJS
metadata:
  author: Henry
  version: "1.1.0"
  category: office-and-documents
allowed-tools: read_file write_file edit_file run_command
---

# Office & STEM Document Orchestrator

## Overview

A lightweight routing skill that ensures every office, academic, or educational document—especially those containing math formulas, chemistry, complex tables, charts, or slide decks—is processed or generated with native, publication-grade formatting.

For evaluation scenarios, see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use at the start of** any office, academic, STEM, slide deck, or K-12 curriculum task.
- **NOT for:** Web frontend apps or raw source-code refactoring.

## Core Process

1. **Identify Intent & Target Format:** Classify whether the user wants to analyze/extract an existing document, rewrite prose, or generate `.docx`, `.pdf`, `.xlsx`, `.pptx`/`.drawio`, or a K-12 curriculum package.
2. **Map to Specialist Skill:** Select the matching specialist skill from the Routing Matrix below (never stack two overlapping generators for the same single format).
3. **Verify Tooling & Clean Output:** Confirm local CLI/Python tools (`typst`, `uv`, `python-docx`, `openpyxl`) exist, and purge intermediate `.aux`/`.log`/`.tex` scratch files on exit. Follow `references/shared/git-policy.md` for commits.

| User Intent | Target Output | Activate Skill |
| :--- | :--- | :--- |
| Analyze, summarize, or compare existing PDF/DOCX/XLSX | Markdown / JSON (BLUF) | `office-doc-intelligence` |
| Create Word (`.docx`) with math, fractions, exams, or MathType | `.docx` (Native OMML) | `docx-math-typesetter` |
| Create print-ready exam, worksheet, paper, or STEM figures | `.pdf` (Typst / XeLaTeX) | `pdf-academic-typesetter` |
| Create gradebook, attendance, or financial/statistical report | `.xlsx` (Live Formulas) | `excel-spreadsheet-architect` |
| Create 16:9 PowerPoint deck or system architecture diagram | `.pptx` / `.drawio` | `presentation-diagram-architect` |
| Create Grade 6–12 topic hub, SVG diagrams, or Công văn 5512 + slides | K-12 Hub + `.pptx` | `k12-curriculum-knowledge-architect` |
| Rewrite AI-sounding reports, emails, or scripts into natural prose | Clean English/VI prose | `humanizer-anti-slop-writer` |

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Emit raw `$x^2$` in Word; the user can convert it." | Raw LaTeX leaks break Word readability; route to `docx-math-typesetter`. |
| "Use `pdflatex` for a Vietnamese exam." | `pdflatex` breaks UTF-8 Vietnamese diacritics; route to `pdf-academic-typesetter` (`typst`/`xelatex`). |

## Red Flags

- Leaving raw `$...$` or `a/b` plaintext approximations in `.docx` or `.pdf`.
- Leaving `.aux`/`.log`/scratch files in the workspace.

## Verification

- [ ] Selected skill matches target format with zero overlapping generators invoked.
- [ ] Required CLI/Python dependencies (`typst`, `python-docx`, `openpyxl`) verified available (`references/eval-cases.md`).
