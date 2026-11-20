# DOCX Math & Academic Typesetter

An elite Word (`.docx`) generation skill synthesized via `meta-skill-synthesizer` to solve raw LaTeX leaks, broken fractions, and MathType/Word equation incompatibility.

## Synthesis Provenance

| Source Skill / Pattern | Strengths Extracted | Flaws Mitigated |
| :--- | :--- | :--- |
| `docx-math-generation` | Native `<m:oMath>` XML injection via `python-docx` | Lacked automated LaTeX $\rightarrow$ MathML $\rightarrow$ OMML pipeline & MathType notes |
| Pandoc `--reference-doc` | Fast Markdown+LaTeX to native OMML conversion | Often produced default ugly tables without `cantSplit` or A4 margins |
| `phase-state-governor` | Verification gate before delivery | Added automated `word/document.xml` leak check for unparsed `$` |
