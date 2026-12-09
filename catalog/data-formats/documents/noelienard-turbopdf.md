# TurboPDF

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust, TypeScript` · `MIT` · 🟢 active

> Rust HTML/React/Markdown-to-PDF engine; its '~20 ms vs 700-900 ms in Chrome' row has no browser benchmark in the repository.

| | |
|---|---|
| **Beats** | Puppeteer / Playwright printing HTML to PDF through headless Chromium |
| **Claimed result** | 3-page invoice, 200 rows: ~20 ms vs 700–900 ms for Puppeteer / Playwright printing an already-open page (about 40×) |
| **Workload** | Render a generated 200-row invoice (3 pages) from HTML to PDF |
| **Metric** | milliseconds per document |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Last commit** | 2026-11-19 |
| **Platforms** | Node.js native addon (about 11 MB with fonts) |
| **Install** | npm install turbopdf |
| **Links** | [repository](https://github.com/noeLienard/turbopdf) · [documentation](https://www.npmjs.com/package/turbopdf) · [benchmark](https://github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecaddbc3f10f54/README.md) |

## Verdict

'About 40x faster than a headless browser' rests on one rounded row, ~20 ms against 700-900 ms for a 3-page invoice, on unspecified Apple Silicon. The README says to reproduce it with npm run bench, but that script times only TurboPDF; no browser run is in the repository. A native layout engine skipping browser launch is plausibly much faster, but the ratio is not reproducible from the project.

**Why tier D:** One approximate comparison row with no browser harness, Chromium version or exact machine; the published script covers only TurboPDF.

## Use it when

- You render invoices or reports on serverless platforms where launching Chromium is slow or impossible
- You want byte-identical PDFs and tagged PDF/UA output

## Skip it when

- Your documents rely on CSS or JavaScript that only a browser supports
- You need the 40x figure for a decision: measure your own documents against Puppeteer

## How it is fast

It lays out HTML and CSS (Flexbox, Grid) and writes PDF in one native process with built-in fonts, so there is no browser to launch, no page to load and no IPC to Chromium's print pipeline.

## What it costs

- A subset of CSS compared with a real browser
- An 11 MB native module

## Problems with the evidence

- No browser timing code in bench/run.ts, despite the README's reproduction note
- Browser timings count only printing an already-open page, per the footnote
- Rounded values on an unnamed Apple Silicon machine

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | 3-page invoice, 200 rows | **~20 ms** | 700–900 ms | – | – |
>
> — [github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecadd…](https://github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecaddbc3f10f54/README.md)

> A 3-page invoice renders in **~20 ms**, about 40× faster than a headless browser.
>
> — [github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecadd…](https://github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecaddbc3f10f54/README.md)

> Measured on Apple Silicon; browser timings count only printing an already-open page. Reproduce with `npm run bench`.
>
> — [github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecadd…](https://github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecaddbc3f10f54/README.md)

> "bench": "tsx bench/run.ts"
>
> — [github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecadd…](https://github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecaddbc3f10f54/package.json)

> { name: 'invoice, 200 table rows', options: { html: table(200) }, runs: 30, outputs: true },
>
> — [github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecadd…](https://github.com/noeLienard/turbopdf/blob/4de5888ef5710d80e57361efb4ecaddbc3f10f54/bench/run.ts)

</details>
