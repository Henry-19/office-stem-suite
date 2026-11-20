# Pre-Ship Audit: DOCX Math Typesetter

- [ ] Are zero raw LaTeX strings (`$...$`, `\frac`, `\sqrt`) leaked into `<w:t>` text nodes?
- [ ] Are all equations encoded as native `<m:oMath>` or `<m:oMathPara>` XML elements?
- [ ] Are table rows configured with `w:cantSplit` and explicit column widths?
- [ ] Is the page size set to A4 (`210mm x 297mm`) with clean margins and `Times New Roman` / `Cambria Math` fonts?
