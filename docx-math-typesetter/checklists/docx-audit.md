# Pre-Ship Audit: DOCX Math Typesetter

- [ ] Are zero raw LaTeX strings (`$...$`, `\frac`, `\sqrt`) leaked into `<w:t>` text nodes?
- [ ] Are all equations encoded as native `<m:oMath>` or `<m:oMathPara>` XML elements?
- [ ] Are table rows configured with `w:cantSplit` and explicit column widths?
- [ ] Is the page size set to A4 (`210mm x 297mm`) with clean margins and `Times New Roman` / `Cambria Math` fonts?
- [ ] Does every `<m:r>` include `<w:rPr>` (`Cambria Math` + `<w:sz>`/`<w:szCs>` matching surrounding text pt×2) ordered `<m:rPr>` → `<w:rPr>` → `<m:t>`?
- [ ] Are `\widehat{...}` angle hats converted from `<m:limUpp>` to `<m:acc>` with `<m:chr m:val="&#x0302;"/>`?
- [ ] Does every square root `<m:rad>` without an explicit index include `<m:radPr><m:degHide m:val="1"/></m:radPr>` and `<m:deg/>`?
