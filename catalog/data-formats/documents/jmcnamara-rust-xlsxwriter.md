# rust_xlsxwriter (xlsx writer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust port of Python's XlsxWriter that writes a 200,000-cell xlsx file in 135 ms, against 878 ms for XlsxWriter and 214 ms for the C port libxlsxwriter.

| | |
|---|---|
| **Beats** | Python XlsxWriter, the same author's original library, and its C port libxlsxwriter |
| **Claimed result** | README: 1.6x faster than C/libxlsxwriter and 6.5x faster than Python/XlsxWriter. Hyperfine, the same 4,000-row by 50-column program in each language (derived from page data); rust_xlsxwriter 135.2 ms, C libxlsxwriter 213.8 ms (1.58 times as long), Python XlsxWriter 878.2 ms (6.49 times as long). Earlier run on the previous zip backend: rust_xlsxwriter 240.8 ms, C 210.9 ms, Python 919.1 ms, with the zlib feature 152.6 ms. Constant memory mode: 0.0215 MB against 216.8 MB in standard mode at 1000000 cells. Zip compression level 3 instead of 6 saves the file in 0.71 of the time for a file 1.06 times as large |
| **Workload** | One worksheet of 4,000 rows x 50 columns alternating the string "Foo" and the number 12345, written and saved to an xlsx file by equivalent Rust, C and Python programs; whole-process wall time with hyperfine --warmup 3. |
| **Metric** | time (wall clock, whole process); memory |
| **Toolchain** | rust_xlsxwriter 0.99.1 (default features, zip 9.0 with its Rust deflate backend); rustc, C compiler, Python and library versions not stated |
| **Measured** | 2026-10-17 |
| **Last commit** | 2026-12-08 |
| **Platforms** | All Rust targets, including wasm32 (with the wasm feature) |
| **Install** | cargo add rust_xlsxwriter (add -F constant_memory for the row-by-row low-memory modes) |
| **Links** | [repository](https://github.com/jmcnamara/rust_xlsxwriter) · [documentation](https://docs.rs/rust_xlsxwriter) · [benchmark](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs) |

## Verdict

The author's hyperfine run of the same 4,000 x 50 cell program in each language bears out the README: 135.2 ms for rust_xlsxwriter against 878.2 ms for Python XlsxWriter (6.49x) and 213.8 ms for C libxlsxwriter (1.58x). The lead over C is recent: until October 2026 the default build was slower than C (240.8 ms against 210.9 ms) and only a zlib-linked build beat it; the gain came from faster deflate in the zip crate.

**Why tier B:** The README figures are the author's own hyperfine run with no CPU, OS or versions stated, but rapidxlsx's author independently timed rust_xlsxwriter against libxlsxwriter (via writexl) and Python XlsxWriter on a 100x larger workload, finding the same ordering (1.9x and 3.8x); that is a single run with unstated versions.

## Use it when

- Generating xlsx reports or exports from a Rust service or command-line tool
- Replacing a Python XlsxWriter or openpyxl export step that dominates a pipeline's run time
- Very large sheets written row by row, where constant_memory mode keeps memory at about 0.02 MB

## Skip it when

- You need to read or modify an existing workbook: it only writes new files (calamine reads, umya-spreadsheet edits)
- You call it cell by cell from Python through a thin binding: in ExcelBench's February 2026 run its own PyO3 binding wrote about a quarter as many cells per second as Python XlsxWriter

## How it is fast

It writes the worksheet XML directly with its own small XML writer instead of building a DOM, and stores cells in compact per-row structures; most of the remaining time is spent deflating the XML into the zip container, which since October 2026 uses the zip crate's faster pure-Rust deflate. An optional constant_memory mode flushes each row to a temporary file as soon as the next row starts, keeping memory flat.

## What it costs

- Standard mode keeps every cell in memory until save (about 217 MB for 1,000,000 cells)
- constant_memory and low_memory modes require writing in row order and use a temporary file per worksheet
- Write-only: no reading or round-tripping of existing files

## Problems with the evidence

- One small workload (200,000 cells, about 135 ms) timed as whole processes, so interpreter and process start-up are included; no hardware, OS or versions stated
- The 1.6x lead over C is new: before October 2026 the docs showed the default build 1.14x slower than libxlsxwriter, and 3.81x rather than 6.5x faster than Python
- The ExcelBench comparison measures a binding written by another project, not the Rust API, and predates the October 2026 zip changes
- Independent: the rapidxlsx README (November 2026, a competing parallel XLSX writer) timed 1,000,000 rows x 20 columns on a 32-core Xeon Gold 6526Y: rust_xlsxwriter's Workbook API took 17.06 s against 32.44 s for libxlsxwriter through R's writexl (1.9x) and 64.55 s for Python XlsxWriter in constant_memory mode (3.8x), one run each with no library versions stated (derived from page data).

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> - `rust_xlsxwriter` is 1.6x faster than C/libxlsxwriter. - `rust_xlsxwriter` is 6.5x faster than Python/XlsxWriter.
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/README.md)

