# pdfsink-rs (pdfplumber-style PDF extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust take on pdfplumber's API; 9.6x faster than pdfplumber 0.11.8 across its 13-PDF corpus (8x to 42x per file), short of the advertised 10-50x.

| | |
|---|---|
| **Beats** | pdfplumber 0.11.8 (Python, on pdfminer.six) |
| **Claimed result** | pdfsink-rs vs pdfplumber: US Budget FY2025 (188 pages) 775 ms vs 11.1 s (14x); NIST SP 800-53 (492 pages) 4.07 s vs 33.9 s (8x); IRS W-9 31 ms vs 509 ms (17x); UN Charter 130 ms vs 1.95 s (15x); Census Table 4.0 ms vs 40 ms (10x); EPA Guide 8 ms vs 335 ms (42x); total for 13 PDFs 5.0 s vs 48.4 s (9.6x). Claimed without a table: text extraction ~34x, table extraction ~253x. Accuracy: 99.7% text similarity to pdfplumber. |
| **Workload** | Open each PDF, extract all text, words on the first pages, characters on page 1, and tables on every page, for 13 government PDFs (budget, NIST standard, tax form, UN Charter and others) |
| **Metric** | time per document |
| **Toolchain** | pdfplumber 0.11.8; pdfsink-rs 0.2.3 built with cargo run --release; Python and rustc versions not stated |
| **Measured** | 2026-04 |
| **Last commit** | 2026-10-12 |
| **Platforms** | Any Rust target (library and CLI) |
| **Install** | cargo add pdfsink-rs |
| **Links** | [repository](https://github.com/clark-labs-inc/pdfsink-rs) · [documentation](https://docs.rs/pdfsink-rs) · [benchmark](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md) |

## Verdict

Its own table does not support the '~10–50x faster' headline: across the 13-PDF corpus pdfsink-rs took 5.0 s against 48.4 s, 9.6x, and the largest document (NIST SP 800-53, 492 pages) was 8x. Per-document speedups run from 8x to 42x. The '~34x' text and '~253x' table extraction figures have no published breakdown, and only 6 of the 13 PDFs are listed.

**Why tier C:** First-party. The Rust and Python benchmark scripts are in the repository, but the PDF corpus is not, and no hardware, OS, Python or rustc version is stated.

## Use it when

- Moving a pdfplumber pipeline (words, tables, crop and within_bbox) into Rust or speeding up bulk extraction without a Python runtime

## Skip it when

- You need pdfplumber's exact output: similarity was 99.7%, not identical, and table detection was matched only on simple PDFs
- You are choosing a PDF text extractor on speed alone: pdfplumber is pure Python, so beating it says nothing about speed relative to pdfium, MuPDF or Poppler

## How it is fast

It reimplements pdfplumber's character, word, line and table model in compiled Rust on top of the lopdf object parser and the pdf-extract content-stream decoder, avoiding pdfminer.six's pure-Python layout analysis.

## What it costs

- A young crate (first release April 2026) with a conceptual, not exact, pdfplumber API

## Problems with the evidence

- The headline '~10–50x' is above the corpus total (9.6x) and the largest file (8x)
- The corpus PDFs are not in the repository, and 7 of the 13 are not listed in the table
- No hardware, OS or interpreter details; the table dates from version 0.2.3 in April 2026; the current release is 0.2.20

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> a drop-in conceptual replacement for Python's [pdfplumber](https://github.com/jsvine/pdfplumber) that runs **~10–50x faster** with zero Python runtime.
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md)

> Tested against pdfplumber 0.11.8 on real-world government PDFs.
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md)

> | US Budget FY2025 | 188 | 2.4 MB | 775 ms | 11.1 s | **14x** | | NIST SP 800-53 | 492 | 6.1 MB | 4.07 s | 33.9 s | **8x** | | IRS W-9 | 6 | 138 KB | 31 ms | 509 ms | **17x** | | UN Charter | 54 | 3.0 MB | 130 ms | 1.95 s | **15x** | | Census Table | 1 | 58 KB | 4.0 ms | 40 ms | **10x** | | EPA Guide | 10 | — | 8 ms | 335 ms | **42x** | | **Total (13 PDFs)** | | | **5.0 s** | **48.4 s** | **9.6x**…
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md)

> Text extraction is **~34x faster**. Table extraction is **~253x faster**.
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md)

> | Text similarity vs pdfplumber | **99.7%** |
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md)

> | Table detection (simple PDFs) | **1:1 match** |
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md)

> It builds on `lopdf` (PDF object parser) and `pdf-extract` (content stream decoder) — both pure Rust.
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/README.md)

> PDF_DIR = os.path.join(os.path.dirname(__file__), "pdfs")
>
> — [github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35…](https://github.com/clark-labs-inc/pdfsink-rs/blob/5a57d5adc0c814816501f6c35e9073bc75323e00/bench/bench_pdfplumber.py)

</details>
