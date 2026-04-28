# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A LaTeX Beamer theme that reproduces EPFL's 2019 visual identity (logo, palette, title pages). It is a *theme*, not a build system: there is no Makefile, no test suite, no package manager. The "code" is four `.sty` files plus a `main.tex` walkthrough that doubles as the demo and the documentation.

## Build

```sh
pdflatex main.tex     # run TWICE for overlays + cross-refs
bibtex   main         # resolve citations
pdflatex main.tex
pdflatex main.tex
```

The bibliography uses `IEEEtranN.bst` (IEEE numeric for natbib). If `bibtex` reports `IEEEtranN.bst not found`, install it via TeX Live's `IEEEtran` package — it is not vendored in this repo.

All assets must sit next to `main.tex` (the theme uses bare filenames, no path resolution): `epfl-logo-red.png`, `epfl-logo-white.png`, and any image passed to `\titlepageimage{...}`.

## Theme architecture

The four `.sty` files follow Beamer's standard color/inner/outer/master split. `\usetheme{EPFL}` in `beamerthemeEPFL.sty` loads the other three; do not load them directly.

- **`beamercolorthemeEPFL.sty`** — defines the nine `EPFL*` named colors (e.g. `EPFLRed`, `EPFLDarkGray`, `EPFLTeal`). These colors are referenced by name from the inner/outer themes *and* from user code in `main.tex` (TikZ, `\textcolor`, `lstlisting`). Renaming any of them is a breaking change across the repo.
- **`beamerouterthemeEPFL.sty`** — headline, footline, frame title. The frame title is rendered *inside* the headline via TikZ (not via the standard `frametitle` template, which is intentionally left empty) so the logo, title, and page number sit on one line. The footline is a small red square + slide number anchored to `current page.south {west,east}`.
- **`beamerinnerthemeEPFL.sty`** — title pages, section pages, blocks, bibliography. This is by far the largest file and where most theme behavior lives.

### Title page dispatcher

Two title page layouts coexist behind one `\titlepage` call. The user picks via `\titlepagestyle{A}` (white bg, red title box, gray role box) or `\titlepagestyle{B}` (full-bleed photo + red strip). Style B requires `\titlepageimage{file}` — if absent, it falls back to a dark gradient. Style B uses `epfl-logo-white.png`, Style A uses `epfl-logo-red.png`.

### Section pages and the progress bar

`\AtBeginSection` (in `beamerthemeEPFL.sty`) auto-inserts a `\sectionpage` for every `\section{...}`, metropolis-style. The section page renders a thin progress bar whose denominator is controlled by `\mainend`:

- Place `\mainend` just before `\section{References}` / `\appendix`.
- It writes the current `framenumber` to the `.aux`, freezing it as the denominator on the *next* compile. Without `\mainend`, the denominator is `\inserttotalframenumber` (which counts back-matter too, deflating the bar).

This means progress-bar values are **one compile behind**. After moving `\mainend`, run `pdflatex` twice.

### Citations: `\cite`, `\citefoot`, `\bibliographyframe`

The inner theme loads `natbib` with `[numbers,square,sort&compress]` and `bibentry`, and primes `bibentry` via `\AtBeginDocument{\nobibliography*}`. The starred form is required: a plain `\nobibliography` would emit a duplicate `\bibdata` and clash with the real `\bibliography{ref}` inside `\bibliographyframe`.

- `\cite{key}` — inline `[n]` only.
- `\citefoot{key}` — inline `[n]` *plus* a tiny light-gray footnote with the full `\bibentry{key}` expansion. Implemented by locally redefining `\thefootnote` to suppress the marker.
- `\bibliographyframe[Title]{bibfile}` — wraps `\bibliography{...}` in a frame with `[allowframebreaks,noframenumbering]`. The `noframenumbering` keeps reference pages from inflating the headline page number.

### Overlay/animation contract

The headline page number uses `\insertframenumber` (frame index, not page index), so it does *not* advance across `\pause`, `\uncover`, `\only`, `\alt`, or `[<+->]` overlays of the same frame. This is the mechanism that makes overlays feel like one animated slide. Don't switch to `\insertpagenumber` without understanding this trade-off.

## Conventions when editing

- The `.sty` files contain extensive header comments describing each block's intent and the tunable knobs (e.g. frame-title size in `beamerthemeEPFL.sty`, the `\epfl@headlineY` offset in the outer theme). Prefer adjusting those knobs to rewriting the templates.
- TikZ overlays are anchored to `current page.*` and shifted in cm — keep new overlays consistent with this convention rather than mixing in `\hspace`/`\vspace` based positioning.
- The theme's macros are namespaced `\epfl@...` (internal) vs. `\titlepagestyle`, `\titlepageimage`, `\outlineframe`, `\bibliographyframe`, `\citefoot`, `\mainend` (public). Keep new internal helpers under the `\epfl@` prefix.
