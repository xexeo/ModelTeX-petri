# ModelTeX-petri (v0.1.0)

LaTeX/TikZ package for **Place/Transition (P/T) Petri Nets** (ISO/IEC 15909-1; Murata 1989) and **Colored Petri Nets (CPN)** (Jensen & Kristensen 2009), built on the OMG Diagram Definition 1.1 (`DC`/`DI`/`DG`) core of [`modeltex-base`](https://github.com/xexeo/ModelTeX-base).

- **Author:** Geraldo Xexéo — Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro
- **License:** LPPL 1.3c or later
- **Web page:** https://xexeo.github.io/ModelTeX-petri/
- **Manual:** `docs/manual.pdf`
- **Build & Test:**
  ```sh
  latex modeltex-petri.ins
  pdflatex modeltex-petri-tests.tex
  lualatex modeltex-petri-tests.tex
  lualatex modeltex-petri.dtx
  ```
