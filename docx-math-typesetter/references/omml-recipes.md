# OMML & Word Layout Recipes

## Recipe 1: Python LaTeX-to-OMML Helper
```python
# Install: pip install python-docx latex2mathml mathml2omml
try:
    import latex2mathml.converter
    import mathml2omml
    from docx.oxml import parse_xml
except ImportError as exc:
    raise RuntimeError("Missing dependencies: run `pip install python-docx latex2mathml mathml2omml`") from exc

OMML_NS = 'xmlns:m="http://schemas.openxmlformats.org/officeDocument/2006/math"'

def add_omml_equation(paragraph, latex_expr: str, display: bool = False) -> None:
    """Convert LaTeX to native Word OMML and append to a python-docx paragraph."""
    mathml = latex2mathml.converter.convert(latex_expr)
    # mathml2omml.convert() already returns <m:oMath>...</m:oMath>; inject namespace without double-wrapping.
    omml_xml = mathml2omml.convert(mathml).replace("<m:oMath>", f"<m:oMath {OMML_NS}>", 1)
    if display:
        omml_xml = f'<m:oMathPara {OMML_NS}>{omml_xml}</m:oMathPara>'
    paragraph._p.append(parse_xml(omml_xml))
```

## Recipe 2: Prevent Table Row Splitting (`cantSplit`)
```python
from docx.oxml import OxmlElement

def prevent_row_split(row) -> None:
    trPr = row._tr.get_or_add_trPr()
    trPr.append(OxmlElement('w:cantSplit'))
```

## Recipe 3: MathType Compatibility Note for Teachers
- Equations inserted as native Word OMML (`<m:oMath>`) render identically in Word 2016 or later and LibreOffice.
- In Microsoft Word with the **MathType** add-in installed, teachers can convert all equations in 1 click via: **MathType Tab $\rightarrow$ Convert Equations $\rightarrow$ Word 2007 and later (OMML) equations $\rightarrow$ MathType equations**.
