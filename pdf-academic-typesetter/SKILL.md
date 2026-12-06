---
name: pdf-academic-typesetter
description: >-
  Compiles print-ready academic/exam PDFs via Typst (default) or XeLaTeX with
  UTF-8/Vietnamese typography and non-splitting question blocks. Use when creating a
  print-ready PDF exam, worksheet, formula sheet, or academic document containing math.
---

# PDF Academic & Exam Typesetter (SKILL.md)

A Senior Typesetting & LaTeX/Typst Engineer skill built to generate crisp, print-ready STEM PDFs (exams, lesson handouts, answer keys, scientific reports) with zero broken fractions or overlapping tables.

---

## 1. Core Operating Invariants

1. **Engine Selection Rule (Rust-First Typst Default):**
   - **Typst (`typst compile` — Rust-Powered Native Binary):** Mandatory default for fast, modern worksheets, exams, handouts, and structured tables (zero dependency bloat, near-instant compilation).
   - **XeLaTeX (`xelatex`):** Reserve strictly for legacy LaTeX templates requiring `tikz`, `pgfplots`, or `mhchem`. **Never use `pdflatex` for Vietnamese or multi-script UTF-8 documents.**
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

## 3. Dependencies & Templates

- **Dependencies:** `typst`, `xelatex` (when TikZ/mhchem needed), `pdftoppm` (for PNG page audits).
- **Templates & Audit:** See `references/pdf-exam-templates.md`; run `checklists/pdf-audit.md`.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Use `pdflatex` because it's already installed." | `pdflatex` mangles Vietnamese UTF-8 diacritics; use `typst` or `xelatex`. |
| "Skip rendering pages to PNG after compile." | Overflowing equations and orphaned A/B/C/D options are only caught visually. |

## Red Flags

- Question stems or options splitting across a page boundary.
- Compilation warnings or missing glyphs (`[?]`) in Vietnamese text.

## Verification

- [ ] `typst compile` / `xelatex` exits `0` and `checklists/pdf-audit.md` passes on rendered PNG pages.
