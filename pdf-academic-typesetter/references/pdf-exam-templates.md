# Typst & XeLaTeX Exam Templates

## Typst Exam Question Block (Unbreakable + 4-Option Grid)
```typst
#set page(paper: "a4", margin: (top: 20mm, bottom: 20mm, left: 20mm, right: 15mm))
#set text(font: "Times New Roman", size: 12pt, lang: "vi")

#let question(num, body, a, b, c, d) = block(breakable: false, spacing: 10pt)[
  *Question #num:* #body
  #grid(
    columns: (1fr, 1fr),
    row-gutter: 6pt,
    [*A.* #a], [*B.* #b],
    [*C.* #c], [*D.* #d],
  )
]
```

## XeLaTeX Vietnamese + Math Preamble
```latex
\documentclass[12pt,a4paper]{article}
\usepackage{fontspec}
\setmainfont{Times New Roman}
\usepackage{amsmath,amssymb}
\usepackage[top=20mm,bottom=20mm,left=25mm,right=15mm]{geometry}
```
