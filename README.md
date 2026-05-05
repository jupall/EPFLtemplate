# EPFL Beamer Theme

An **unofficial** LaTeX Beamer port of EPFL's 2019 PowerPoint visual identity:
the red title strip, the dark-gray subtitle box, the metropolis-style section
slides, the headline logo, and the EPFL color palette — all packaged as a
drop-in Beamer theme.

This is a community project. It is **not** affiliated with, endorsed by, or
maintained by EPFL Communications. The goal is to give EPFL students,
researchers, and labs a `pdflatex`-friendly alternative to the official
PowerPoint template, with first-class support for math, code listings,
overlays, and BibTeX citations.

If you spot a way to make it more faithful to the official template, PRs and
issues are welcome.

## Snapshots

### Title page — Style B (full-bleed photo)
![Title page B](docs/snapshots/title-b.png)

The author/affiliation box auto-grows with the number of lines, and the
bottom-left logo strip accepts any number of funder/lab logos via
`\titlepagelogo`.

### Title page — Style A (white background)
![Title page A](docs/snapshots/title-a.png)

Author and institutes sit inside the red box; subtitle in the dark-gray box;
logos in the white band underneath.

### Section pages with progress bar
![Section page with progress bar](docs/snapshots/section-progress.png)

Inserted automatically at every `\section{...}`. The progress bar tracks
position through the *body* of the talk; place `\mainend` before back-matter
(appendix / references) to freeze the denominator.

### Block environments
![Block environments](docs/snapshots/blocks.png)

`block`, `alertblock`, `exampleblock` styled in the EPFL palette.

### Citations with `\citefoot`
![Citefoot slide](docs/snapshots/citefoot.png)

`\citefoot{key}` prints the inline `[n]` marker *and* the full bibliography
entry as a small footnote at the bottom of the slide. Numbers stay
synchronised with the references frame at the end of the deck.

### Overlays / animations
![Animation toolkit](docs/snapshots/animation.png)

`[<+->]`, `\alt`, `\uncover`, `\only` all behave as expected — the headline
slide-number stays put across overlay steps so the audience perceives one
animated slide.

## Quick start

```sh
git clone <this-repo> mytalk
cd mytalk
pdflatex main.tex   # twice for cross-refs / overlays
bibtex   main
pdflatex main.tex
pdflatex main.tex
```

Required files (all already in this repo):
`beamerthemeEPFL.sty`, `beamercolorthemeEPFL.sty`,
`beamerouterthemeEPFL.sty`, `beamerinnerthemeEPFL.sty`,
`epfl-logo-red.png`, `epfl-logo-white.png`.

The bibliography uses `IEEEtranN.bst` (IEEE numeric for natbib). If BibTeX
complains, install TeX Live's `IEEEtran` package — it is not vendored here.

## Public API (cheat sheet)

| Macro | Effect |
|---|---|
| `\titlepagestyle{A\|B}` | Pick title-page layout |
| `\titlepageimage{file}` | Background photo for Style B |
| `\titlepagelogo[opts]{file}` | Append a logo to the bottom-left strip (call once per logo) |
| `\outlineframe[Title]` | Styled `\tableofcontents` slide |
| `\mainend` | Freeze the section-page progress-bar denominator before back-matter |
| `\citefoot{key}` | Inline `[n]` + full reference as a small footnote |
| `\bibliographyframe[Title]{ref}` | Multi-page bibliography frame |

`main.tex` is both the demo and the documentation — every feature is shown
with the surrounding source comments explaining the intent.

## License & credits

- Theme code in this repo: do whatever you'd like with it; attribution
  appreciated but not required.
- The EPFL name, logo, and visual identity are the property of EPFL. This
  repository ships the logo files for convenience but claims no rights over
  them. If you are not affiliated with EPFL, please don't use this template
  to impersonate the institution.

Iteratively put together by Julien Pallage with the help of Claude Code.
