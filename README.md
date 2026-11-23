# Office & STEM Document Suite

[![GitHub Stars](https://img.shields.io/github/stars/Henry-19/office-stem-suite?style=for-the-badge&logo=github)](https://github.com/Henry-19/office-stem-suite)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-0a0a0a.svg?style=for-the-badge)](https://skills.sh)

A modular suite of AI Agent Skills forged via `meta-skill-synthesizer` to eliminate broken math formulas, ugly tables, and raw LaTeX leaks in Word (`.docx` + MathType OMML), PDF (`Typst`/`XeLaTeX`), and Excel (`.xlsx`) documents.

## ⚡ Quick Install

```bash
npx skills add Henry-19/office-stem-suite -g
```

## Included Skills

| Skill | Purpose |
| :--- | :--- |
| `office-stem-orchestrator` | Routes reading vs. generation tasks to the right specialist skill |
| `docx-math-typesetter` | Native Word OMML equations (MathType-convertible), `cantSplit` tables, A4 layout |
| `pdf-academic-typesetter` | Typst / XeLaTeX exam & STEM PDFs with UTF-8 Vietnamese & visual PNG audit |
| `excel-spreadsheet-architect` | Live-formula `.xlsx` gradebooks & reports with auto-fit & A4 print scaling |
