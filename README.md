# Post Prior

Source for [postprior.me](https://postprior.me).

The founding memo, *On Post-Prior Problems*, is the thesis the company is built on: a set of problems whose resolution may necessitate the revision or discovery of the very explanatory frameworks within which they are initially formulated.

- Read it: [postprior.me](https://postprior.me)
- Download it: [postprior.me/pdf](https://postprior.me/pdf)

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | The memo as plain HTML |
| `pdf/index.html` | Serves `postprior.me/pdf` by redirecting to the PDF |
| `postprior.pdf` | The typeset memo |
| `postprior.tex` | LaTeX source of the memo |
| `CNAME` | Custom domain for GitHub Pages |

## Building

The PDF is `pdflatex postprior.tex`. The HTML is the same text converted with `pandoc -f latex -t html5`. The site is served as-is from `main` by GitHub Pages.

## Author

Aniruth Ananthanarayanan, aniruth[at]stanford[dot]edu
