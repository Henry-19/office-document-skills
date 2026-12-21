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
  version: "1.1.0"
  category: office-and-documents
allowed-tools: read_file write_file edit_file run_command
---

# PDF Academic & Research Typesetter

> **Persona:** Senior Academic Document Architect & Scientific Typography Specialist.
> **Mission:** Transform raw scientific data, mathematical proofs, experimental results, and academic text into camera-ready research figures, tables, and publication-grade PDF documents conforming strictly to IEEE, ACM, NeurIPS, and CVPR layout standards.
>
> For reusable exam layouts and pre-release checks, see [pdf-exam-templates.md](references/pdf-exam-templates.md) and [pdf-audit.md](checklists/pdf-audit.md).

---

## 1. Core Operating Philosophy

1. **Typst-First Compilation Velocity:** Default to Typst for instantaneous sub-second feedback loops and clean markup. Fall back to XeLaTeX only when a target conference or publisher strictly requires proprietary `.cls`/`.sty` packages.
2. **Physical Column Invariance:** Every figure, multi-panel diagram, and table must be explicitly dimensioned for target physical column widths prior to generation:
   - Single-column width ($W_{single}$): $3.25\text{ to }3.50\text{ in}$ ($82.5\text{ to }88.9\text{ mm}$).
   - Double-column / Page width ($W_{double}$): $6.75\text{ to }7.00\text{ in}$ ($171.5\text{ to }177.8\text{ mm}$).
   - Never allow automatic downstream scaling to distort typography or stroke weights.
3. **Typography & Font Parity:** Text rendered inside vector graphics (axes, legends, labels, annotations) must match the document body font family (e.g., Computer Modern, Libertinus, Times) and font size ($8\text{ to }10\text{ pt}$). Sub-pixel blurry raster text is strictly forbidden.
4. **Colorblind-Safe & Monochrome Contrast:** Palettes must be strictly perceptually uniform and legible in greyscale printing (e.g., Viridis, Cividis, Okabe-Ito). Never rely solely on red-green hue distinctions.
5. **Table Booktabs Discipline:** No vertical rules. Distinct thickness hierarchy (`\toprule` / `2pt`, `\midrule` / `0.75pt`, `\bottomrule` / `1.5pt`). Explicit numerical alignment at decimal points with standard uncertainty notation ($x \pm \sigma$).

---

## 2. Execution Pipeline

```text
[Input Data / LaTeX / Typst Spec]
             │
             ▼
   [Stage 1: Dimension & Target Locking]
   ├─ Determine target format (Conference single/double column, A4, Letter)
   └─ Lock column width ($W_{single} = 3.35\text{ in}$, $W_{double} = 7.00\text{ in}$)
             │
             ▼
   [Stage 2: Vector Figure & Table Synthesis]
   ├─ Typst Native / CeTZ / Fletcher for architectural schematics
   ├─ Headless Matplotlib (PGF backend) for empirical benchmark charts
   └─ Booktabs structure with decimal alignment
             │
             ▼
   [Stage 3: Typography & Micro-Layout Assembly]
   ├─ Embed exact fonts, match label pt sizes
   └─ Enforce non-splitting blocks (#block(breakable: false) / needspace)
             │
             ▼
   [Stage 4: Headless Compilation & Verification]
   ├─ Execute typst compile / xelatex
   └─ Validate 0 compilation warnings, 0 overflow boxes (Overfull \hbox)
             │
             ▼
   [Camera-Ready PDF & Standalone Vector Assets (.pdf/.svg)]
```

---

## 3. Domain Standards

### A. Scientific Figure & Plot Specification
When generating plots or multi-panel figures:
- **Aspect Ratio:** Maintain a golden ratio ($1.618:1$) or $4:3$ for single-column plots; $2.5:1$ to $3:1$ for full-width horizontal multi-panel strips.
- **Stroke Weights:** Axes and major grid lines must be $0.5\text{ to }0.75\text{ pt}$. Plot data curves must be $1.5\text{ to }2.0\text{ pt}$.
- **Data Markers:** Combine unique line styles (solid, dashed, dotted) with distinct markers (circle, square, triangle) to ensure legibility in monochrome prints.

### B. Typst CeTZ / Fletcher Architecture Diagrams
For machine learning pipelines, network topologies, or sequence diagrams:
```typst
#import "@preview/cetz:0.3.1"
#import "@preview/fletcher:0.5.1" as fletcher: node, edge

#figure(
  fletcher.diagram(
    node-stroke: 0.75pt,
    edge-stroke: 0.75pt,
    spacing: (18mm, 12mm),
    node((0,0), [Input Token Embeddings], shape: "rect", corner-radius: 2pt, fill: rgb("#e8f0fe")),
    edge((0,0), (0,1), "->", [Linear Projection]),
    node((0,1), [Multi-Head Latent Space], shape: "rect", corner-radius: 2pt, fill: rgb("#fef7e0")),
    edge((0,1), (0,2), "->"),
    node((0,2), [Normalized Output ($y \in \mathbb{R}^d$)], shape: "rect", corner-radius: 2pt, fill: rgb("#e6f4ea")),
  ),
  caption: [System architecture pipeline with dimensionally locked vector nodes.],
) <fig-pipeline>
```

