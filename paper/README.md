# The TeX source of the book

The book is [main.pdf](main.pdf), 1,322 pages. To build it, run this in the folder `paper/` of a full copy of the repository:

```
latexmk
```

- `latexmk` reads its settings from `.latexmkrc` and calls `pdflatex`, `bibtex` and `makeindex`. We used TeX Live 2026 (pdfTeX 1.40.29). A build takes a minute or two.
- The bibliography is read from `All.bib` and `extra.bib` in the folder above, so `paper/` alone does not build.
- The build writes over `main.pdf`. The file here was built once, and its sha256 is `99d386354179d05134a2f13f1edb62851ca0069a3f5cff47d9c7721f42907940`. Expect another one from your build: the PDF records the time of the build, and the library that compresses it differs between systems.
- In our tests, a second build on the same machine, with the same TeX installation and the same time set, gave the same file. A build on another machine with the same version of TeX gave the same text and the same number of pages in a file with other bytes. Where the pages break depends on the TeX installation. With another version of TeX, page numbers printed in the book and the number of pages can change. The page numbers and the links inside each PDF fit that PDF. The file here has 1,322 pages, and TeX Live 2023 gave 1,321 pages.
- Copy formulas from the TeX files. Text copied from the PDF can have wrong signs in a formula, and the PDF has no tags for screen readers.

| File or folder | What it is |
|---|---|
| `main.tex`, `preamble.tex`, `abstract.tex`, `preface.tex`, `front-guide.tex` | the frame of the book and its opening pages |
| `chapters/`, `statements/`, `appendices/`, `figures/`, `index/` | the text, the statements of the main results, the appendices, the figures and the index |
| [`number-map.csv`](number-map.csv) | the number of each label today, and older numbers |
