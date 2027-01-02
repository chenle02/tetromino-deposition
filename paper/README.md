# The TeX source of the book

The book is [main.pdf](main.pdf), 1,734 pages. To build it, run this in the folder `paper/` of a full copy of the repository:

```
latexmk
```

- `latexmk` reads its settings from `.latexmkrc` and calls `pdflatex`, `bibtex` and `makeindex`. We used TeX Live 2026 (pdfTeX 1.40.29). A build takes a minute or two.
- The bibliography is read from `All.bib` and `extra.bib` in the folder above, so `paper/` alone does not build.
- The build writes over `main.pdf`. The file here was built once, and its sha256 is `de404590bd9be000ab41cc7749499b92963b06cffd9dbec902b729b72b0d3e78`. Expect another one from your build: the PDF records the time of the build, and the library that compresses it differs between systems.
- Where the pages break depends on the TeX installation. Page numbers and the number of pages can differ in your build. The page numbers and the links inside each PDF fit that PDF.
- Copy formulas from the TeX files. Text copied from the PDF can have wrong signs in a formula, and the PDF has no tags for screen readers.

| File or folder | What it is |
|---|---|
| `main.tex`, `preamble.tex`, `abstract.tex`, `preface.tex`, `front-guide.tex` | the frame of the book and its opening pages |
| `chapters/`, `statements/`, `appendices/`, `figures/`, `index/` | the text, the statements of the main results, the appendices, the figures and the index |
| [`number-map.csv`](number-map.csv) | the number of each label today, and older numbers |
