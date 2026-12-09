# sas7bdat-parser-rs (Rust SAS7BDAT reader, with the fastsas R package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core with an R package (fastsas), a Polars plugin and a CLI` · `MIT` · 🟢 active

> A Rust SAS7BDAT reader whose R package reads large public SAS files 5-11x faster than haven at similar memory, with the core 4-7x faster than ReadStat on one thread.

| | |
|---|---|
| **Beats** | haven 2.5.5 in R and the ReadStat C library it wraps (plus pyreadstat, pandas and polars-readstat as peers) |
| **Claimed result** | Median read seconds, AMD Ryzen 5 3600: AHS national (2.15 GB) fastsas 4.710 vs haven 53.239, core 1.174, core one thread 4.549, ReadStat C 32.486; MEPS fastsas 0.610 vs haven 4.979; AHS person fastsas 0.583 vs haven 2.705; 'fastsas is 5 to 11 times faster than haven'; peak footprint AHS national fastsas 2516 MB vs haven 2360 MB |
| **Workload** | Reading whole SAS7BDAT files (American Housing Survey 2013 and MEPS 2021 public-use files, 70,044 x 4,041 down to 148,342 x 82) into each reader's in-memory table |
| **Metric** | median read time in-process (10 repetitions, 95% bootstrap intervals) and peak physical memory |
| **Hardware** | AMD Ryzen 5 3600 (6 cores / 12 threads), 16 GB |
| **OS** | Linux 7.2 |
| **Toolchain** | Rust 1.99.1, release profile thin LTO, codegen-units = 8; R 4.6.1, haven 2.5.5, ReadStat 1.1.9 |
| **Measured** | 2026-11-16 |
| **Last commit** | 2026-12-08 |
| **Platforms** | R via r-universe (not on CRAN); Python Polars plugin; command line |
| **Install** | install.packages("fastsas", repos = c("https://tkragholm.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/tkragholm/sas7bdat-parser-rs) · [documentation](https://tkragholm.r-universe.dev/fastsas) · [benchmark](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md) |

## Verdict

On four public US federal SAS files (26 MB to 2.15 GB), with ten interleaved repetitions and results cross-checked, the R package fastsas read 5-11x faster than haven (4.710 s vs 53.239 s on the 2.15 GB AHS national file) with similar peak memory (2.5 GB vs 2.4 GB), and the Rust core beat the ReadStat C library 4-7x even on one thread. The R-side win is smaller than the core's because building the tibble costs most of fastsas's time.

**Why tier A:** First-party, but the harness, file download with SHA-256 checks and raw records are published, with CPU, OS, R, Rust and every reader's version stated; readers are interleaved and outputs compared against each other.

## Use it when

- Reading large SAS register or survey extracts into R
- Converting SAS7BDAT to CSV or Parquet in bulk

## Skip it when

- You need SPSS or Stata formats too (haven covers them; this reads SAS7BDAT only)
- Installs restricted to CRAN

## How it is fast

The file is memory-mapped and its pages are decoded in parallel straight into columns, with a faster single-threaded decoder than ReadStat's; fastsas then builds haven-compatible tibbles from those columns.

## What it costs

- Not on CRAN; r-universe binaries or a Rust toolchain needed
- Date and time columns were left out of the cross-reader correctness comparison

## Problems with the evidence

- First-party benchmark, though on public files with a published method
- Multi-threaded readers against single-threaded haven; the one-thread core numbers isolate the decoder

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Run of 16 November 2026 at commit `440d8d5`: AMD Ryzen 5 3600, 6 cores and 12 threads, 16 GB, Linux 7.2; ReadStat 1.1.9, polars-readstat 0.25.0, pyreadstat 1.3.7, pandas 3.1.1, Polars 2.1.0, haven 2.5.5, R 4.6.1, Rust 1.99.1.
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> | `sas7bdat` core | **1.174** | **0.501** | **0.122** | **0.035** | | `sas7bdat` core, one thread | 4.549 | 2.040 | 0.287 | 0.187 |
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> | `fastsas` (R) | 4.710 | 2.357 | 0.610 | 0.583 | | ReadStat C library | 32.486 | 12.374 | 1.626 | 0.686 |
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> | haven (R) | 53.239 | 25.663 | 4.979 | 2.705 |
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> | `fastsas` (R) | 2516 | 1512 | 555 | 181 |
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> | haven (R) | 2360 | 1306 | 429 | 188 |
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> On one thread the core is 4 to 7 times faster than the ReadStat C library.
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> `fastsas` is 5 to 11 times faster than haven, and on the national file peaks at 2.5 GB against 2.4 GB for haven.
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> | `ahs2013n` | American Housing Survey 2013, national | 2.15 GB | 70,044 × 4,041 |
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/benchmarks/README.md)

> [profile.release] lto = "thin" codegen-units = 8 opt-level = 3
>
> — [github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c0671…](https://github.com/tkragholm/sas7bdat-parser-rs/blob/2065de1b5808e79f8c06719a8238292644cb65ad/Cargo.toml)

</details>
