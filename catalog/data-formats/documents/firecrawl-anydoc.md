# anydoc (office documents to Markdown)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust converter from fourteen office formats to Markdown; a 4.4 ms median per document against 102-135 ms for pandoc and markitdown, measured over different document subsets.

| | |
|---|---|
| **Beats** | Microsoft markitdown and pandoc (the usual document-to-Markdown converters), plus LibreOffice headless, unstructured, docling and mammoth; versions not stated |
| **Claimed result** | Median time to convert one document: anydoc 4.4 ms (14/14 formats) vs markitdown 134.8 ms (6/14), pandoc 102.1 ms (5/14), mammoth 52.5 ms (docx only), docling 513.6 ms, unstructured 572.9 ms and LibreOffice 1129.5 ms; about 31x faster than markitdown and 23x faster than pandoc (derived from page data). Judged quality score 81 vs 65 (markitdown) and 56 (pandoc). |
| **Workload** | 100 real-world office documents in fourteen formats (doc, docx, docm, xls, xlsx, xlsm, ppt, pptx, odt, ods, odp, rtf, epub, csv; no PDF), each converted to Markdown once, warm |
| **Metric** | median wall time per document (ms); LLM-judged quality score |
| **Hardware** | AMD Ryzen 9 9950X3D, 64 GB DDR5-6400 |
| **OS** | Windows 11 |
| **Toolchain** | cargo build --release --example convert (rustc version not stated) |
| **Measured** | 2026-08 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Any Rust target; npm and PyPI packages are also published |
| **Install** | cargo add anydoc |
| **Links** | [repository](https://github.com/firecrawl/anydoc) · [documentation](https://docs.rs/anydoc) · [benchmark](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/README.md) |

## Verdict

anydoc's 4.4 ms median per document is far below markitdown's 134.8 ms and pandoc's 102.1 ms, but each median is taken over a different subset of the corpus (each tool only converts the formats it supports), each document was converted once, and pandoc and LibreOffice are timed with process spawn while anydoc is not. The direction is credible; the size of the gap is not a like-for-like measurement.

**Why tier B:** The README numbers are first-party, with the harness in the repository but a private corpus, unpinned competitor versions and single warm runs; the competing BulkParse project independently timed anydoc 0.2.4 against MarkItDown and pandoc on its own 200-document corpus in one pass, with the same different-subset limitation, and found a smaller but still large gap.

## Use it when

- You feed a mixed stream of office documents into an indexing or LLM pipeline and conversion time or Python dependencies matter
- You need legacy binary formats (doc, xls, ppt) without installing LibreOffice

## Skip it when

- Your documents are PDFs, which this benchmark leaves out
- You need pandoc's breadth of output formats rather than Markdown

## How it is fast

Parses OOXML, OLE, ODF, RTF and EPUB natively in one Rust process and writes Markdown directly, without the Python interpreter and intermediate object models of markitdown or the HTML round-trip and process start-up of the LibreOffice and pandoc pipelines.

## What it costs

- Markdown is the only output; layout and styling beyond structure are dropped
- A young project compared with pandoc and LibreOffice's long-tested import filters

## Problems with the evidence

- Each tool's median is over only the documents in the formats it supports, so the medians cover different files
- pandoc and LibreOffice timings include process spawn; anydoc's comes from the time its CLI reports, which excludes it
- Published numbers use one warm conversion per document (--iters 1), and competitor versions are not pinned
- Quality scores come from an LLM judge, and the prose gives mammoth's score as 69 while the table shows 70
- The corpus is private, so the numbers cannot be reproduced exactly
- In a November 2026 run by the competing BulkParse project (one pass over 200 real-world documents in 19 formats on an Apple M3 Max, OCR off), anydoc 0.2.4 had a 5.27 ms median per successful document against 73.69 ms for MarkItDown and 101.74 ms for pandoc, roughly 14x and 19x rather than the README's 31x and 23x, again with each engine's median over a different successful subset and with pandoc's process launch included.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> anydoc is measured against six other converters on 100 real-world documents spanning fourteen formats. Scores run from 0 to 100, higher is better; speed is the median time to convert one document.
>
> — [github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf…](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/README.md)

> | anydoc       | **14/14** | **4.4**   | 94          | **81** | **87**       | **79**    | **78**     | **81**      | | libreoffice  | 12/14     | 1129.5    | 87          | 40     | 59           | 42        | 40         | 24          | | unstructured | 8/14      | 572.9     | 58          | 63     | 76           | 59        | 51         | 63          | | markitdown   | 6/14      | 134.8     | 33   …
>
> — [github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf…](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/README.md)

> Speed is one warm conversion per document on a Ryzen 9 9950X3D (Windows 11, 64 GB DDR5-6400). anydoc and the Python libraries are timed with process spawn excluded; the CLI tools include it, since that is how they are used.
>
> — [github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf…](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/README.md)

> the corpus is not redistributable and is not in the repo.
>
> — [github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf…](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/README.md)

> (mammoth's 69 is docx alone, while anydoc's 81 spans all fourteen)
>
> — [github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf…](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/README.md)

> Office, text, and presentation documents; PDFs are out of scope.
>
> — [github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf…](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/bench/README.md)

> the published numbers use `--iters 1`,   one warm conversion per document.
>
> — [github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf…](https://github.com/firecrawl/anydoc/blob/6feb6c2aedd69b97fa8af112ffeb187dcf79986e/bench/README.md)

> One diagnostic pass on an Apple M3 Max with 36 GiB RAM, November 13, 2026. OCR was disabled.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/README.md)

> | Engine | Nonempty outputs | Formats with output | Median ms¹ | Attempt time s¹ | CPU s² | Peak RSS MiB³ |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/README.md)

> | AnyDoc | 185/200 | 15/19 | 5.27 | 13.72 | 13.67 | 2,615.8 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/README.md)

> | MarkItDown | 128/200 | 13/19 | 73.69 | 140.33 | 147.93 | 3,075.5 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/README.md)

> | Pandoc | 102/200 | 8/19 | 101.74 | 59.75 | 58.02 | 2,130.9 |
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/README.md)

> Each engine has a different successful subset: these totals and medians are **not an equal-workload ranking**.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/README.md)

> Worker startup is excluded, first-use work remains included, and required CLI launches are included.
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/README.md)

> 0.2.4 (vendored source snapshot)
>
> — [github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d116…](https://github.com/bulkgrid/bulkparse/blob/5db630177558926631ad650354e9d1163cdcff60/reports/mixed-200-2026-11-13/versions.json)

</details>
