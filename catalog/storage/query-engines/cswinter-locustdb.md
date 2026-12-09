# LocustDB (in-memory analytics database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Experimental in-memory columnar analytics database whose 2018 taxi-ride benchmark beat ClickHouse 1.1 by 1.1x to 10.9x on the comparable queries, with a self-reported median of 3.6x.

| | |
|---|---|
| **Beats** | ClickHouse 1.1.54388 (MergeTree table, default settings with max_threads=12) and kdb+ 3.6 on the same machine |
| **Claimed result** | Best of 10 runs on 1.46 billion NYC taxi rides, LocustDB vs ClickHouse vs kdb+ (s): simple count 0.25 vs 0.89 vs 0.84; average 0.53 vs 2.3 vs 3.0*; count by 2 columns 0.52* (3.4 with constant folding disabled) vs 3.7 vs 0.74*; sparse filter 1.1 vs 2.0 vs 0.62*; top n 0.23 vs 2.5 vs 5.3; reducible high cardinality 4.2 vs 5.0 vs 7.6*; irreducible high cardinality 24 vs 140† vs 9.5; dictionary-encoded string group-by 0.20* vs 11 vs 1012† (* not directly comparable, † read from disk). The post summarizes this as median speedups of 3.6x over ClickHouse and 2.1x over tuned kdb+. On comparable queries that is 1.1x to 10.9x faster than ClickHouse (derived from page data). |
| **Workload** | Nine group-by, filter and top-n SQL queries (four from Mark Litwintschik's taxi-ride benchmarks, five added by the author) over a denormalized table of 1.46 billion New York taxi rides held in memory |
| **Metric** | time (best of 10 runs) |
| **Hardware** | Intel i7-5820K (Haswell-E, 6 cores / 12 threads, 3.3-3.6 GHz, 15 MB L3), 8x8 GB DDR4-2400 |
| **OS** | Ubuntu 16.04, cpupower governor set to performance |
| **Toolchain** | LocustDB commit 9a3ac4 built with RUSTFLAGS="-Ccodegen-units=1" cargo run --release on rustc 1.28.0-nightly (2018-06-09); ClickHouse 1.1.54388; kdb+ 3.6 2018.06.14 |
| **Measured** | 2018-07 |
| **Last commit** | 2025-07-04 |
| **Platforms** | x86-64 Linux binaries (including WSL); builds from source elsewhere |
| **Install** | cargo install locustdb, or download the release binary |
| **Links** | [repository](https://github.com/cswinter/LocustDB) · [documentation](https://docs.rs/crate/locustdb/latest) · [benchmark](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/) |

## Verdict

The 2018 benchmark backs the headline on the directly comparable queries: LocustDB beat ClickHouse on simple count (0.25 s vs 0.89 s), average (0.53 vs 2.3), sparse filter (1.1 vs 2.0) and top-n (0.23 vs 2.5), but only narrowly on the high-cardinality group-by (4.2 vs 5.0) and the un-optimized year query (3.4 vs 3.7), and the starred results behind the most striking ratios are flagged by the author as not comparable. It ran against a 2018 ClickHouse without LLVM compilation or LowCardinality, on a table with 70% of columns dropped and held fully in RAM, and LocustDB remains an experimental single-author project its author says may never be production ready.

**Why tier A:** First-party, but the post names the LocustDB commit, rustc nightly and RUSTFLAGS, the ClickHouse and kdb+ versions and flags, the CPU, RAM and OS, publishes the import scripts and raw terminal transcripts, and uses a public dataset and Mark Litwintschik's published queries.

## Use it when

- Experimenting with ad-hoc aggregation over a dataset that fits in RAM, where scan speed matters more than SQL coverage or durability

## Skip it when

- Production analytics: the author describes it as experimental and possibly never production ready
- Queries needing averages, floats, joins or full SQL; the 2018 version stored floats as scaled integers and lacked avg
- Large intermediate results such as grouping by a near-unique key, where it took 24-60 s and swapped while kdb+ took 9.5 s

## How it is fast

It brute-force scans data partitioned and cached in memory, across all cores, with query plans specialized to each partition's column encoding, so most operators run directly on compact (often dictionary-encoded, one-byte) columns without type conversion; small group-by ranges aggregate by indexing into fixed arrays instead of hashing, and constant expressions such as a per-partition year are folded out of the plan.

## What it costs

- In-memory scans of cached data; persistent storage arrived later and cold queries run at disk speed
- Partial SQL dialect with implicit grouping and no joins
- No production track record or replication

## Problems with the evidence

- ClickHouse 1.1.54388 from 2018 ran without compile=1 or LowCardinality dictionary encoding, which a commenter says improves it 15-50%; current ClickHouse is much faster
- LocustDB loaded only about 30% of the columns and data volume, with floats converted to integers, while ClickHouse and kdb+ held the full schema
- The largest ratios (count by 2 and 3 columns, dictionary encoding) are starred by the author as not directly comparable, because constant folding or dictionary encoding removed the work
- kdb+ was partitioned on year and passenger_count, which favours it on five queries; its query 8 and 9 figures are single runs from disk
- The author wrote the benchmark while developing LocustDB against the same dataset and queries

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Part 2 presents benchmark results produced on a data set of 1.46 billion taxi rides and demonstrates median speedups of 3.6x over ClickHouse and 2.1x over tuned kdb+.
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/)

> 1 Simple Count 0.25 0.89 0.84
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> 2 Average 0.53 2.3 3.0*
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> 3 Count by 2 0.52* (3.4) 3.7 0.74*
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> 5 Sparse Filter 1.1 2.0 0.62*
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> 6 Top N 0.23 2.5 5.3
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> 7 Reducible Cardinality 4.2 5.0 7.6*
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> 8 Irreducible Cardinality 24 140† 9.5
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> 9 Dictionary Encoding 0.20* 11 1012†
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> * Not directly comparable to other results                  † Query reads from/writes to disk.
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> Following Mark’s methodology, results are reported as the best time out of 10 runs
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> processor (Haswell E, 3.30-3.60GHz, 6 physical and 12 virtual cores, 15MB L3 cache) and 8x8GB of DDR4-2400 RAM.
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> The version of LocustDB used for the benchmarks was 9a3ac4 and was run with the command RUSTFLAGS="-Ccodegen-units=1" CARGO_INCREMENTAL=0 cargo run --release --bin repl under rustc 1.28.0-nightly (2a0062974 2018-06-09).
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> The version of ClickHouse used for the benchmarks was 1.1.54388.
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> To allow LocustDB to load the dataset into memory, I dropped about 70% of columns/data volume.
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> Execution time varied widely between 24s and 60s, and memory had to be written to swap on occasion. So at least for now, kdb+ takes the crown with an impressive and consistent 9.4s.
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/2/)

> from what I can gather ClickHouse wasn’t run with LLVM enabled (compile=1; is disabled by default but is perfectly production ready). In my environment this generally improves performance by 15-50% depending on the query.
>
> — [clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per…](https://clemenswinter.com/2018/07/09/how-to-analyze-billions-of-records-per-second-on-a-single-desktop-pc/)

> LocustDB is not and may never be production ready.
>
> — [clemenswinter.com/2018/08/13/how-read-100s-of-millions-of-records-p…](https://clemenswinter.com/2018/08/13/how-read-100s-of-millions-of-records-per-second-from-a-single-disk/)

</details>
