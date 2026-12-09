# RasgaPDF (spatial PDF text and table extraction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0-or-later` · 🟢 active

> Rust PDF text/table extractor whose PyMuPDF speedup rests on an unexplained table and on timing PyMuPDF's table finder.

| | |
|---|---|
| **Beats** | PyMuPDF (fitz 1.28.2), pdfplumber, pypdf 6.21.4 and Apache Tika |
| **Claimed result** | README, single page: 7.7 ms (raw) / 8.5 ms (structured) vs PyMuPDF 28.0 ms, pdfplumber 410.0 ms; 50 pages: 95 ms vs 620 ms and 9,800 ms; parse-bench tables subset, mean: 8.73 ms vs PyMuPDF 64.55 ms (with find_tables) and pypdf 25.88 ms |
| **Workload** | Text and table extraction from PDFs; the report uses 100 synthetic LaTeX table PDFs from piushorn/pdf-parse-bench |
| **Metric** | latency per page or per document |
| **Hardware** | Intel Core i7-1365U (10 cores / 12 threads) |
| **Measured** | 2026-10-31 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Any; bindings for Python, Node.js, Go and C# |
| **Install** | cargo add rasgapdf (pip install rasgapdf) |
| **Links** | [repository](https://github.com/MartinsMessias/rasgapdf) · [documentation](https://docs.rs/rasgapdf) · [benchmark](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/README.md) |

## Verdict

The README's headline table (7.7 ms against 28.0 ms for PyMuPDF per page, 95 ms against 9,800 ms for pdfplumber on 50 pages) has no harness, version or method, and its own FAQ quotes different ratios ('up to 50x' and '4x'). The repository's only timing harness times PyMuPDF's get_text plus find_tables against RasgaPDF with table detection, per document, on synthetic LaTeX PDFs (8.73 against 64.55 ms mean), and its summary calls the result matching PyMuPDF. Faster than pure-Python extractors is plausible; the PyMuPDF factor depends on including its slow table finder.

**Why tier D:** First-party round numbers without a method for the headline table; the reproducible report covers one synthetic dataset and an asymmetric PyMuPDF configuration.

## Use it when

- You need bounding boxes for every text span from Python or other languages and accept AGPL

## Skip it when

- You need a fast plain-text extractor with a long track record (PyMuPDF get_text without find_tables)
- AGPL is not acceptable without a commercial licence

## How it is fast

Native Rust parsing of PDF content streams into positioned spans, with table detection by column projection, instead of Python-level extraction.

## What it costs

- AGPL-3.0 licence

## Problems with the evidence

- Headline table has no method, versions or harness
- Report times PyMuPDF with find_tables against pypdf without it
- Report latencies are per document of synthetic LaTeX PDFs
- The README's own ratios (50x, 4x) disagree with its table

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Measured on Intel Core i7-1365U (10 Cores / 12 Threads, AVX2):
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/README.md)

> | **⚡ RasgaPDF (Raw X/Y)** | **Rust (Native)** | **7.7 ms** | **95 ms** | **~14 MB** | **Flat Raw Coordinates** |
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/README.md)

> | **🚀 RasgaPDF (Structured)**| **Rust (Native)** | **8.5 ms** | **142 ms** | **~18 MB** | **Spatial Blocks & Tables** |
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/README.md)

> | PyMuPDF (`fitz`) | C / Python | 28.0 ms | 620 ms | ~45 MB | Text / Pixmap |
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/README.md)

> | `pdfplumber` | Python | 410.0 ms | 9,800 ms | ~140 MB | Python dicts |
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/README.md)

> up to 50x faster than `pdfplumber` and 4x faster than `PyMuPDF`
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/README.md)

> **Date:** 2026-10-31 12:25:18
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/benchmarks/reports/PARSE_BENCH_REPORT.md)

> | **Mean Latency** | **8.73 ms** | 64.55 ms | 25.88 ms |
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/benchmarks/reports/PARSE_BENCH_REPORT.md)

> RasgaPDF is **~3.0x faster** than pure Python (`pypdf`) and matches/exceeds C-based `PyMuPDF` with full table matrix reconstruction included.
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/benchmarks/reports/PARSE_BENCH_REPORT.md)

> tabs = page.find_tables()
>
> — [github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231f…](https://github.com/MartinsMessias/rasgapdf/blob/a7701beaa1a19e5973a74cc231ff5a45fcd3987d/benchmarks/run_parse_bench.py)

</details>
