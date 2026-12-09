# rapidxlsx (parallel XLSX writer for R and Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (rayon, flate2) with R (.Call) and Python (PyO3) bindings` · `MIT` · 🟢 active

> A multi-threaded Rust XLSX writer that wrote 1M x 20 cells in 0.47 s against writexl's 32.44 s on 32 cores, with a 50% larger file from its level-1 compression.

| | |
|---|---|
| **Beats** | writexl (libxlsxwriter C) in R; XlsxWriter and openpyxl in Python |
| **Claimed result** | Intel Xeon Gold 6526Y (32 cores), 1,000,000 rows x 20 columns: rapidxlsx (R) 0.47 s, 209 MB; writexl (R) 32.44 s, 138 MB; rapidxlsx (Python) 0.73 s; xlsxwriter (Python) 64.55 s; openpyxl 111.58 s; rust_xlsxwriter 17.06 s |
| **Workload** | Writing a synthetic data frame of 1,000,000 rows x 20 columns (17 numeric sequences, an integer id, a logical and a 4-level string column) to one XLSX sheet |
| **Metric** | wall time of a single run, and output file size |
| **Hardware** | Intel Xeon Gold 6526Y, 32 cores |
| **Toolchain** | rapidxlsx 0.1.0 (default compression_level = 1); R, Python and rustc versions not stated |
| **Last commit** | 2026-11-03 |
| **Platforms** | R (CRAN) and Python >= 3.8 (PyPI) |
| **Install** | install.packages("rapidxlsx") |
| **Links** | [repository](https://github.com/aminfathullah/rapidxlsx) · [documentation](https://cran.r-project.org/package=rapidxlsx) · [benchmark](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/README.md) |

## Verdict

The table shows 0.47 s for rapidxlsx against 32.44 s for writexl on 1M x 20 cells, about 69x (derived from page data), but it is one proc.time() run on a 32-core Xeon with the work spread across all cores, and rapidxlsx deflates at level 1 by default: its file was 209 MB against writexl's 138 MB. The comparison trades file size and core count for speed rather than matching like for like.

**Why tier C:** First-party; the benchmark scripts are in the repository and the CPU is named, but each tool is timed once, no R, Python or Rust versions are given, and compression settings differ between tools.

## Use it when

- Dumping large data frames to XLSX on a many-core machine where write time matters more than file size

## Skip it when

- File size matters: the default output was 209 MB vs 138 MB for writexl
- Laptops or CI runners with few cores, where the parallel advantage shrinks
- You need formatting, formulas or multiple styled sheets

## How it is fast

Rows are formatted to OpenXML in parallel chunks with rayon, and each chunk is deflated independently at a low compression level before being stitched into the ZIP container; writexl formats and compresses on one thread at zlib's normal level.

## What it costs

- Larger files at the default compression level
- A narrow writer: data frames to sheets only

## Problems with the evidence

- One timed run per tool, on a 32-core server
- Different compression levels between rapidxlsx and the baselines
- Synthetic, highly regular columns

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Measured on Intel Xeon Gold 6526Y (32 cores, 1,000,000 rows x 20 columns, 20,000,000 cells):
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/README.md)

> | **`rapidxlsx` (R)** | **Rust + Rayon + Sync Deflate** | **0.47 s** | **~2,100,000 rows/s** | 209 MB | | **`rapidxlsx` (Python)** | **Rust + Rayon + Sync Deflate** | **0.73 s** | **~1,370,000 rows/s** | 138 MB | | `rust_xlsxwriter` | Rust (`Workbook::new`) | 17.06 s | ~58,600 rows/s | 116 MB | | `writexl` (R) | libxlsxwriter C | 32.44 s | ~30,800 rows/s | 138 MB | | `xlsxwriter` (Python) | Python…
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/README.md)

> write_xlsx <- function(data, path, sheet_name = "Sheet1", compression_level = 1L) {
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/r/R/rapidxlsx.R)

> t_wxl_start <- proc.time()     writexl::write_xlsx(df, out_wxl)
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/benchmarks/benchmark_r.R)

</details>
