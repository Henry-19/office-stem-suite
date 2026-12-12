# OMML & Word Layout Recipes

## Recipe 1: Python LaTeX-to-OMML Helper (with `fix_omml` Post-Processing)
```python
# Install: pip install python-docx latex2mathml mathml2omml
import xml.etree.ElementTree as ET

try:
    import latex2mathml.converter
    import mathml2omml
    from docx.oxml import parse_xml
except ImportError as exc:
    raise RuntimeError("Missing dependencies: run `pip install python-docx latex2mathml mathml2omml`") from exc

M_NS = "http://schemas.openxmlformats.org/officeDocument/2006/math"
W_NS = "http://schemas.openxmlformats.org/wordprocessingml/2006/main"
OMML_NS = f'xmlns:m="{M_NS}" xmlns:w="{W_NS}"'
ET.register_namespace("m", M_NS)
ET.register_namespace("w", W_NS)


def _m(tag: str) -> str:
    return f"{{{M_NS}}}{tag}"


def _w(tag: str) -> str:
    return f"{{{W_NS}}}{tag}"


def fix_omml(omml_xml: str, font_pt: float = 12.0) -> str:
    """Fix 3 mathml2omml Word rendering bugs: run font sizing, stretchy \\widehat, and \\sqrt degree box."""
    if f'xmlns:w="{W_NS}"' not in omml_xml:
        omml_xml = omml_xml.replace("<m:oMath", f"<m:oMath {OMML_NS}", 1) if f'xmlns:m="{M_NS}"' not in omml_xml else omml_xml.replace("<m:oMath", f'<m:oMath xmlns:w="{W_NS}"', 1)

    root = ET.fromstring(omml_xml)
    sz_val = str(int(round(font_pt * 2)))

    # 1. Convert <m:limUpp> with '^' limit (e.g. \widehat{AOM}) into stretchy <m:acc>
    for parent in root.iter():
        for idx, child in enumerate(list(parent)):
            if child.tag == _m("limUpp"):
                lim = child.find(_m("lim"))
                elem = child.find(_m("e"))
                lim_text = "".join(lim.itertext()).strip() if lim is not None else ""
                if elem is not None and lim_text in {"^", "\u02c6"}:
                    acc = ET.Element(_m("acc"))
                    acc_pr = ET.SubElement(acc, _m("accPr"))
                    chr_el = ET.SubElement(acc_pr, _m("chr"))
                    chr_el.set(_m("val"), "\u0302")
                    acc.append(elem)
                    parent[idx] = acc

    # 2. Hide empty degree placeholder on <m:rad> (\sqrt{...} without explicit index)
    for rad in root.iter(_m("rad")):
        deg = rad.find(_m("deg"))
        has_deg = deg is not None and (bool("".join(deg.itertext()).strip()) or len(deg) > 0)
        if not has_deg:
            rad_pr = rad.find(_m("radPr"))
            if rad_pr is None:
                rad_pr = ET.Element(_m("radPr"))
                rad.insert(0, rad_pr)
            deg_hide = rad_pr.find(_m("degHide"))
            if deg_hide is None:
                deg_hide = ET.SubElement(rad_pr, _m("degHide"))
            deg_hide.set(_m("val"), "1")
            if deg is None:
                deg = ET.Element(_m("deg"))
                rad_idx = list(rad).index(rad_pr)
                rad.insert(rad_idx + 1, deg)

    # 3. Attach <w:rPr> (Cambria Math + matching font size) to every <m:r> in schema order
    for m_run in root.iter(_m("r")):
        w_rpr = m_run.find(_w("rPr"))
        if w_rpr is None:
            w_rpr = ET.Element(_w("rPr"))
        rfonts = w_rpr.find(_w("rFonts"))
        if rfonts is None:
            rfonts = ET.SubElement(w_rpr, _w("rFonts"))
        rfonts.set(_w("ascii"), "Cambria Math")
        rfonts.set(_w("hAnsi"), "Cambria Math")
        for sz_tag in ("sz", "szCs"):
            sz_el = w_rpr.find(_w(sz_tag))
            if sz_el is None:
                sz_el = ET.SubElement(w_rpr, _w(sz_tag))
            sz_el.set(_w("val"), sz_val)

        m_rpr = m_run.find(_m("rPr"))
        m_t = m_run.find(_m("t"))
        others = [c for c in list(m_run) if c not in {m_rpr, w_rpr, m_t}]
        m_run[:] = [c for c in [m_rpr, w_rpr, m_t, *others] if c is not None]

    return ET.tostring(root, encoding="unicode")


def add_omml_equation(paragraph, latex_expr: str, display: bool = False, font_pt: float = 12.0) -> None:
    """Convert LaTeX to native Word OMML, post-process via fix_omml(), and append to paragraph."""
    mathml = latex2mathml.converter.convert(latex_expr)
    # mathml2omml.convert() already returns <m:oMath>...</m:oMath>; do not double-wrap.
    omml_xml = fix_omml(mathml2omml.convert(mathml), font_pt=font_pt)
    if display:
        omml_xml = f"<m:oMathPara {OMML_NS}>{omml_xml}</m:oMathPara>"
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
