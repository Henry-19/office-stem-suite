---
name: pdf-academic-typesetter
description: >-
  Compiles publication-quality academic PDFs, exams, worksheets, and formula sheets using Typst or XeLaTeX.
  Enforces UTF-8 Vietnamese/Unicode typography, non-splitting question blocks, crisp vector math, and visual PNG audits.
---

# PDF Academic & Exam Typesetter (SKILL.md)

A Senior Typesetting & LaTeX/Typst Engineer skill built to generate crisp, print-ready STEM PDFs (exams, lesson handouts, answer keys, scientific reports) with zero broken fractions or overlapping tables.

---

## 1. Core Operating Invariants

1. **Engine Selection Rule:**
   - **Typst (`typst compile`):** Default for fast, modern worksheets, handouts, and structured tables (zero dependency bloat, millisecond compiles).
   - **XeLaTeX (`xelatex`):** Mandatory when `tikz`, `pgfplots`, `mhchem` (chemistry), or legacy LaTeX exam packages are required. **Never use `pdflatex` for Vietnamese or multi-script UTF-8 documents.**
2. **Zero Raw Text Math:** Every fraction, integral, root, vector, or chemical formula MUST use proper math mode (`$...$` in Typst/LaTeX, `\dfrac{a}{b}` for display-sized fractions inside inline exam choices).
3. **Unbreakable Question Blocks:** Wrap every exam question + its multiple-choice options (`A, B, C, D`) in `block(breakable: false)` (Typst) or `\begin{samepage}` / `needspace` (XeLaTeX) so options never split awkwardly across pages.
4. **Visual Audit Loop:** After compiling `.pdf`, render page 1–N to PNG (`pdftoppm -png` or `typst compile --format png`) and inspect for clipped tables, overflow, or orphan headers.

---

## 2. Execution Workflow

```text
[Exam / Lesson / STEM Content]
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 1: Select Engine (Typst vs XeLaTeX) │ ──► Typst for speed; XeLaTeX for TikZ/mhchem
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 2: Apply A4 Academic Preamble       │ ──► Set Times/Noto Serif UTF-8, A4 margins, headers
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 3: Typeset Math & Non-Split Blocks  │ ──► Use \dfrac, aligned equations, grid choices
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 4: Compile & Visual PNG Audit       │ ──► Verify 0 compilation warnings & clean page breaks
└──────────────────────────────────────────┘
```
