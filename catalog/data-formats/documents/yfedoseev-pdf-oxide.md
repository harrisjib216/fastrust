# pdf_oxide (PDF text extraction, Rust core with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (bindings for Python, Go, JavaScript, C# and others)` · `MIT OR Apache-2.0` · 🟢 active

> Rust PDF text-extraction library with Python bindings; its author measures 0.8 ms per document against 4.6 ms for PyMuPDF on 3,830 test-suite PDFs.

| | |
|---|---|
| **Beats** | PyMuPDF (MuPDF) text extraction from Python; also pypdfium2, pdfminer.six, pdfplumber and pypdf, and the Rust crates pdf-extract and lopdf |
| **Claimed result** | README: 0.8ms mean per document, 5× faster than PyMuPDF, 15× faster than pypdf, 29× faster than pdfplumber. Mean / p99 per PDF: pdf_oxide 0.8ms / 9ms, PyMuPDF 4.6ms / 28ms, pypdfium2 4.1ms / 42ms, pdfminer 16.8ms / 124ms, pdfplumber 23.2ms / 189ms, pypdf 12.1ms / 97ms; Rust crates pdf_extract 4.08ms / 37ms, lopdf 0.3ms / 2ms (lopdf has no text extraction). Per corpus, pdf_oxide vs pypdfium2 vs PyMuPDF: veraPDF 0.7ms vs 3.6ms vs 4.1ms, Mozilla pdf.js 1.1ms vs 5.8ms vs 6.2ms |
| **Workload** | Text extraction from every page of each of 3,830 PDFs (2,907 veraPDF conformance fixtures, 897 Mozilla pdf.js test files, 26 DARPA SafeDocs files), one PDF per process, single-threaded, 60-second timeout, no warm-up; wall time from file open to extracted text, called from Python for the Python libraries. |
| **Metric** | time per document (mean and p99); share of files processed without error |
| **Toolchain** | pdf_oxide 0.3.8 (the docs page says 0.3.11); other library versions, Python version and hardware not stated |
| **Measured** | 2026-02-22 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS, Windows; WebAssembly build for JavaScript |
| **Install** | cargo add pdf_oxide (Python: pip install pdf_oxide) |
| **Links** | [repository](https://github.com/yfedoseev/pdf_oxide) · [documentation](https://docs.rs/pdf_oxide) · [benchmark](https://pdf.oxide.fyi/docs/performance) |

## Verdict

The project's own table does show a 0.8 ms mean per document against 4.6 ms for PyMuPDF (5.75x), 4.1 ms for pypdfium2 and 12.1 ms for pypdf on a 3,830-file corpus, and 1.1 ms against 6.2 ms on the 897 pdf.js test files alone (derived from page data). But the figures are first-party, from version 0.3.8 in February 2026, produced by a harness that is not in the repository, and the methodology text does not match the tables (it describes 18 libraries, 3 Rust and 15 Python, where 14 are shown). Three quarters of the corpus is veraPDF's single-feature conformance fixtures rather than the "real-world PDFs" of the headline, and "pass" means extraction returned without error, not that the text was correct.

**Why tier B:** The README's cross-library numbers are first-party, with the corpora named but no hardware, versions or published harness. One independent comparison exists, by the author of the competing pdfboss, with its script public and the machine stated but no pdf_oxide version, on 40 real-world PDFs rather than the README's corpus.

## Use it when

- Extracting text or Markdown from many PDFs where PyMuPDF's AGPL license is a problem
- Batch text extraction pipelines (search indexing, RAG ingestion) where per-document overhead adds up

## Skip it when

- Layout fidelity matters more than speed: compare its output with PyMuPDF or pdfplumber on your own files first
- You need rendering: page rendering speed was not part of the comparison

## How it is fast

A native Rust parser that, per the author's optimization notes, walks the page tree once and caches every page, scans the file once to cache object offsets when the xref table is incomplete, extracts text spans in a single pass over each content stream, and preallocates the operator vector from the stream size. Those changes in 0.3.8 took the corpus mean from 23.3 ms to 0.8 ms and a 10,000-page file from 55 s to 332 ms.

## What it costs

- Younger and less battle-tested than MuPDF or PDFium on malformed and adversarial files
- Extraction quality is reported only as 99.5% text parity with PyMuPDF and pypdfium2, measured by the author

## Problems with the evidence

- First-party benchmark; the cross-library harness is not in the repository, and hardware and versions are not stated
- 2,907 of the 3,830 files are veraPDF fixtures that each test one PDF feature, so the mean is dominated by tiny documents; in the author's own v0.3.5 corpus run 87.1% of files took under 10 ms but p99 was 5,493 ms
- The numbers are for 0.3.8 (February 2026); the crate is now at 0.3.78, and the docs page attributes the same figures to 0.3.11
- The methodology says the harness runs 18 libraries (3 Rust, 15 Python), but the published tables list 9 Python and 5 Rust libraries; the website rounds the PyMuPDF ratio to 5.8x and the README to 5x
- "100% pass rate" counts 3,823 valid files that did not error; the pdf.js suite row in the README shows 99.2%
- An independent run by the author of the competing pdfboss (README of November 2026, Apple M3 Pro, best of 3 per file over 40 real-world PDFs, pdf_oxide's Python package from PyPI with to_plain_text_all) measured pdf_oxide's text extraction at 284 pages/s against 435 for PyMuPDF, about 1.5x slower rather than 5x faster (derived from page data); pdf_oxide's version is not recorded.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> - **Fast** — 0.8ms mean per document, 5× faster than PyMuPDF, 15× faster than pypdf, 29× faster than pdfplumber
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> Benchmarked on 3,830 PDFs from three independent public test suites (veraPDF, Mozilla pdf.js, DARPA SafeDocs). Text extraction libraries only (no OCR). Single-thread, 60s timeout, no warm-up.
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> | **PDFOxide** | **0.8ms** | **9ms** | **100%** | **MIT** | | PyMuPDF | 4.6ms | 28ms | 99.3% | AGPL-3.0 | | pypdfium2 | 4.1ms | 42ms | 99.2% | Apache-2.0 |
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> | pdfminer | 16.8ms | 124ms | 98.8% | MIT | | pdfplumber | 23.2ms | 189ms | 98.8% | MIT |
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> | pypdf | 12.1ms | 97ms | 98.4% | BSD-3 |
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> | pdf_extract | 4.08ms | 37ms | 91.5% | Basic | | lopdf | 0.3ms | 2ms | 80.2% | No built-in extraction |
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> | [Mozilla pdf.js](https://github.com/mozilla/pdf.js/tree/master/test/pdfs) | 897 | 99.2% |
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> 99.5% text parity vs PyMuPDF and pypdfium2 across the full corpus.
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/README.md)

> PDF Oxide v0.3.11 delivers 0.8ms mean text extraction in Python across a 3,830-PDF corpus — 5× faster than PyMuPDF and 15× faster than pypdf
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> Corpus PDFs PDF Oxide Mean pypdfium2 Mean PyMuPDF Mean veraPDF 2,907 0.7ms 3.6ms 4.1ms Mozilla pdf.js 897 1.1ms 5.8ms 6.2ms SafeDocs 26 0.9ms 4.0ms 4.3ms
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> v0.3.8 eliminated two critical O(n) bottlenecks that caused the mean to drop from 23.3ms to 0.8ms (Python) across the same corpus.
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> This is the fix that brought a 10,000-page PDF from 55 seconds to 332 milliseconds.
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> Each library processes all 3,830 PDFs using Python multiprocessing (one PDF per process) 60-second timeout per PDF
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> The benchmark harness runs all 18 libraries (3 Rust, 15 Python) on the same machine, same corpus, same conditions.
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> Of the 3,830 files, 3,823 are valid PDFs.
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> Extract text at 0.8ms mean — 5.8× faster than PyMuPDF
>
> — [pdf.oxide.fyi/docs/performance](https://pdf.oxide.fyi/docs/performance)

> | 100% pass rate on 3,830 PDFs | 0.8ms mean | 5× faster than PyMuPDF | v0.3.8
>
> — [github.com/yfedoseev/pdf_oxide/blob/b1fa84312ac9b84da11263290b2d110…](https://github.com/yfedoseev/pdf_oxide/blob/b1fa84312ac9b84da11263290b2d1104d009c359/README.md)

> <10ms:  4,396 (87.1%)
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/docs/VERIFICATION_RESULTS.md)

> **Percentiles**: min=0.1ms, p50=1.0ms, p90=19.8ms, p95=120.0ms, p99=5,493ms, max=119,753ms
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/docs/VERIFICATION_RESULTS.md)

> version = "0.3.78"
>
> — [github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56…](https://github.com/yfedoseev/pdf_oxide/blob/2dd74f4f578ed6c4fcc79bf9e6fea56384f05e8a/Cargo.toml)

> Against other Python PDF libraries over 40 real-world PDFs (pages/sec, higher is faster):
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

> 10,312 pages/s extracting text against PyMuPDF's 435 (about 24×) and pdf_oxide's 284 (about 36×), and 397,000 pages/s opening + parsing against pdf_oxide's 171,000 (about 2.3×).
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

> Best-of-3 per file, aggregated over the files every library handled; measured on an Apple M3 Pro with a wheel built from main just after 1.1.0
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

> return pdf_oxide.PdfDocument(path).to_plain_text_all()
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/benchmarks/bench.py)

</details>
