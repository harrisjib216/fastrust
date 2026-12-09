# pdf-inspector (Firecrawl PDF classification and Markdown extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (bindings for Python, Node.js and browser WebAssembly)` · `MIT` · 🟢 active

> Rust PDF classifier and text-to-Markdown extractor that converts native-text PDFs about 18x faster than MarkItDown or PyMuPDF4LLM in an independent re-run, with better table scores.

| | |
|---|---|
| **Beats** | MarkItDown and PyMuPDF4LLM (MuPDF), the common local Python PDF-to-Markdown converters, run on the same 200 PDFs with OCR off |
| **Claimed result** | 200 opendataloader-bench PDFs, OCR off, one process. README (Apple M4 Pro): pdf-inspector 0.470s vs 16.165s MarkItDown and 17.117s pymupdf4llm; overall score 0.875 vs 0.589 and 0.735. BulkParse re-run (Apple M3 Max, pdf-inspector 1.25.2): 0.870 s vs 15.403 s MarkItDown and 15.668 s PyMuPDF4LLM native, five passes 0.867-0.909 s; overall 0.870 vs 0.589 and 0.735. About 34x to 36x in the README and 18x in the re-run (ratios derived from page data) |
| **Workload** | Converting the 200 PDFs of the opendataloader-bench corpus to Markdown with OCR disabled, sequentially in a single process, after a warm-up run; the median of five complete corpus passes is reported, alongside reading-order (NID), table (TEDS) and heading (MHS) scores. |
| **Metric** | time for the 200-PDF corpus, and extraction quality scores |
| **Hardware** | Apple M4 Pro (README); Apple M3 Max, 36 GiB RAM (BulkParse re-run) |
| **OS** | macOS |
| **Toolchain** | pdf-inspector 1.25.2 in the re-run; MarkItDown 0.1.9 and PyMuPDF4LLM 2.1 (re-run), MarkItDown 0.1.5 and PyMuPDF4LLM 0.2.0 (README) |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux, macOS, Windows, and browsers through WebAssembly |
| **Install** | cargo add pdf-inspector, pip install pdf-inspector, or npm install @firecrawl/pdf-inspector |
| **Links** | [repository](https://github.com/firecrawl/pdf-inspector) · [documentation](https://docs.rs/pdf-inspector) · [benchmark](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md) |

## Verdict

An independent re-run by a competing parser's authors (BulkParse, on an Apple M3 Max) reproduces the shape of Firecrawl's README table: pdf-inspector converted the 200-PDF opendataloader-bench corpus in 0.870 s against 15.403 s for MarkItDown and 15.668 s for PyMuPDF4LLM native, about 18x (the README's own M4 Pro run shows about 34-36x), with higher reading-order, table and heading scores. It is not the fastest Rust option in either table: LiteParse (0.733 s) and BulkParse (0.440 s) were quicker in the re-run.

**Why tier B:** The re-run is by BulkParse's authors, independent of Firecrawl, with per-pass timings, versions and the protocol published in their repository; the README numbers are first-party with machine, versions and timing method stated and a public results branch.

## Use it when

- Bulk-converting native-text PDFs (reports, papers, invoices) to Markdown for LLM pipelines
- Routing documents: you want to know cheaply which PDFs or pages need OCR before paying for it

## Skip it when

- Scanned or image-only PDFs, where OCR dominates the cost and the parser speed does not matter
- You want the fastest or lowest-memory Rust option on this corpus: LiteParse and BulkParse beat it in the re-run

## How it is fast

It is a native parser that walks PDF content streams directly, samples a few pages to decide whether a document needs OCR at all, and parses each document once for both detection and extraction, so there is no Python interpreter, layout model or rendering pass in the loop.

## What it costs

- Heuristic layout and table detection: complex layouts can produce plausible but wrong Markdown
- Peak memory (169.4 MiB in the re-run) is well above LiteParse's 64.2 MiB

## Problems with the evidence

- The README labels the tested engine 'pdf-inspector 0.2.6' although the crate is at 1.27; the re-run used 1.25.2
- The BulkParse authors note that the corpus informed parser development, so scores are not an unseen-data estimate
- Time excludes process start-up; the Python baselines pay interpreter overhead that the per-document loop amortizes

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | pdf-inspector | **0.875** | **0.915** | **0.814** | 0.788 | **0.470s** |
>
> — [github.com/firecrawl/pdf-inspector/blob/72a3cdf9f2cc4f419ee5e9f8ccc…](https://github.com/firecrawl/pdf-inspector/blob/72a3cdf9f2cc4f419ee5e9f8ccce806e92c30e2d/README.md)

> | pymupdf4llm | 0.735 | 0.886 | 0.401 | 0.424 | 17.117s | | markitdown | 0.589 | 0.844 | 0.273 | 0.000 | 16.165s |
>
> — [github.com/firecrawl/pdf-inspector/blob/72a3cdf9f2cc4f419ee5e9f8ccc…](https://github.com/firecrawl/pdf-inspector/blob/72a3cdf9f2cc4f419ee5e9f8ccce806e92c30e2d/README.md)

> Results were refreshed on July 31, 2026, on an Apple M4 Pro. Engine versions were pdf-inspector 0.2.6, LiteParse 2.10.1, OpenDataLoader 2.2.1, PyMuPDF4LLM 0.2.0, and MarkItDown 0.1.5. Speed is the median of five alternating or rotating complete corpus runs after an excluded warm-up run, with each parser processing documents sequentially in a single process.
>
> — [github.com/firecrawl/pdf-inspector/blob/72a3cdf9f2cc4f419ee5e9f8ccc…](https://github.com/firecrawl/pdf-inspector/blob/72a3cdf9f2cc4f419ee5e9f8ccce806e92c30e2d/README.md)

> November 12, 2026 · Apple M3 Max · 36 GiB RAM.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> | pdf-inspector 1.25.2 | 0.870 | 0.911 | 0.800 | 0.777 | 0.870 | 169.4 | 200/200 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> | MarkItDown 0.1.9 | 0.589 | 0.844 | 0.273 | 0.000 | 15.403 | 297.8 | 200/200 | | PyMuPDF4LLM 2.1 — native | 0.735 | 0.885 | 0.403 | 0.423 | 15.668 | 476.4 | 200/200 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> | LiteParse 2.18.0 | 0.886 | 0.916 | 0.818 | 0.824 | 0.733 | 64.2 | 200/200 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> | pdf-inspector 1.25.2 | 0.884, 0.909, 0.867, 0.868, 0.870 | 0.867–0.909 | True |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> The corpus has informed parser development; these scores are not an unseen generalization estimate.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

</details>
