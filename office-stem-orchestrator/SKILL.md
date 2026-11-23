---
name: office-stem-orchestrator
description: >-
  Master router for STEM & Office Document workflows. Routes document reading/analysis to
  office-doc-intelligence, and routes document creation with math formulas, exams, tables, or
  gradebooks to docx-math-typesetter, pdf-academic-typesetter, or excel-spreadsheet-architect.
---

# Office & STEM Document Orchestrator (SKILL.md)

A lightweight routing skill that guarantees every office document—especially those containing mathematical formulas, fractions, chemistry, or complex tables—is processed or generated with native, publication-grade formatting.

---

## Routing Matrix

| User Intent | Target Output | Activate Skill |
| :--- | :--- | :--- |
| Analyze, summarize, or extract data from existing PDF/DOCX/XLSX | Markdown / JSON | `office-doc-intelligence` |
| Create Word (`.docx`) with math, fractions, exams, or MathType compatibility | `.docx` (Native OMML) | `docx-math-typesetter` |
| Create print-ready exam, worksheet, or STEM PDF | `.pdf` (Typst / XeLaTeX) | `pdf-academic-typesetter` |
| Create gradebook, attendance, or statistical report | `.xlsx` (Live Formulas) | `excel-spreadsheet-architect` |

---

## Universal Quality Mandates

1. **Zero Raw LaTeX Leaks in Office Files:** Never leave `$...$`, `\frac`, or `a/b` plaintext approximations in Word or PDF outputs.
2. **Rust-Accelerated Pre-Flight Tooling:** Prefer **`typst`** (Rust native PDF engine) for instant PDF compilation and **`uv`** (`uv pip install python-docx latex2mathml mathml2omml openpyxl`) for 10x–100x faster Python package provisioning. If any tool is missing, install or invoke directly without friction.
3. **Zero-Junk Output:** Remove intermediate `.aux`, `.log`, `.tex`, or temporary `.md` scratch files after successful compilation unless requested.
