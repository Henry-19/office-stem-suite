---
name: docx-math-typesetter
description: >-
  Generates publication-grade Word (.docx) with native editable OMML equations,
  MathType compatibility, non-splitting tables, and page-break hygiene. Use when
  generating a Word document containing math formulas, fractions, exams, or
  MathType-editable equations.
---

# DOCX Math & Academic Typesetter (SKILL.md)

A specialized Word (`.docx`) engineering skill built for educators, STEM authors, and technical writers. Eliminates the #1 AI failure mode in Word generation: leaking raw LaTeX (`$...$`), broken text fractions (`a/b`), and shattered table layouts.

---

## 1. Core Operating Invariants

1. **Zero Raw Math Leaks:** NEVER emit raw LaTeX (`$\frac{a}{b}$`) or plain-text approximations (`a/b`, `x^2`, `sqrt(x)`) into `.docx` paragraphs.
2. **Native OMML Mandatory:** All mathematical expressions MUST be injected as **Office Math Markup Language (`<m:oMath>` / `<m:oMathPara>`)** so they render crisply in Microsoft Word and can be batch-converted to **MathType** via *MathType -> Convert Equations (Word OMML to MathType)*.
3. **Typography & Unicode Safety:**
   - Body font: `Times New Roman` (12pt/13pt) or `Calibri` (11pt) with full UTF-8 support for Vietnamese/Latin diacritics.
   - Math font & OMML Post-Processing (`fix_omml()`): Always post-process `mathml2omml` output so every `<m:r>` has `<w:rPr>` (`Cambria Math` + `w:sz`/`w:szCs` matching paragraph pt×2 in `<m:rPr>` → `<w:rPr>` → `<m:t>` order), `<m:limUpp>` `^` hats become stretchy `<m:acc>` (`U+0302`), and `\sqrt{...}` `<m:rad>` nodes hide empty `<m:deg/>` via `<m:radPr><m:degHide m:val="1"/></m:radPr>`.
4. **Anti-Split Table & Question Hygiene:**
   - Set explicit `w:tblW` and cell padding (`top/bottom: 80 dxa`, `left/right: 120 dxa`).
   - Apply `w:cantSplit` to every table row and `keep_with_next = True` on question stems so A/B/C/D options never orphan onto the next page.

---

## 2. Conversion Pipeline (LaTeX $\rightarrow$ MathML $\rightarrow$ OMML)

Choose the cleanest deterministic path available in the environment:

| Method | Best For | Mechanism |
| :--- | :--- | :--- |
| **Path A: Pandoc Pipeline (Preferred)** | Markdown + LaTeX exams, lessons, papers | `pandoc input.md -o output.docx --reference-doc=template.docx` (auto-converts `$...$` and `$$...$$` to native `<m:oMath>`) |
| **Path B: Python `python-docx` + `mathml2omml`** | Programmatic tables, dynamic forms, custom XML | `latex2mathml.converter.convert(latex)` $\rightarrow$ `mathml2omml.convert(mathml)` $\rightarrow$ `fix_omml()` $\rightarrow$ `parse_xml()` inside `p._p.append()` |

See `references/omml-recipes.md` for copy-ready Python helpers and Pandoc reference styling.

---

## 3. Execution Workflow

```text
[Content with Math / Tables]
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 1: Sanitize & Normalize Math        │ ──► Ensure valid LaTeX delimiters ($...$ / $$...$$)
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 2: Select Engine (Pandoc vs Python) │ ──► Pandoc for prose/exams; python-docx for complex tables
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 3: Inject Native OMML + Layout Rules│ ──► Cambria Math, cantSplit rows, explicit column widths
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 4: XML & Visual Verification        │ ──► Confirm <m:oMath> nodes exist; zero raw '$' leaks
└──────────────────────────────────────────┘
```

---

## 4. Pre-Delivery Verification Gate

Run `checklists/docx-audit.md`.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Use Unicode `½` or `$...$` in Word paragraphs." | Plaintext math fails Word Equation Editor and MathType conversion. Always emit `<m:oMath>`. |
| "Skip `cantSplit` on exam tables." | Without `cantSplit` and `keep_with_next`, options A/B/C/D split across pages. |

## Red Flags

- Raw `$...$` or `\frac` strings inside `<w:t>` nodes in `word/document.xml`.
- Nested `<m:oMath>` inside `<m:oMath>` from double-wrapping `mathml2omml` output.

## Verification

- [ ] `checklists/docx-audit.md` passes and `word/document.xml` contains `<m:oMath>` with zero raw `$` leaks.
