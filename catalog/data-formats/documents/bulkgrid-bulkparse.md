# BulkParse (document to Markdown/JSON conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust document-to-Markdown converter; converted 200 PDFs in 0.44 s against PyMuPDF4LLM's 15.7 s and Docling's 64.5 s, on a corpus that shaped its own development.

| | |
|---|---|
| **Beats** | PyMuPDF4LLM 2.1 (MuPDF-based PDF to Markdown for LLM pipelines), Docling 2.150.0 and MarkItDown 0.1.9; other native parsers (LiteParse 2.18.0, pdf-inspector 1.25.2, AnyDoc 0.2.4, OpenDataLoader 2.5.22) also in the table |
| **Claimed result** | 200 PDFs from opendataloader-bench, OCR off, median of five passes: BulkParse 0.440 s (169.0 MiB peak, overall quality 0.901) vs LiteParse 0.733 s (64.2 MiB), pdf-inspector 0.870 s, AnyDoc 1.217 s, OpenDataLoader 1.588 s, MarkItDown 15.403 s, PyMuPDF4LLM native 15.668 s (476.4 MiB), PyMuPDF4LLM learned layout 17.319 s, Docling 64.490 s (1589.3 MiB, quality 0.887). README: '40% less conversion time than the next-fastest configuration'. That is about 36x faster than PyMuPDF4LLM native and about 147x faster than Docling (derived from page data). Mixed 200-document, 19-format corpus: attempt time 13.84 s and 1,693.5 MiB peak vs AnyDoc 13.72 s, Pandoc 59.75 s, Docling 800.28 s |
| **Workload** | Converting 200 PDFs from opendataloader-bench to Markdown with OCR disabled (one excluded warm-up, five rotating sequential passes, startup and model loading excluded; reads, conversion, Markdown export and writes included), scored for reading order (NID), tables (TEDS) and headings (MHS); and a separate single pass over 200 real-world documents in 19 formats (PDF, Office, spreadsheets and more). |
| **Metric** | time per corpus, peak RSS, extraction quality scores |
| **Hardware** | Apple M3 Max, 36 GiB RAM |
| **OS** | macOS |
| **Toolchain** | BulkParse 0.1.0 (PDF run) as built by the authors; rustc version and flags not stated. Most profiles single-threaded; Docling with four CPU threads |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Rust library and CLI with Python, Node.js and WebAssembly bindings |
| **Install** | cargo add bulkparse, or npx @bulkgrid/bulkparse parse document.docx |
| **Links** | [repository](https://github.com/bulkgrid/bulkparse) · [documentation](https://docs.rs/bulkparse) · [benchmark](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md) |

## Verdict

On the 200-PDF run BulkParse is far ahead of the Python stacks (0.440 s vs 15.668 s for PyMuPDF4LLM native and 64.490 s for Docling) and narrowly ahead of other native parsers (0.733 s for LiteParse, 40% less time), with the best quality scores. But the report says the corpus informed BulkParse's development, so its quality lead is not an unseen-data result, and on the mixed 19-format corpus its total attempt time (13.84 s) and 1,693.5 MiB peak RSS are no better than AnyDoc's 13.72 s.

**Why tier A:** First-party, but the harness, per-pass timings and effective settings of every engine are published in the repository and the machine is stated; rustc version and build flags are not.

## Use it when

- Bulk ingestion of born-digital PDFs and Office files into Markdown or JSON for search or RAG, where Python converters such as Docling or MarkItDown take minutes
- You want one library for many formats from Rust, Python, Node.js or the browser

## Skip it when

- Memory is tight: LiteParse used 64.2 MiB on the PDF run against BulkParse's 169.0 MiB, and the mixed-format run peaked at 1,693.5 MiB
- Your documents are scanned images: the comparison is OCR-off, and its OCR path is a separate, slower pipeline
- You need quality you can trust on unseen layouts: the scores come from a corpus the parser was tuned on

## How it is fast

PDF text and layout are recovered natively in Rust on top of lopdf, without a Python runtime, a rendering engine or learned layout models; reading order, tables and headings come from geometric heuristics, and OCR is an optional separate path, so a born-digital PDF never touches a neural network.

## What it costs

- Heuristic layout recovery can miss what learned-layout models catch on complex pages
- Higher peak memory than the leanest native PDF parser in the comparison

## Problems with the evidence

- The report states that the PDF corpus informed parser development, so quality scores are not an unseen generalisation estimate
- First-party run on one Apple laptop; rivals' settings were chosen by the BulkParse authors (published in effective-options.json)
- The mixed-format comparison shows the best of three BulkParse checks against one pass of every other engine, and each engine succeeded on a different subset, so the README itself says it is not an equal-workload ranking
- The README's planned quality review (to be labelled assistant-reviewed, not blind) is still pending; the scores above are automated reading-order, table and heading metrics

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> November 12, 2026 · Apple M3 Max · 36 GiB RAM.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> | BulkParse 0.1.0 | 0.901 | 0.919 | 0.887 | 0.860 | 0.440 | 169.0 | 200/200 | | LiteParse 2.18.0 | 0.886 | 0.916 | 0.818 | 0.824 | 0.733 | 64.2 | 200/200 | | pdf-inspector 1.25.2 | 0.870 | 0.911 | 0.800 | 0.777 | 0.870 | 169.4 | 200/200 | | AnyDoc 0.2.4 | 0.867 | 0.906 | 0.814 | 0.772 | 1.217 | 174.1 | 197/200 | | OpenDataLoader 2.5.22 | 0.843 | 0.913 | 0.483 | 0.757 | 1.588 | 724.7 | 200/200 | | …
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> The corpus has informed parser development; these scores are not an unseen generalization estimate.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> | BulkParse 0.1.0 | 0.456, 0.427, 0.440, 0.461, 0.387 | 0.387–0.461 | True |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/broad-benchmark-2026-11-12/README.md)

> Its **0.440-second median uses 40% less conversion time than the next-fastest configuration**.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/README.md)

> **200 PDFs from opendataloader-bench · OCR off · eight engines, nine configurations.** Measured November 12, 2026 on an Apple M3 Max with 36 GiB RAM, using one excluded warm-up and five rotating sequential passes.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/README.md)

> | BulkParse | 200/200 | 19/19 | 3.26 | 13.84 | 13.74 | 1,693.5 | | AnyDoc | 185/200 | 15/19 | 5.27 | 13.72 | 13.67 | 2,615.8 | | Docling | 191/200 | 15/19 | 722.35 | 800.28 | ≥ 724.97 | ≥ 3,278.8 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/README.md)

> | Pandoc | 102/200 | 8/19 | 101.74 | 59.75 | 58.02 | 2,130.9 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/README.md)

> these totals and medians are **not an equal-workload ranking**
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/README.md)

> pdf = ["dep:lopdf", "dep:unicode-bidi", "dep:unicode-normalization"]
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/crates/bulkparse/Cargo.toml)

</details>
