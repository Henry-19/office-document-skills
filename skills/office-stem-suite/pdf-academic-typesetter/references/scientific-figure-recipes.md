# Scientific Figure, Table & Exam Recipes (PDF Academic Typesetter)

## 1. Typst CeTZ / Fletcher Architecture Diagram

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

## 2. Typst Native Booktabs Table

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
  caption: [Ablation performance across quantizations (mean $pm$ std across 5 seeds).],
) <tab-benchmark>
```

## 3. Atomic Non-Splitting Exam Question Block (Vietnamese UTF-8)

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
    [(A) $0 < m < 4$], [(B) $-2 \le m \le 2$], [(C) $m \in (-4, 0)$], [(D) $m \ge 4$],
  )
]
```

## 4. Matplotlib PGF Vector Figure (PaperDraw Pattern)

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
    "figure.figsize": [3.35, 2.30],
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
