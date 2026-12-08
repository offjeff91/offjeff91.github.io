# offjeff91.github.io

Public developer page (`index.html`) and CV. No build step for the site.

## Rebuilding the CV PDF

`cv/cv.html` is the source of `Jefferson_Fernandes-CV.pdf`. After editing it, run:

    bin/build-cv

It needs Chrome or Chromium (found on PATH, or set `CHROME_BIN=/path/to/chrome`); without one it falls back to Playwright. Page size and margins come from the `@page` rule in `cv/cv.html` (A4, 14mm 17mm). The CSS asks for "Latin Modern Roman", then "CMU Serif", "Times New Roman", serif: the PDF embeds whichever of these the machine has, so rebuild on the machine whose fonts you want.
