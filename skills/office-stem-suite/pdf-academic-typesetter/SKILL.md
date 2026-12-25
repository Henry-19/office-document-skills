---
name: pdf-academic-typesetter
description: >-
  Compiles camera-ready academic papers, multi-panel scientific research figures,
  formula-rich worksheets, and print-ready PDFs via Typst (default) or XeLaTeX with
  strict physical column constraints, colorblind-safe palettes, and non-splitting layout blocks.
  Use when compiling camera-ready academic papers, scientific figures, formula-rich worksheets,
  or print-ready PDFs.
license: MIT
compatibility: Typst (default) or XeLaTeX, Matplotlib PGF backend
metadata:
  author: Henry
  version: "1.2.0"
  category: office-and-documents
allowed-tools: read_file write_file edit_file run_command
---

# PDF Academic & Research Typesetter

## Overview

Transforms raw scientific data, mathematical proofs, experimental results, and academic exams into camera-ready research figures, tables, and publication-grade PDFs conforming to IEEE, ACM, NeurIPS, and CVPR layout standards.

Follow `references/shared/git-policy.md` for commits. See [scientific-figure-recipes.md](references/scientific-figure-recipes.md), [pdf-exam-templates.md](references/pdf-exam-templates.md), [pdf-audit.md](checklists/pdf-audit.md), and [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Compiling academic papers, multi-panel scientific figures, formula-rich exams/worksheets, or print-ready PDFs.
- **NOT for:** Editable Word math documents (`docx-math-typesetter`) or Excel workbooks (`excel-spreadsheet-architect`).

## Core Process

1. **Lock Physical Dimensions & Engine:** Default to `typst` for sub-second compilation; fall back to `xelatex` only when a venue requires proprietary `.cls`/`.sty` files. Lock width upfront: single-column `3.25–3.50 in` (`82.5–88.9 mm`) or double-column `6.75–7.00 in` (`171.5–177.8 mm`). Never downscale raster images.
2. **Enforce Typography, Color & Booktabs Discipline:**
   - Match figure/axis font family and `8–10 pt` size to the document body; use `Be Vietnam Pro` / `Noto Serif` for Vietnamese UTF-8 exams.
   - Use colorblind-safe, monochrome-legible palettes (`Viridis`, `Cividis`, `Okabe-Ito`) paired with distinct line styles and markers.
   - Use booktabs tables (zero vertical rules, distinct `1.5pt` / `0.75pt` horizontal rules, decimal alignment, `x ± sigma`).
3. **Synthesize Vector Assets & Atomic Blocks:** Use Typst `cetz`/`fletcher`, Matplotlib PGF (`backend="pgf"`), and `#block(breakable: false)` / `needspace` for exam questions so stems and choices never split across pages (see [scientific-figure-recipes.md](references/scientific-figure-recipes.md)).
4. **Compile Headlessly & Clean Up:**
   - `typst compile --format pdf document.typ build/document.pdf` (or `--format svg`, or `xelatex -interaction=nonstopmode -halt-on-error paper.tex`).
   - Verify zero warnings, zero `Overfull \hbox`, and purge temporary `.aux`/`.log` scratch files.

## Common Rationalizations

| Rationalization | Reality | Fix |
| :--- | :--- | :--- |
| "I'll scale the PNG/PDF figure down in LaTeX/Typst later." | Post-hoc scaling distorts stroke weights and makes axis labels unreadable. | Lock exact physical width (`3.35in` single / `7.00in` double) before rendering. |
| "Default Matplotlib colors are good enough." | Red-green palettes fail colorblind and monochrome print checks. | Use Viridis, Cividis, or Okabe-Ito with distinct line styles and markers. |
| "Page breaks can be fixed manually at the end." | Unwrapped exam questions or tables split mid-option on edits. | Wrap every question/table block in `#block(breakable: false)` or `needspace`. |

## Red Flags

- Rasterized screenshots or downscaled bitmap plots instead of vector PDF/SVG.
- Missing Vietnamese glyph coverage (`Be Vietnam Pro`, `Noto Serif`) in Vietnamese exams.
- Compiler warnings (`Overfull \hbox`), vertical table rules, or missing [pdf-audit.md](checklists/pdf-audit.md) verification.

## Verification

- [ ] Physical column width (`3.25–3.50 in` / `6.75–7.00 in`), `8–10 pt` font parity, and colorblind-safe palette verified.
- [ ] Zero vertical table rules, atomic `#block(breakable: false)` containers applied, and zero compiler warnings (`checklists/pdf-audit.md`, `references/eval-cases.md`).
