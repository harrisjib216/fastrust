# qsv (CSV data-wrangling toolkit, xsv fork)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Large xsv fork for querying, validating and transforming CSV; its only published comparison, with xsv in 2021, was mixed: 1.1x to 1.5x faster on most commands, slower on stats.

| | |
|---|---|
| **Beats** | xsv 0.13.0, the tool qsv was forked from (the only other tool in qsv's published benchmarks); no published numbers against csvkit, Miller or coreutils/awk |
| **Claimed result** | 1M-row, 41-column, 512 mb sample of NYC 311 data, qsv 0.20.0 vs xsv 0.13.0, seconds: count 0.09 vs 0.10; select 0.13 vs 0.20; search 0.13 vs 0.19; frequency 2.09 vs 3.21; join 0.89 vs 1.32; sort 2.23 vs 2.15; stats 2.70 vs 1.45; stats_index 2.73 vs 0.24. That is about 1.1x to 1.5x faster on the first five and 0.5x and 0.09x on the stats rows (derived from page data). |
| **Workload** | Single commands (count, select, search, frequency, join, sort, stats, with and without an index) over a 1-million-row, 41-column, 512 MB sample of New York City 311 service requests |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 4800H host, 32 GB RAM, 1 TB SSD; VirtualBox 6.1 guest with 8 CPUs and 12 GB |
| **OS** | Ubuntu 20.04 LTS (VirtualBox guest on Windows 11 21H2) |
| **Toolchain** | qsv 0.20.0; xsv 0.13.0 built with cargo install xsv (rustc version not stated) |
| **Measured** | 2021-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries (several variants: qsv, qsvlite, qsvdp) |
| **Install** | A release binary, or brew install qsv, scoop install qsv, conda install conda-forge::qsv (crates.io lags the GitHub releases) |
| **Links** | [repository](https://github.com/dathere/qsv) · [documentation](https://github.com/dathere/qsv/blob/master/docs/PERFORMANCE.md) · [benchmark](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md) |

## Verdict

qsv calls itself "blazing fast", but its only head-to-head numbers are a 2021 table, which the project itself marks stale, of qsv 0.20.0 against xsv 0.13.0: qsv was about 1.1x to 1.5x faster on count, select, search, frequency and join, and slower on stats (2.70 s vs 1.45 s, and 2.73 s vs 0.24 s with an index) because it computes more. Its current benchmark suite only compares qsv releases with each other, and no published comparison with csvkit or Miller was found.

**Why tier C:** First-party; the dataset and benchmark script are public and the VM and host CPU are stated, but the numbers are from qsv 0.20.0 (2021) in an 8-CPU VirtualBox guest, one run per command, and the project labels them stale.

## Use it when

- You need more than xsv offered (validation, SQL through Polars, schema inference, many more commands) on large CSV files
- Repeated work on the same big file, where building an index lets several commands run in parallel

## Skip it when

- You chose it expecting a measured speedup over csvkit, Miller or awk: none is published
- Plain statistics where xsv-like output is enough: in the 2021 table qsv stats was slower than xsv stats because it computes more

## How it is fast

It keeps xsv's csv-crate parser and index files, adds multithreaded versions of commands such as stats, frequency, split and validate that use the index to process chunks in parallel, and hands SQL, joins and pivots to Polars (sqlp, joinp, pivotp).

## What it costs

- A large binary with many optional features; qsvlite is the closest to xsv's feature set
- Indexed, multithreaded commands need an index file kept next to the CSV

## Problems with the evidence

- The head-to-head table is from qsv 0.20.0 (November 2021) and the project keeps it only for posterity; qsv is now 30.0.0
- One VM run per command, timed to two decimals, so the sub-second rows differ by a few hundredths of a second
- The current benchmark suite (hyperfine, 319 benchmarks) compares qsv only with its own earlier releases, and the qsv.dathere.com tables are rendered by JavaScript
- No published comparison with csvkit, Miller, xan or awk was found

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> > :exclamation: **WARNING** :exclamation: These benchmarks are stale and are only being kept around for posterity.<br>
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> These benchmarks were compiled against a 1M row, 512 mb, 41 column [sample of NYC's 311 data] (https://raw.githubusercontent.com/wiki/dathere/qsv/files/NYC_311_SR_2010-2020-sample-1M.7z) on a Virtualbox v6.1 Windows 11 v21H2 VM with an AMD Ryzen 7 4800H, 32GB memory and a 1 TB SSD (VM configured with Ubuntu 20.04 LTS assigned 8 CPUs and 12 GB of memory).
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> ### qsv 0.20.0
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> count                      0.09       505.70      11,111,111.11
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> frequency                  2.09       21.77       478,468.89
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> join                       0.89       51.13       1,123,595.50
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> search                     0.13       350.10      7,692,307.69 searchset                  0.55       82.75       1,818,181.81 select                     0.13       350.10      7,692,307.69
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> sort                       2.23       20.40       448,430.49
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> stats                      2.70       16.85       370,370.37   stats_index                2.73       16.67       366,300.36
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> For reference, we also benchmark the last release of xsv. ### xsv 0.13.0 (compiled and installed locally using `cargo install xsv`)
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> count                      0.10       455.13      10,000,000.00
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> frequency                  3.21       14.17       311,526.47
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> join                       1.32       34.48       757,575.75
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> search                     0.19       239.54      5,263,157.89 searchset                  NA         NA          NA select                     0.20       227.56      5,000,000.00
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> sort                       2.15       21.16       465,116.27
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> stats                      1.45       31.38       689,655.17   stats_index                0.24       189.64      4,166,666.66
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> Note that the `qsv stats` command is slower than `xsv stats` primarily because qsv computes additional stats
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/docs/BENCHMARKS.md)

> > **Note:** cross-version numbers are not strictly apples-to-apples — commands gain features > over time.
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/benchmarks/Benchmarks.wiki.md)

> qsv is a fork of the popular [xsv](https://github.com/BurntSushi/xsv) utility.
>
> — [github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad1…](https://github.com/dathere/qsv/blob/42c40ce615d31ed5597daa8d9cc70e0e80b9ad18/README.md)

</details>
