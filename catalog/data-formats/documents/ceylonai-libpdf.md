# libpdf (Neon PDF-to-text addon on lopdf, against pdf-parse and pdf-lib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> A lopdf text-extraction addon whose 'best overall' PDF benchmark is one cold timing per library, with pdf-lib only loading files.

| | |
|---|---|
| **Beats** | pdf-parse (Mozilla pdf.js text extraction for Node.js); pdf-lib is also in the table |
| **Claimed result** | ms per file, pdf-parse vs pdf-lib vs libPdf: small 68.80 vs 6.81 vs 5.88; medium 32.10 vs 4.17 vs 9.92; large 223.42 vs 125.85 vs 118.92; complex 452.17 vs 113.37 vs 88.71 |
| **Workload** | Loading four bundled PDFs (small, medium, large, complex) and extracting text (pdf-parse, libpdf) or only parsing the document (pdf-lib), once each |
| **Metric** | milliseconds, single run |
| **Toolchain** | lopdf 0.32 via Neon 1.0; Node.js version not stated |
| **Measured** | 2024-05-29 |
| **Last commit** | 2024-05-29 |
| **Platforms** | Node.js addon (Neon) |
| **Install** | npm install libpdf |
| **Links** | [repository](https://github.com/ceylonai/libpdf) · [documentation](https://www.npmjs.com/package/libpdf) · [benchmark](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md) |

## Verdict

Each number is a single performance.now() timing per library per file, with no warm-up, and pdf-parse always runs first, so its 68.80 ms on the small PDF includes cold pdf.js start-up. pdf-lib is timed only for PDFDocument.load (it cannot extract text), so it is not doing the same work. The two READMEs also disagree: the benchmark page calls libpdf best overall, while the main README says it is notably slow on complex PDFs, and on the medium file pdf-lib's load (4.17 ms) beat libpdf's extraction (9.92 ms).

**Why tier C:** First-party script and results CSV in the repository; no hardware, OS or Node.js version, one run each.

## Skip it when

- Choosing on speed: single cold timings with mismatched work do not support the ranking
- You need layout-aware text: lopdf's extraction is simpler than pdf.js's

## How it is fast

lopdf parses the PDF object structure and decodes content streams natively, extracting text without pdf.js's JavaScript layout pipeline; the benchmark does not establish by how much once start-up costs are excluded.

## What it costs

- A native addon; text extraction quality differs from pdf.js

## Problems with the evidence

- One timing per library per file, no warm-up, fixed run order
- pdf-lib only loads the document
- Main README and benchmark README contradict each other on complex PDFs

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> `libPdf` (5.88 ms) and `pdf-lib` (6.81 ms) both performed significantly faster than `pdf-parse` (68.80 ms).
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md)

> `pdf-lib` (4.17 ms) was the fastest, followed by `libPdf` (9.92 ms).
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md)

> `pdf-parse` (32.10 ms) was slower compared to both `libPdf` and `pdf-lib`.
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md)

> `libPdf` (118.92 ms) and `pdf-lib` (125.85 ms) had similar performance, with `libPdf` being slightly faster.
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md)

> `pdf-parse` (223.42 ms) was the slowest for large PDFs.
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md)

> `libPdf` (88.71 ms) significantly outperformed `pdf-lib` (113.37 ms) and `pdf-parse` (452.17 ms).
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md)

> **Best Overall Performance**: `libPdf` consistently showed the best performance across different PDF sizes and complexities.
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/README.md)

> **Inefficiency with Complex PDFs**: `libPdf` shows a notable drop in performance with complex PDFs, taking    significantly longer compared to `pdf-parse` and `pdf-lib`.
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/README.md)

> await pdfLib.PDFDocument.load(data, {         ignoreEncryption: true     });
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/index.ts)

> const timePdfParse = await benchmarkPdfParse(file);         const timePdfLib = await benchmarkPdfLib(file);         const timeLibPdf = await benchmarkLibPdf(file);
>
> — [github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d…](https://github.com/ceylonai/libpdf/blob/150cbccb526e7c8bf1d05afd6e93c59b59d366e0/benchmark/index.ts)

</details>
