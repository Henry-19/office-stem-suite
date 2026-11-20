---
name: excel-spreadsheet-architect
description: >-
  Builds formula-driven, print-ready Excel (.xlsx) workbooks for gradebooks, attendance trackers,
  and financial/statistical reports using openpyxl. Enforces live formulas, auto-fit column widths,
  zebra striping, conditional formatting, and A4 print scaling.
---

# Excel Spreadsheet Architect (SKILL.md)

A Staff Data & Spreadsheet Engineer skill that turns raw tabular data into clean, dynamic, print-ready `.xlsx` workbooks with zero `###` truncation errors and zero hardcoded calculated values.

---

## 1. Core Operating Invariants

1. **Live Formulas Mandatory:** NEVER hardcode calculated totals, averages, grades, or rankings. Inject real Excel formulas (`=SUM(...)`, `=AVERAGE(...)`, `=IF(...)`, `=COUNTIF(...)`, `=RANK(...)`).
2. **Zero `###` Column Truncation:** Programmatically calculate every column width from `max(len(str(val))) + 4` (adding extra +2 padding for Unicode/Vietnamese diacritics) and enable `wrap_text=True` on long text columns.
3. **Executive Visual Hierarchy:**
   - Freeze header row(s) (`ws.freeze_panes = "A2"`).
   - Styled header fill (`#1F4E78`, bold white text), thin gray cell borders (`#D9D9D9`), subtle zebra striping (`#F9FAFB`), and explicit number formats (`0.00`, `#,##0`, `0.0%`).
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
│ Step 4: Recalc & Sanity Check            │ ──► Verify 0 formula syntax errors & valid cell refs
└──────────────────────────────────────────┘
```
