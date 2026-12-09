# pdfboss (PDF text extraction and rendering in Rust, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Rust PDF engine for Python: 24x PyMuPDF's text-extraction rate, but using every core against single-threaded rivals; about 7x per core.

| | |
|---|---|
| **Beats** | PyMuPDF (MuPDF, C) for Python text extraction; pypdf, pdfplumber and pdfminer.six and the Rust-backed pdf_oxide also timed |
| **Claimed result** | 40 real-world PDFs: text extraction 10,312 pages/s vs PyMuPDF 435 (about 24×) and pdf_oxide 284 (about 36×); open + parse 397,000 vs pdf_oxide 171,000 pages/s (about 2.3×). Before page-parallel extraction the gap over the sequential libraries was 7× |
| **Workload** | benchmarks/bench.py: open + page count, and extracting the text of every page, best of 3 per file over the files every library handled |
| **Metric** | pages per second |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS |
| **Toolchain** | pdfboss wheel built from main just after 1.1.0 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Python wheels; Rust crates; WebAssembly |
| **Install** | pip install pdfboss |
| **Links** | [repository](https://github.com/4thel00z/pdfboss) · [documentation](https://pdfboss.dev/docs/) · [benchmark](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md) |

## Verdict

pdfboss extracted text at 10,312 pages/s against PyMuPDF's 435 (about 24x), but its extract_text() spreads pages across all cores while the other libraries were timed sequentially; the README says the gap was 7x before that parallelism landed. It is still clearly faster per core, but the 24x headline is a multi-core vs single-core comparison, and the 2.3x open-and-parse win reflects lazy page-tree loading.

**Why tier C:** First-party; the benchmark scripts and raw results are in the repository and the machine is stated (Apple M3 Pro), but no Python or library versions are given for the headline table.

## Use it when

- Bulk text or Markdown extraction from many PDFs in Python
- Pipelines that want PDF parsing without a C dependency

## Skip it when

- You need complete rendering of every PDF: the README lists painting limitations
- Comparing per-core throughput with an already parallel PyMuPDF pipeline

## How it is fast

Pure-Rust PDF parsing with lazy page-tree loading, and text extraction that fans pages out across cores in one call.

## What it costs

- Newer engine with known rendering gaps

## Problems with the evidence

- Headline compares pdfboss on all cores with sequential runs of the other libraries
- First-party; versions of the competing libraries not given in the README

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Against other Python PDF libraries over 40 real-world PDFs (pages/sec, higher is faster):
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

> 10,312 pages/s extracting text against PyMuPDF's 435 (about 24×) and pdf_oxide's 284 (about 36×), and 397,000 pages/s opening + parsing against pdf_oxide's 171,000 (about 2.3×).
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

> Best-of-3 per file, aggregated over the files every library handled; measured on an Apple M3 Pro with a wheel built from main just after 1.1.0
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

> Since 0.9.0, `doc.extract_text()` spreads pages across cores, which widened the gap over the sequential libraries from the 7× measured before that landed;
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

> Opening is close to free, so the ratio says more about what the others do eagerly than about pdfboss.
>
> — [github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794…](https://github.com/4thel00z/pdfboss/blob/637fe8d27b8ff02be4fa4418c5c3dd0794b12852/README.md)

</details>
