# Post Prior

Source for [postprior.me](https://postprior.me).

The founding memo, *On Post-Prior Problems*, is the thesis the company is built on: a set of problems whose resolution may necessitate the revision or discovery of the very explanatory frameworks within which they are initially formulated.

- Read it: [postprior.me/thesis](https://postprior.me/thesis/)

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | Home page |
| `thesis/index.html` | The memo as plain HTML |
| `images/` | Images used on the site |
| `postprior.tex` | LaTeX source of the memo |
| `CNAME` | Custom domain for GitHub Pages |

## Building

`thesis/index.html` is the memo’s LaTeX source converted with `pandoc -f latex -t html5`. The site is served as-is from `main` by GitHub Pages.