> Benchmark 1: ./c_perf_test   Time (mean ± σ):     213.8 ms ±   6.9 ms    [User: 173.8 ms, System: 33.3 ms]
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs)

> Benchmark 2: ./rust_perf_test   Time (mean ± σ):     135.2 ms ±   5.5 ms    [User: 117.7 ms, System: 15.6 ms]
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs)

> Benchmark 3: python py_perf_test.py   Time (mean ± σ):     878.2 ms ±  24.8 ms    [User: 822.5 ms, System: 46.1 ms]
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs)

> Relative speed comparison         1.58 ±  0.08  ./c_perf_test         1.00          ./rust_perf_test         6.49 ±  0.32  python py_perf_test.py
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs)

> let col_max = 50;     let row_max = 4_000;
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs)

> | 1000000 | 216.8           | 0.0215          |
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs)

> | 3     | 1,441,286         | 1.06      | 0.71           |
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e31…](https://github.com/jmcnamara/rust_xlsxwriter/blob/3f11e68cb1176097fb3475e3183957c1c425efad/src/performance.rs)

> version = "0.99.1"
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/90e31daa3d52458c22ef88ef8…](https://github.com/jmcnamara/rust_xlsxwriter/blob/90e31daa3d52458c22ef88ef84c8f015438c01d1/Cargo.toml)

> Benchmark 1: ./rust_perf_test_with_zlib   Time (mean ± σ):     152.6 ms ±   3.5 ms
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d…](https://github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d703c45f7870042b/src/performance.rs)

> Benchmark 2: ./c_perf_test   Time (mean ± σ):     210.9 ms ±   4.2 ms
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d…](https://github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d703c45f7870042b/src/performance.rs)

> Benchmark 3: ./rust_perf_test   Time (mean ± σ):     240.8 ms ±   4.5 ms
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d…](https://github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d703c45f7870042b/src/performance.rs)

> Benchmark 4: python py_perf_test.py   Time (mean ± σ):     919.1 ms ±  17.0 ms
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d…](https://github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d703c45f7870042b/src/performance.rs)

> | `rust_xlsxwriter`             | 1.58                  | 1.14          | 1.00             |
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d…](https://github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d703c45f7870042b/src/performance.rs)

> | Python/XlsxWriter             | 6.02                  | 4.36          | 3.81             |
>
> — [github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d…](https://github.com/jmcnamara/rust_xlsxwriter/blob/477d4abeae98dd57857920a2d703c45f7870042b/src/performance.rs)

> | cell_values_100k_bulk_write | 99856 | cells | — | 319.83K | — | 238.32K | 138.89K | — | 255.74K | — | 137.63K | 556.55K |
>
> — [github.com/SynthGL/ExcelBench/blob/ac492f5564675e1e47269178b770e4ab…](https://github.com/SynthGL/ExcelBench/blob/ac492f5564675e1e47269178b770e4ab7675c796/results/perf/bulk_write_100k/perf/README.md)

> | rust_xlsxwriter (direct) | W | Local | Direct rust_xlsxwriter bindings |
>
> — [github.com/SynthGL/ExcelBench/blob/ac492f5564675e1e47269178b770e4ab…](https://github.com/SynthGL/ExcelBench/blob/ac492f5564675e1e47269178b770e4ab7675c796/README.md)

> *Generated: 2026-02-16T02:49:28.197836+00:00* *Profile: xlsx* *Platform: Darwin-arm64* *Python: 3.12.3*
>
> — [github.com/SynthGL/ExcelBench/blob/ac492f5564675e1e47269178b770e4ab…](https://github.com/SynthGL/ExcelBench/blob/ac492f5564675e1e47269178b770e4ab7675c796/results/perf/bulk_write_100k/perf/README.md)

> Measured on Intel Xeon Gold 6526Y (32 cores, 1,000,000 rows x 20 columns, 20,000,000 cells):
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/README.md)

> | `rust_xlsxwriter` | Rust (`Workbook::new`) | 17.06 s | ~58,600 rows/s | 116 MB |
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/README.md)

> | `writexl` (R) | libxlsxwriter C | 32.44 s | ~30,800 rows/s | 138 MB |
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/README.md)

> | `xlsxwriter` (Python) | Python (`constant_memory`) | 64.55 s | ~15,500 rows/s | 111 MB |
>
> — [github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d5…](https://github.com/aminfathullah/rapidxlsx/blob/78266edf6327c4d59a69eb5a7d58c9afe4a92cc2/README.md)

</details>
