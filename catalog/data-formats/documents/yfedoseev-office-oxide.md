# office_oxide (Office document text extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Text extraction for DOCX, XLSX, PPTX, DOC, XLS and PPT; 5x to 10x faster than the Python libraries, but not the fastest: calamine reads XLSX quicker.

| | |
|---|---|
| **Beats** | python-docx 1.2.0, openpyxl 3.1.5, python-pptx 1.0.2 and xlrd 2.0.2; the calamine 0.37 and docx-rs 0.4.22 crates, catdoc 0.95 and antiword alongside |
| **Claimed result** | Mean time per file (open, parse and extract all text), one thread: .docx 1.7 ms vs 5.0 ms (docx-rs) and 9.5 ms (python-docx); .xlsx 6.2 ms vs 4.2 ms (calamine crate), 8.7 ms (python-calamine) and 60.7 ms (openpyxl); .pptx 2.6 ms vs 13.4 ms (python-pptx); .doc 4.1 ms vs 5.6 ms (catdoc and antiword, process start included); .xls 5.1 ms vs 9.0 ms (calamine) and 26.9 ms (xlrd); .ppt 6.7 ms vs 80.2 ms (catppt). Against the Python libraries that is 5.2x to 9.8x (derived from page data); README: "5–10× faster than python-docx, openpyxl, python-pptx, and xlrd". |
| **Workload** | Text extraction from 10,386 files of the project's test collection (3,519 .docx, 3,367 .xlsx, 1,123 .pptx, 780 .doc, 1,180 .xls, 417 .ppt), one file at a time, failures included in the means, warm disk cache. |
| **Metric** | time |
| **Hardware** | Intel Core i5-10210U (laptop, 8 threads), 14 GiB RAM |
| **OS** | Linux 6.6 x86_64 |
| **Toolchain** | rustc 1.98 stable with lto = true and opt-level 3; Python 3.12; Rust figures are the median of three runs, Python and command-line figures one run |
| **Measured** | 2026-10-29 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Rust, with Python, Go, Node.js, C#/.NET and WASM bindings and a C FFI |
| **Install** | cargo add office_oxide (or pip install office-oxide) |
| **Links** | [repository](https://github.com/yfedoseev/office_oxide) · [documentation](https://docs.rs/office_oxide) · [benchmark](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md) |

## Verdict

The README's narrower claim holds in its own run: mean time per file was 5.2x to 9.8x lower than python-docx, openpyxl, python-pptx and xlrd (derived from page data). The crates.io tagline, "the fastest Office document processing library", does not: the calamine crate read XLSX faster (4.2 vs 6.2 ms, though doing less work), Apache POI and Tika were left out by choice, and the 10,386-file collection is not published.

**Why tier B:** Independent reruns by competitors. pptxboss's author timed office-oxide against python-pptx on 631 public .pptx files and found it about 6.5x faster, in line with the README's 5.2x, and extend-hq's DOCX benchmark found it faster than docx-rs on 1,000 files; the README's own 10,386-file collection is still unpublished.

## Use it when

- Bulk text extraction from mixed Office files, especially .docx, .pptx and legacy .ppt, where it led every library it was measured against
- Replacing python-docx, python-pptx, openpyxl or xlrd for read-only extraction, at 5x to 10x less time per file
- You need one library for all six formats, with a permissive licence instead of GPL catdoc or antiword

## Skip it when

- You only read spreadsheet cell values: the calamine crate was faster on .xlsx
- You need full-fidelity editing or layout, or already run Apache POI or Tika on a JVM, which were not measured

## How it is fast

Each format has a native Rust reader: OOXML parts are parsed with quick-xml straight out of the ZIP archive, and the legacy .doc, .xls and .ppt binaries are read from their CFB containers, with numbers parsed by SIMD routines (atoi_simd, fast-float2). The Python libraries it is compared with build a Python object for every paragraph, cell or shape, which is likely much of the gap.

## What it costs

- Young project (0.1.x) with a broad API across six formats and many language bindings
- Opened fewer legacy .doc and .ppt files than catdoc and catppt in this collection

## Problems with the evidence

- The 10,386-file collection behind the current tables is not published; the April 2026 run used a different 6,062-file collection from public test suites and older versions
- calamine and python-calamine read cell values while office_oxide also extracts comments and chart text, which the page says makes the .xlsx means not like-for-like
- Python and command-line figures are single runs, and the command-line tools pay process start-up on every file
- "Pass" only means no error was returned, not that the extracted text was checked
- Apache POI and Apache Tika are excluded, so "fastest" covers only native and Python libraries
- Two competing parser projects reran it in 2026: pptxboss's author, calling each engine from Python on an Apple M3 Pro over 631 public test-suite decks, measured office-oxide 0.1.10 at 3,163 files/s against 488 for python-pptx 1.0.2, about 6.5x, but 2.5x behind pptxboss on one thread (both derived from page data); extend-hq's duke-pages benchmark on 1,000 DOCX files (shared machine) put office_oxide 0.1.15 at a 0.750 ms median parse against 1.193 ms for docx-rs 0.4.22 and 0.673 ms for duke-pages.

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-10</summary>

> Benchmarked on **10,386 files** (the project's local test collection: 3,519 .docx, 3,367 .xlsx, 1,123 .pptx, 780 .doc, 1,180 .xls, 417 .ppt), run on 2026-10-29. Single-thread, release build with LTO, 30 s timeout per file for the Python and command-line tools, warm disk cache.
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> The figures for the Rust libraries (office_oxide, calamine, docx-rs) are the **median of three consecutive runs**; those of the Python libraries and the command-line tools are **one run** each (see Methodology).
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | **office_oxide** | **Rust** | **1.7ms** | **98.7%** | **MIT** | | docx-rs (crate) | Rust | 5.0ms | 98.0% | MIT | | python-docx | Python | 9.5ms | 95.7% | MIT |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | calamine (crate) | Rust | 4.2ms | 98.2% | MIT | | **office_oxide** | **Rust** | **6.2ms** | **98.6%** | **MIT** | | python-calamine | Rust (Python) | 8.7ms | 97.8% | MIT | | openpyxl | Python | 60.7ms | 96.0% | MIT |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> overhead. Both are run to read the cell values of every sheet, while office_oxide also extracts the text of comments, charts and the like, so the means are not like-for-like.
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | **office_oxide** | **Rust** | **2.6ms** | **98.1%** | **MIT** | | python-pptx | Python | 13.4ms | 90.0% | MIT |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | **office_oxide** | **Rust** | **4.1ms** | **90.0%** | **MIT** | | catdoc | C | 5.6ms | 95.5% | GPL-2.0 | | antiword | C | 5.6ms | 79.5% | GPL-2.0 |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | **office_oxide** | **Rust** | **5.1ms** | **95.3%** | **MIT** | | calamine (crate) | Rust | 9.0ms | 93.0% | MIT | | xlrd | Python | 26.9ms | 92.5% | BSD-3 |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | **office_oxide** | **Rust** | **6.7ms** | **92.3%** | **MIT** | | catppt (catdoc) | C | 80.2ms | 99.8% | GPL-2.0 |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> - **Measured**: open + parse + full text extraction, per file. Means are   total time over all files of the format (failures included). Per-file   times are not kept, so there is no p99 column.
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | CPU | Intel Core i5-10210U @ 1.60 GHz (8 threads) | | Memory | 14 GiB | | Kernel | Linux 6.6 x86_64 | | Rust toolchain | stable 1.98 with LTO (`lto = true`, `opt-level = 3`) | | Python | 3.12 |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | python-docx | 1.2.0 | | openpyxl | 3.1.5 | | python-pptx | 1.0.2 | | python-calamine | 0.9.0 | | xlrd | 2.0.2 |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | catdoc | `catdoc` 0.95 | provides `catdoc`, `xls2csv`, `catppt` |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | calamine | 0.37.0 |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> | docx-rs | 0.4.22 |
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/BENCHMARKS.md)

> 5–10× faster than python-docx, openpyxl, python-pptx, and xlrd; faster than python-calamine on XLSX.
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/README.md)

