---
name: excel-spreadsheet-architect
description: >-
  Builds formula-driven, print-ready .xlsx workbooks (gradebooks, attendance, financial
  and statistical reports) via openpyxl with live formulas and A4 print scaling. Use
  when building a formula-driven Excel workbook such as a gradebook, tracker, or report.
---

# Excel Spreadsheet Architect (SKILL.md)

A Staff Data & Spreadsheet Engineer skill that turns raw tabular data into clean, dynamic, print-ready `.xlsx` workbooks with zero `###` truncation errors and zero hardcoded calculated values.

---

## 1. Core Operating Invariants

1. **Live Formulas Mandatory:** NEVER hardcode calculated totals, averages, grades, or rankings. Inject real Excel formulas (`=SUM(...)`, `=AVERAGE(...)`, `=IF(...)`, `=COUNTIF(...)`, `=RANK(...)`).
2. **Zero `###` Column Truncation:** Programmatically calculate every column width using `AUTOFIT_PADDING = 5` (`max(len(str(val))) + AUTOFIT_PADDING` to cover Unicode/Vietnamese diacritics) and enable `wrap_text=True` on long text columns.
3. **Executive Visual Hierarchy (`PALETTE` constants):**
   - Freeze header row(s) (`ws.freeze_panes = "A2"`).
   - `HEADER_FILL = "#1F4E78"` (bold white text), `CELL_BORDER = "#D9D9D9"`, `ZEBRA_FILL = "#F5F7FA"`, and explicit number formats (`0.00`, `#,##0`, `0.0%`).
4. **A4 Print-Ready Setup:** Configure `ws.page_setup.paperSize = ws.PAPERSIZE_A4`, `ws.sheet_properties.pageSetUpPr.fitToPage = True`, `fitToWidth = 1`, `fitToHeight = 0`.

---

## 2. Execution Workflow

```text
[Tabular / Gradebook / Report Data]
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 1: Structure & Formula Mapping      │ ──► Separate raw inputs from dynamic formula columns
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 2: Build via openpyxl               │ ──► Apply fonts, borders, number formats, zebra fill
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 3: Auto-Fit, Charts & Print Config  │ ──► Pad column widths, add charts/CF, set A4 fit-to-page
└──────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────┐
│ Step 4: Recalc & Sanity Check            │ ──► Recalculate via LibreOffice (openpyxl has no calc engine); 0 #REF!/#NAME? errors
└──────────────────────────────────────────┘
```

## 3. Dependencies & References

- **Dependencies:** `openpyxl >= 3.1` (`pip install openpyxl`), LibreOffice (`soffice --headless`) for formula recalculation verification.
- **Code & Audit:** See `references/excel-recipes.md` for code; run `checklists/excel-audit.md` before delivering.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Write the calculated totals as static numbers." | Static totals break when inputs change; always emit live Excel formulas. |
| "Skip LibreOffice recalc; openpyxl saved cleanly." | `openpyxl` does not evaluate formulas; LibreOffice catches `#REF!`, `#NAME?`, and `#VALUE!`. |

## Red Flags

- Hardcoded totals/averages where `=SUM(...)` or `=AVERAGE(...)` belongs.
- Missing A4 `fitToWidth = 1` print setup or truncated `###` columns.

## Verification

- [ ] `checklists/excel-audit.md` passes and LibreOffice headless export shows 0 formula errors.