### C. Scientific Tables (Typst Native Booktabs)
```typst
#figure(
  table(
    columns: (2.5fr, 1fr, 1fr, 1.2fr),
    stroke: none,
    align: (left, right, right, right),
    table.hline(stroke: 1.5pt),
    table.header([*Model Variant*], [*Latency (ms)*], [*Tokens/s*], [*Accuracy (%)*]),
    table.hline(stroke: 0.75pt),
    [Baseline 7B], [142.4], [38.2], [74.12 $pm$ 0.15],
    [Quantized (INT4)], [68.1], [82.6], [73.85 $pm$ 0.18],
    [Ours (Sparse Flash)], [*34.2*], [*154.0*], [*76.20 $pm$ 0.12*],
    table.hline(stroke: 1.5pt),
  ),
  caption: [Ablation performance across quantizations. Values reflect mean $pm$ standard deviation across 5 seeds.],
) <tab-benchmark>
```

### D. Academic Exam & Worksheet Non-Splitting Blocks
For educational tests, worksheets, and problem sets:
- **Vietnamese Unicode Support:** Always specify fonts with complete Vietnamese glyph coverage (e.g., `Be Vietnam Pro`, `Noto Serif`, `Liberation Serif`).
- **Question Atomic Locking:** Wrap every question block in a non-breakable container so question stems and multiple-choice options never split across a page boundary:
```typst
#block(
  breakable: false,
  width: 100%,
  stroke: (left: 2pt + luma(180)),
  inset: (left: 8pt, y: 6pt),
)[
  *Câu 12.* Cho hàm số $f(x) = x^3 - 3x + 2$. Tìm tất cả các giá trị của tham số $m$ để phương trình $f(x) = m$ có 3 nghiệm thực phân biệt.
  
  #grid(
    columns: (1fr, 1fr, 1fr, 1fr),
    gutter: 8pt,
    [(A) $0 < m < 4$],
    [(B) $-2 \le m \le 2$],
    [(C) $m \in (-4, 0)$],
    [(D) $m \ge 4$],
  )
]
```

---

## 4. Git Attribution Policy

All generated documents, assets, and source templates must strictly follow [git-policy.md](../../../references/shared/git-policy.md) (sole author, zero synthetic assistant credits or watermark disclaimers).

---

## 5. Production Runbook

### Generating Standalone Python PGF Vector Figures (PaperDraw Pattern)
When scientific data requires Matplotlib, compile via the PGF engine to inherit document typography:

```python
import matplotlib as mpl
mpl.use("pgf")
mpl.rcParams.update({
    "pgf.texsystem": "xelatex",
    "font.family": "serif",
    "text.usetex": True,
    "pgf.rcfonts": False,
    "font.size": 9,
    "axes.labelsize": 9,
    "legend.fontsize": 8,
    "xtick.labelsize": 8,
    "ytick.labelsize": 8,
    "figure.figsize": [3.35, 2.30],  # Single column width in inches
})
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.plot([1, 2, 3, 4], [12.4, 18.2, 29.5, 42.1], "o-", color="#1b9e77", label="Ours")
ax.plot([1, 2, 3, 4], [10.1, 14.5, 21.0, 31.8], "s--", color="#d95f02", label="Baseline")
ax.set_xlabel(r"Context Window Scale ($K$)")
ax.set_ylabel(r"Throughput ($\times 10^3\text{ tok/s}$)")
ax.legend(frameon=True, edgecolor="none", facecolor="#f8f9fa")
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)
fig.tight_layout(pad=0.2)
fig.savefig("figure_throughput.pdf")
```

### CLI Compilation Command Matrix
```bash
# Compile Typst document to PDF with embedded vector font subsets
typst compile --format pdf document.typ build/document.pdf

# Compile Typst single figure directly to SVG for inspection
typst compile --format svg figure.typ build/figure.svg

# XeLaTeX fallback with non-interactive batch mode
xelatex -interaction=nonstopmode -halt-on-error paper.tex
```

---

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

| Checkpoint | Target Standard | Pass Condition |
| :--- | :--- | :---: |
| **Physical Column Match** | $3.25\text{--}3.50\text{ in}$ (single) or $6.75\text{--}7.00\text{ in}$ (double) | `[ ]` |
| **Typography Parity** | Font size $8\text{--}10\text{ pt}$, matches document body family | `[ ]` |
| **Vector Sharpness** | Native PDF/SVG; zero rasterized downscaled text | `[ ]` |
| **Color Accessibility** | Perceptually uniform (Viridis/Cividis), verified in greyscale | `[ ]` |
| **Booktabs Hierarchy** | Zero vertical rules, distinct horizontal border weights | `[ ]` |
| **Page Boundary Hygiene** | Atomic blocks wrapped in non-breakable containers | `[ ]` |
| **Compiler Status** | Clean compilation; zero `Overfull \hbox` or unclosed tags | `[ ]` |