> > **Scope of "fastest".** Benchmarks compare Office Oxide against other > native / embeddable libraries (no JVM runtime required): python-docx, > openpyxl, python-pptx, python-calamine, xlrd, markitdown, catdoc, > antiword, xls2csv, calamine (Rust), dotext, docx-rs. Apache POI and > Apache Tika are out of scope for this comparison because they require > a JVM and are targeted at a different deploy…
>
> — [github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d0693…](https://github.com/yfedoseev/office_oxide/blob/5f4ce46a4e66ea5159b0728d06936de287d507c6/README.md)

> The fastest Office document processing library
>
> — [crates.io/api/v1/crates/office_oxide](https://crates.io/api/v1/crates/office_oxide)

> Text extraction from Python over the 737 `.pptx` files of the LibreOffice, Apache POI, python-pptx, pandoc and Open XML SDK test suites, best of 3 per file after a warm-up pass, aggregated over the 631 files every engine handled, Apple M3 Pro.
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> | office-oxide | 3,163 | 6,867 |
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> | python-pptx | 488 | 1,060 |
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> | pptxboss, one thread (`threads=1`) | 7,942 | 17,243 |
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/README.md)

> 0.1.10
>
> — [github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c…](https://github.com/4thel00z/pptxboss/blob/c22230cbcb8ca57cd7b1b1534199d239c939d4d0/benchmarks/results.json)

> Comparison versions: docx-rs **0.4.22**, office_oxide **0.1.15**, undoc **0.27.1**.
>
> — [github.com/extend-hq/rust-office/blob/197241b4a3305e5f122c47853a765…](https://github.com/extend-hq/rust-office/blob/197241b4a3305e5f122c47853a76515b57d4fdcc/docs/docx-benchmarks.md)

> | docx-rs | 999/1,000 | 1.193 ms | 9.499 ms | 99.740% | 99.747% |
>
> — [github.com/extend-hq/rust-office/blob/197241b4a3305e5f122c47853a765…](https://github.com/extend-hq/rust-office/blob/197241b4a3305e5f122c47853a76515b57d4fdcc/docs/docx-benchmarks.md)

> | office_oxide | 1,000/1,000 | 0.750 ms | 5.380 ms | 99.917% | 99.926% |
>
> — [github.com/extend-hq/rust-office/blob/197241b4a3305e5f122c47853a765…](https://github.com/extend-hq/rust-office/blob/197241b4a3305e5f122c47853a76515b57d4fdcc/docs/docx-benchmarks.md)

</details>
