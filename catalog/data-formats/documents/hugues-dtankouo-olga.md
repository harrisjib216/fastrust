# Olga (PDF/DOCX/XLSX/HTML to Markdown and JSON extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (with Python bindings as olgadoc)` · `Apache-2.0` · 🟡 stale

> One Rust engine that turns PDF, DOCX, XLSX and HTML into Markdown/JSON; its own reproducible audit shows it level with PyMuPDF and calamine, not the headline 15-40x.

| | |
|---|---|
| **Beats** | The best open-source extractor per format: PyMuPDF and pdftotext for PDF, calamine and openpyxl/pandas for XLSX, docx2txt and pandoc for DOCX, BeautifulSoup and pandoc for HTML |
| **Claimed result** | README/BENCHMARKS.md: 15-40x; 1-page PDF 8 ms vs pdftotext -layout 75 ms (9x); 5-page DOCX 2 ms vs pandoc 170 ms (85x); HTML 1-5 ms vs pandoc 76 ms. Reproducible audit (best-of-10): invoice PDF 4.19 ms vs PyMuPDF 5.98 ms; 805-page PDF 1956.39 ms vs PyMuPDF 1494.63 ms; complex.xlsx 2.71 vs calamine 2.67 ms; DOCX 2.56 vs docx2txt 1.70 ms; HTML 0.96 vs bs4 2.47 ms; 50-file mixed corpus 1.62x faster than a hand-routed pipeline |
| **Workload** | Text/Markdown extraction from seven fixtures (1-page and 805-page PDF, three XLSX workbooks, an HTML article, a DOCX design doc) through the Python binding, plus a 50-file mixed corpus |
| **Metric** | best-of-10 wall time per document in a fresh Python subprocess after one warm-up call |
| **Hardware** | Linux sandbox, 2 vCPUs, 9 GB RAM (audit); unstated for the README table |
| **OS** | Linux |
| **Toolchain** | olga/olgadoc 0.1.0, Rust 1.95.0, CPython 3.12; PyMuPDF 1.23.x, python-calamine 0.6.2, docx2txt 0.8, beautifulsoup4 4.12.x |
| **Measured** | 2026-04-21 |
| **Last commit** | 2026-05-25 |
| **Platforms** | Any Rust target; Python wheels |
| **Install** | cargo add olga, or pip install olgadoc |
| **Links** | [repository](https://github.com/Hugues-DTANKOUO/olga) · [documentation](https://docs.rs/olga) · [benchmark](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md) |

## Verdict

The README's '15-40x faster than equivalent-quality OSS tools' rests on single-document timings against pdftotext, pandoc and pandas.read_excel. The repository's own reproducible audit, which times each library in a fresh Python process with a warm-up and best-of-10, finds Olga roughly level with the fastest specialist: 1.4x faster than PyMuPDF on a one-page invoice (4.19 vs 5.98 ms) but 1.3x slower on an 805-page book (1956 vs 1495 ms), tied with calamine on XLSX, 1.5x slower than docx2txt, and 2.6x faster than BeautifulSoup on HTML (derived from page data). Its real advantages are richer output (Excel display formats, comments, layout) and one API for four formats, with a 1.62x edge over a hand-routed best-of-breed pipeline.

**Why tier A:** The audit in olga_v0.1.0_benchmark/ ships fixtures, scripts and raw CSVs and states the host, Python, Rust and every competitor's version; it is described as an independent engineer's work but lives in the author's repository with no named author. The 15-40x table in BENCHMARKS.md is also called third-party but has no harness or hardware.

## Use it when

- You want one API and consistent Markdown across PDF, DOCX, XLSX and HTML
- You need XLSX values as Excel displays them (number formats, comments, errors), which calamine and openpyxl drop

## Skip it when

- You only extract PDFs and PyMuPDF already works: it was faster on a long book
- Article-body extraction from web pages; the audit says trafilatura is better at removing boilerplate

## How it is fast

It reads each format natively in Rust (the PDF content stream, the OOXML zip parts, the HTML DOM) with no external process or Python object model, so small documents finish in a few milliseconds; the larger wins in the README come from comparing against command-line converters and pandas.

## What it costs

- Extracts more characters than competitors because it preserves layout, which may be more text than you want

## Problems with the evidence

- The 15-40x table compares against pandoc, pdftotext and pandas on single small files with no harness or hardware published
- The audit notes that an earlier iteration of its own benchmark was biased by about 70x through import costs, which shows how sensitive these millisecond timings are
- Table detection gives many false positives on prose-heavy PDFs, per the audit
- Single author; v0.1 in April 2026 and no commits since May

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> | PDF (1 page dense) | **8 ms** | `pdftotext -layout` — 75 ms | **9×** | | DOCX (5 pages) | **2 ms** | `pandoc` — 170 ms | **85×** |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/README.md)

> **15–40× faster than the equivalent-quality open-source tool, on every format Olga supports.**
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/BENCHMARKS.md)

> | **HTML** | `faq.html` (form + tables) | **1–5 ms** | `pandoc` — 76 ms | **15–80×** |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/BENCHMARKS.md)

> - **Host:** Linux sandbox, 2 vCPUs, 9 GB RAM, no GPU - **Python:** 3.12 (CPython) - **Rust:** 1.95.0 (stable, release builds only)
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> Reported figures are **best-of-10** and **median**.
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> | `rust_book.pdf`       | The Rust Programming Language (print)   | 805 pages      |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> previous iterations of this benchmark were biased by ~70× because one-shot `import` + `open` costs were being charged to olgadoc
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> | weird_invoice.pdf    | **olgadoc**   |   **4.19** |   **4.58** |     9 296 | ★       | | weird_invoice.pdf    | pdfplumber    |      75.37 |      88.28 |     1 994 |         | | weird_invoice.pdf    | pymupdf       |       5.98 |       6.20 |     1 996 |         |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> | rust_book.pdf        | olgadoc       |    1956.39 |    2013.82 | 1 544 291 |         | | rust_book.pdf        | **pymupdf**   | **1494.63**| **1530.07**| 1 307 532 | ★       |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> | complex.xlsx         | olgadoc       |       2.71 |       2.83 |     8 683 |         | | complex.xlsx         | **calamine**  |   **2.67** |   **2.82** |     3 885 | ★       |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> | complex.html         | **olgadoc**   |   **0.96** |   **1.19** |     1 309 | ★       | | complex.html         | bs4           |       2.47 |       2.76 |     1 092 |         |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> | complex.docx         | olgadoc       |       2.56 |       2.99 |     1 039 |         | | complex.docx         | **docx2txt**  |   **1.70** |   **1.99** |       909 | ★       |
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> on a 50-file mixed corpus, olgadoc processes    1.62× faster than a hand-routed "best-of-breed" pipeline AND extracts    2.62× more characters.
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

> table detection produces many false positives on prose-heavy PDFs
>
> — [github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743…](https://github.com/Hugues-DTANKOUO/olga/blob/ad3b1c641e54a7fda92d399f6e9743007cde3f8e/olga_v0.1.0_benchmark/REPORT.md)

</details>
