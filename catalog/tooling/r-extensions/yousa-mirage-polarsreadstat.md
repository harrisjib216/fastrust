# polarsreadstat (SAS, Stata and SPSS files into Polars DataFrames for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (extendr, polars-readstat-rs) with R wrappers` · `MIT` · 🟢 active

> Reads SAS, Stata and SPSS files into Polars DataFrames 12-61x faster than haven, though only 1.1-3.9x faster once converted to an R data frame.

| | |
|---|---|
| **Beats** | haven 2.6.0 (read_dta, read_sas, read_sav, read_xpt), the tidyverse reader built on the ReadStat C library |
| **Claimed result** | Median read time, haven vs polarsreadstat (vs polarsreadstat + as.data.frame()): mixed.dta 2.82 s vs 0.08 s, 35× (1.94 s); mixed.sas7bdat 2.69 vs 0.04, 61× (1.45 s); mixed.zsav 3.11 vs 0.19, 16× (2.05 s); strings.dta 1.46 vs 0.11, 13× (1.30 s); wide.sav 2.41 vs 0.21, 12× (0.92 s); 12 to 61 times faster into a DataFrame; 1 thread mixed.zsav 0.902 s |
| **Workload** | Reading whole SAS7BDAT, XPT, DTA, SAV and ZSAV files written by haven: 2M x 18 mixed survey data, 1M x 4 long strings, and 20,000 x 2,000 wide tables |
| **Metric** | median wall time (bench::mark, 3-10 iterations) |
| **Hardware** | Apple M5, 10 logical cores |
| **OS** | macOS Golden Gate 27.2.1 |
| **Toolchain** | R 4.6.2, polarsreadstat 0.2.0, polars 2.1.0, haven 2.6.0; release profile opt-level 3, lto = true, codegen-units = 1 |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-06 |
| **Platforms** | R via r-universe (source builds need a Rust toolchain) |
| **Install** | install.packages("polarsreadstat", repos = c("https://yousa-mirage.r-universe.dev", "https://cloud.r-project.org")) |
| **Links** | [repository](https://github.com/Yousa-Mirage/PolarsReadStat) · [documentation](https://yousa-mirage.r-universe.dev/polarsreadstat) · [benchmark](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/README.md) |

## Verdict

On 11 synthetic files of 169-558 MB the package reads into a Polars DataFrame 12-61x faster than haven (e.g. 2.69 s vs 0.04 s for a 260 MB sas7bdat), and is still 3-15x faster on one thread. The gap narrows sharply if an R data frame is needed: as.data.frame() brings the total to 0.57-2.05 s, about 1.1-3.9x faster than haven (derived from page data).

**Why tier A:** First-party, but the bench.R script and the raw results.csv and session.csv are in the repository, with the CPU, OS, R and package versions, the run date and the release profile (LTO, codegen-units = 1) stated.

## Use it when

- Large SAS, Stata or SPSS files feeding a Polars pipeline in R
- Reading a few columns out of very wide files

## Skip it when

- You need a base data.frame or tibble at the end: creating R strings dominates and the win falls to about 1.1-1.5x on string-heavy or mixed files
- Writing these formats, which haven does and this package does not

## How it is fast

The files are decoded by polars-readstat-rs, a Rust reimplementation of the ReadStat formats that reads in parallel straight into Arrow-backed Polars columns; haven decodes through the C ReadStat library on one thread into R vectors. Column selection is pushed into the reader.

## What it costs

- Adds the polars R package as a dependency
- Built on a patched copy of polars-readstat-rs, a younger reader than ReadStat

## Problems with the evidence

- Synthetic files written by haven, timed on a single Apple M5 laptop
- Most of the headline ratio comes from staying in Polars; the R data frame conversion costs more than the read itself

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Median time in seconds to read whole files written by `haven`, on Apple M5, with R version 4.6.2 (2026-10-29), `polarsreadstat` 0.2.0, `polars` 2.1.0 and `haven` 2.6.0:
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/README.md)

> | mixed.dta | 179 | 2,000,000 × 18 | 2.82 | 0.08 | 35× | 1.94 | | mixed.sas7bdat | 260 | 2,000,000 × 18 | 2.69 | 0.04 | 61× | 1.45 |
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/README.md)

> | mixed.zsav | 169 | 2,000,000 × 18 | 3.11 | 0.19 | 16× | 2.05 | | strings.dta | 549 | 1,000,000 × 4 | 1.46 | 0.11 | 13× | 1.30 |
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/README.md)

> | wide.sav | 333 | 20,000 × 2,000 | 2.41 | 0.21 | 12× | 0.92 |
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/README.md)

> `polarsreadstat` is 12 to 61 times faster than `haven` at reading a file into a DataFrame, and 3 to 31 times faster at reading 3 of its columns. Converting the DataFrame to an R data frame is done by Polars and dominated by creating R strings; numeric data converts almost for free.
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/README.md)

> `polarsreadstat + as.data.frame()` = as.data.frame(read_readstat(path))
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/bench/bench.R)

> "mixed","zsav",2000000,18,169,"1 thread","polarsreadstat",0.902
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/bench/results.csv)

> "date","2026-12-06" "cpu","Apple M5" "logical_cores","10" "os","macOS Golden Gate 27.2.1"
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/bench/session.csv)

> [profile.release] opt-level = 3 strip = true lto = true panic = "unwind" codegen-units = 1
>
> — [github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea…](https://github.com/Yousa-Mirage/PolarsReadStat/blob/89a26656c02a1ef541c4fea7c29468c98e6c4273/src/rust/Cargo.toml)

</details>
