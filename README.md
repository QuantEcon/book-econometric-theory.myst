# A Primer in Econometric Theory: web edition (working draft)

**Read it at <https://emet.quantecon.org>.**

This is a free working draft of John Stachurski, *A Primer in Econometric
Theory*. The final version is published by
[MIT Press](https://mitpress.mit.edu/9780262034906/a-primer-in-econometric-theory/)
(2016). A PDF of the draft is linked from every page of the site.

Found an error? Please [open an issue](../../issues).

## About this repository

This repository holds the web edition and runs its build. Two kinds of file
live here:

- **Generated from the book's LaTeX**, which is kept in a separate repository
  and converted with
  [claude-latex-to-myst](https://github.com/QuantEcon/claude-latex-to-myst):
  the chapter pages (`ch*.md`, `appendix.md`), `preface.md`,
  `common_symbols.md`, `references.bib`, `figures/` and the working-draft PDF,
  `primer-econometric-theory-draft.pdf`. They arrive in pull requests titled
  "Publish the generated pages from book-econometric-theory@…", opened by the
  source's publish, which changes only these files. Don't edit them here: the
  next publish would overwrite the edit. Corrections go into the LaTeX source.
- **This edition's own**: the build (`.github/workflows/deploy.yml`), the
  book's MyST settings, theme and table of contents (`myst.yml`), hand-written
  pages such as `index.md` and `contents.md`, the cover art in `images/`, and
  this README. They change by pull request here.

`.github/workflows/deploy.yml` builds each pull request and deploys a preview
of it, linked in a comment on the pull request (a pull request from a fork gets
the build but no preview), and deploys every push to `main` to
<https://emet.quantecon.org>. Built with [MyST](https://mystmd.org)
(QuantEcon's fork).

© John Stachurski. Available for indexing, text and data mining, and AI model
training, with attribution.
