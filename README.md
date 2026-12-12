# Same-Passage LTAS Difference

Plots the difference in long-term average spectrum (LTAS) between two or more lossless recordings of the same passage.

Each recording's long-term average power spectrum is computed and smoothed. One recording is chosen as the reference, and its spectrum is subtracted from each of the others. The content the recordings share cancels, and what remains is the difference between them. The curves can be level-matched over a chosen band.

It shows the difference between recordings. It does not measure the absolute response of any one piece of equipment.

WAV, FLAC and AIFF files are accepted. Lossy formats are rejected.

It runs on myhi.fi at <https://myhi.fi/tools/spectrum-compare>, where it is titled "Spectrum Comparison".

The method, the inputs and the limits are described on the tool's about page: <https://myhi.fi/tools/spectrum-compare-about>.

## What is in this repo

| File | What it is |
|---|---|
| `spectrum-compare-dsp.js` | The signal processing, with no page or sound dependencies; it exposes itself as `SpectrumDSP` |
| `spectrum-compare.js` | The interface: file loading, the plots, the table and the downloads |
| `spectrum-compare.css` | Its styles |
| `.github/workflows/publish.yml` | Publishes the files above to the site |
| `LICENSE` | The licence |

There is no build step and nothing to install. The files here are the files the site serves.

## How the tool is loaded

This repo has no page of its own. The site's page loads, in this order:

1. `spectrum-compare.css`
2. React 18.3.1 and ReactDOM 18.3.1 from cdnjs, then Plotly 2.35.2 from cdn.plot.ly
3. `spectrum-compare-dsp.js` and `spectrum-compare.js`, in that order

The script draws the tool inside the element with the id `spectrum-compare`. The page also loads the IBM Plex Sans and IBM Plex Mono fonts from Google Fonts.

That page is `tools/spectrum-compare.md` in `FidelisAnalog/Documentation`. It belongs to the site's repository, not to this one.

## How this repo publishes to myhi.fi

Nothing is copied by hand. Every push to `main` runs `.github/workflows/publish.yml`, which opens a pull request in the site's repository (`FidelisAnalog/Documentation`) containing `spectrum-compare-dsp.js`, `spectrum-compare.js` and `spectrum-compare.css`, if they differ from what the site has. Merging that pull request puts the change live at `https://myhi.fi/tools/spectrum-compare`.

The site's copies of these files are generated from this repo. Edit them here, not there.

## History

The tool was written inside the site's repository and moved here on 2026-12-11 with its commit history. It was added to the site on 2026-12-06 together with a bare test page. That page is in the early commits and was removed on 2026-12-11.

## Licences

- **This project:** Common Public Attribution License 1.0. Copyright (c) 2026 John P. Jones III. See [LICENSE](LICENSE).
- **React and Plotly:** loaded by the page from public CDNs and not included in this repo. Both are under the MIT licence.
