---
name: office-stem-orchestrator
description: >-
  Routes office/STEM document tasks (read/analyze vs create math/table/PDF/Excel
  outputs) to the correct sub-skill. Use at the start of any office/STEM document task
  to select the correct sub-skill.
---

# Office & STEM Document Orchestrator (SKILL.md)

A lightweight routing skill that ensures every office document—especially those containing mathematical formulas, fractions, chemistry, or complex tables—is processed or generated with native, publication-grade formatting.

## Core Process
1. **Identify Intent & Target Format:** Classify whether the user wants to analyze/extract an existing document or create a `.docx`, `.pdf`, or `.xlsx` deliverable.
2. **Map to Specialist Skill:** Select the single matching sub-skill from the Routing Matrix below.
3. **Hand Off & Verify Tooling:** Confirm required local CLI/Python dependencies exist and invoke the selected skill.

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
2. **Rust-Accelerated Pre-Flight Tooling:** Prefer **`typst`** (Rust native PDF engine) for fast PDF compilation and **`uv`** (`uv pip install python-docx latex2mathml mathml2omml openpyxl`) for fast Python package provisioning. If any tool is missing, install or invoke directly without friction.
3. **Zero-Junk Output:** Remove intermediate `.aux`, `.log`, `.tex`, or temporary `.md` scratch files after successful compilation unless requested.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Emit raw `$x^2$` in Word; the user can convert it." | Raw LaTeX leaks break Word readability; route to `docx-math-typesetter`. |
| "Use `pdflatex` for a Vietnamese exam." | `pdflatex` breaks UTF-8 Vietnamese diacritics; route to `pdf-academic-typesetter` (`typst`/`xelatex`). |

## Red Flags

- Leaving raw `$...$` or `a/b` plaintext approximations in `.docx` or `.pdf`.
- Leaving `.aux`/`.log`/scratch files in the workspace.

## Verification

- [ ] Selected skill matches target format (`.md`/`.json` vs `.docx` vs `.pdf` vs `.xlsx`).
- [ ] Zero overlapping skills invoked for the same single-format task.
- [ ] Required CLI/Python dependencies (`typst`, `python-docx`, `openpyxl`) verified available.
