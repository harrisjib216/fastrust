# Polars (DataFrame and SQL query engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust DataFrame and SQL engine; about 100x faster than pandas, but its 'fastest on every benchmark' lead over DuckDB holds only on the machines and sizes its page shows.

| | |
|---|---|
| **Beats** | pandas (2.2.3, with PyArrow types and copy-on-write in Polars' 2025 run) for dataframe code, and DuckDB as the fastest embedded alternative: DuckDB 2.0 (and 1.5.6) in Polars' 2026 PDS-H/PDS-DS runs, DuckDB 2.0 in ClickBench, DuckDB 2.0.0 in DuckDB Labs' db-benchmark |
| **Claimed result** | README: "Polars is very fast. In fact, it is one of the best performing query engines available". Benchmarks page (Polars 2.0, 16 vCPUs, 32 GB): PDS-H at 10 GB 3.22 s vs DuckDB 2.0 4.27 s and DataFusion 54 7.41 s ("1.33× faster"); at 100 GB 34.63 vs 42.12 s ("1.22× faster"); PDS-DS at 100 GB 85.83 vs 98.59 s (1.15x); on 192 vCPUs PDS-H at 100 GB "1.77× faster". May 2025 post, PDS-H at 10 GB on 96 vCPUs: Polars streaming 1.30.0 3.89 s vs pandas 2.2.3 365.71 s (factor 94.0) and DuckDB 1.3.0 5.87 s. Raw results in the same 2026 repository at 10 GB with Polars' default thread count: PDS-H 3.10 s vs DuckDB 1.5.6 2.46 s on 192 vCPUs and 7.27 vs DuckDB 2.0 4.16 s on 384 vCPUs, PDS-DS 23.16 vs 12.26 s and 54.88 vs 15.23 s, so DuckDB is 1.26x-3.6x faster (derived from page data). ClickBench, c6a.4xlarge, Polars (Parquet, 2026-11-11) vs DuckDB (Parquet, single, 2026-11-10): 1.38x faster hot and 1.50x slower cold by geometric mean, 36.86 vs 33.86 s summed hot (derived from page data); c6a.metal, Polars (DataFrame) vs pandas, hot: 7.04 vs 1659.67 s summed, 133x by geometric mean (derived from page data). DuckDB Labs' db-benchmark, c6id.metal, 100 million rows in memory, first runs summed: group-by Polars 2.1.0 7.74 s vs DuckDB 2.0.0 2.12 s and pandas 2.2.3 152.03 s, join 49.92 s (10.28 s second run) vs 2.31 s (derived from page data) |
| **Workload** | PDS-H and PDS-DS: the 22 TPC-H-derived and 99 TPC-DS-derived queries over Parquet at scale factors 10 and 100 (about 10 and 100 GB of CSV), each query five times in its own process, best run counted, queries an engine failed left out for all. ClickBench: 43 queries on the 100-million-row hits table, from Parquet or (DataFrame variants) from memory, first run cold and best of two hot runs, scored per query as (10 ms + time) / (10 ms + other time). db-benchmark: 10 group-by and 5 join questions on 100 million rows already loaded in memory. |
| **Metric** | query time |
| **Hardware** | Polars' 2026 runs: AWS c7a.4xlarge (16 vCPU, 32 GB), c7a.metal-48xl (192 vCPU) and m8id.metal (384 vCPU); May 2025: c7a.24xlarge (96 vCPU); ClickBench: c6a.4xlarge and c6a.metal; db-benchmark: c6id.metal |
| **OS** | "Ubuntu 22.02 LTS" as stated (Polars' 2025 run) |
| **Toolchain** | Polars 2.0 Python package built from source just before release (commit c630040); the Rust crate itself was not benchmarked |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | portable Rust; Python (the main interface), Node.js and R bindings |
| **Install** | cargo add polars --features lazy (0.55.2; the Python package is at 2.2.0) |
| **Links** | [repository](https://github.com/pola-rs/polars) · [documentation](https://docs.rs/polars) · [benchmark](https://pola.rs/benchmarks/) |

## Verdict

Against pandas the claim holds in every benchmark checked: ClickBench's hot runs are about 133x faster by geometric mean, and db-benchmark's group-by about 20x faster. Against DuckDB, the benchmark page says Polars 2.0 "was the fastest on every benchmark", but that covers only the 16 vCPU runs and the large-machine 100 GB PDS-H run. The raw data in the same repository has DuckDB ahead at 10 GB on the 192 and 384 vCPU machines. Independent benchmarks split: Polars leads ClickBench on hot runs and trails it cold, and DuckDB Labs' in-memory group-by and join runs have it 3.6x-22x slower than DuckDB on first runs.

**Why tier B:** Polars' own runs are public with raw per-query results, scripts and machines (AWS c7a, m8id), but first-party. ClickBench (run from ClickHouse's CI) and DuckDB Labs' db-benchmark are independent of Polars, though both are run by competing engines.

## Use it when

- You would otherwise process data with pandas: every benchmark checked has Polars one to two orders of magnitude faster
- You want a DataFrame API rather than SQL, in Python or in Rust, over Parquet at 10-1000 GB on one machine
- Large scans and joins on many-core machines at 100 GB and up, where Polars led DuckDB in its own raw results on every machine

## Skip it when

- You need the fastest SQL engine embedded in a Rust program: DuckDB was faster cold on ClickBench, 3.6x-22x faster on first runs of db-benchmark's in-memory group-by and join, and faster at 10 GB on 192 and 384 vCPUs with Polars' default threads
- You need a stable Rust API: the crate is still 0.x, lags the Python releases, and is documented mainly through Python

## How it is fast

Queries are written against a lazy plan that is optimized first (projection and predicate pushdown into the Parquet scan, common-subplan elimination, join ordering) and then run by a morsel-driven streaming engine across all cores on Arrow-format columns, with SIMD kernels and parallel hash group-by and joins. pandas, by contrast, runs each operation eagerly on one core with no optimizer.

## What it costs

- In-memory engine can run out of memory where the streaming engine would not; not every operation streams yet (range joins fell back in 2025)
- Large compile times and binary size in Rust; most features sit behind cargo features
- A different API from pandas, so existing pandas code has to be rewritten

## Problems with the evidence

- The 2026 numbers are for the Python package (Polars 2.0, run from a source build), not the Rust crate; crates.io's latest polars is 0.55.2 from August 2026
- The benchmarks page reports only the 16 vCPU runs and one 192 vCPU run; the repository also holds 192 and 384 vCPU runs at 10 GB where DuckDB was faster than Polars with default threads, and Polars restricted to 32 or 96 threads
- Polars' FAQ compares against DuckDB 1.5.6 for the 192 vCPU 1.77x figure because it was faster there than the DuckDB 2.0 alpha
- ClickBench runs Polars inside a long-lived server process and DuckDB as a new CLI process per query, which may help Polars' hot runs
- db-benchmark's pandas result is from February 2025 (pandas 2.2.3), while Polars and DuckDB are from November 2026
- pandas is now left out of Polars' charts because it could not run most queries at 10 GB and above

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Polars is very fast. In fact, it is one of the best performing query engines available, for both DataFrame and SQL workloads.
>
> — [github.com/pola-rs/polars/blob/85ea93a8053e20ac4eedb6f4abbf604c12ed…](https://github.com/pola-rs/polars/blob/85ea93a8053e20ac4eedb6f4abbf604c12ed7022/README.md)

> We ran open-source Polars 2.0, DuckDB 2.0 and DataFusion 54 on the same AWS machine, with 16 vCPUs and 32 GB of memory. Polars was the fastest on every benchmark.
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> PDS-H at 10 GB SF10 · 16 vCPUs, 32 GB · 22 queries, lower is better Polars 2.0 3.22 s DuckDB 2.0 4.27 s DataFusion 54 7.41 s
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> Polars 2.0 34.63 s DuckDB 2.0 42.12 s DataFusion 54 78.04 s
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> Polars 2.0 85.83 s DuckDB 2.0 98.59 s DataFusion 54 198.48 s
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> On a 16 vCPU machine it was 1.33× faster than DuckDB 2.0 on PDS-H at 10 GB, 1.22× faster on PDS-H at 100 GB and 1.15× faster on PDS-DS at 100 GB. On a 192 vCPU machine it was 1.77× faster than DuckDB on PDS-H at 100 GB.
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> At 10 and 100 GB, every query ran five times on a warm machine, each time in its own process with a 60-second timeout, and the fastest run counts.
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> pandas could not run most of the PDS-H and PDS-DS queries at 10 GB and above
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> Machine: AWS c7a.24xlarge (96 vCPUs / 192 GB memory) OS: Ubuntu 22.02 LTS x86-64
>
> — [pola.rs/posts/benchmarks/](https://pola.rs/posts/benchmarks/)

> polars[streaming]-1.30.0 3.89 1.0 duckdb-1.3.0 5.87 1.5 polars[in-memory]-1.30.0 9.68 2.5 dask-2025.5.1 46.02 11.8 pyspark-4.0.0 120.11 30.9 pandas-2.2.3 365.71 94.0
>
> — [pola.rs/posts/benchmarks/](https://pola.rs/posts/benchmarks/)

> Note that the benchmarks in `results/` were ran with a build of polars compiled from source just before the official release (commit c630040)
>
> — [github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a362294…](https://github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a36229417ac06c8668ff842ae/README.md)

> "tag": "polars-tpch-10-c7a.metal",
>
> — [github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a362294…](https://github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a36229417ac06c8668ff842ae/results/polars-tpch-10-c7a.metal/tpch-10-polars-q01-i1-20261005T191654921810.json)

> "engine_version": "1.5.6",
>
> — [github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a362294…](https://github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a36229417ac06c8668ff842ae/results/duckdb-tpch-10-c7a.metal/tpch-10-duckdb-q01-i1-20261005T192100316109.json)

> "threads_used": 384,
>
> — [github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a362294…](https://github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a36229417ac06c8668ff842ae/results/polars-tpch-10-m8id.metal/tpch-10-polars-q01-i1-20261012T104630270032.json)

> "tag": "duckdb2-tpch-10-m8id.metal",
>
> — [github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a362294…](https://github.com/pola-rs/polars-2.0-benchmark/blob/313d104e2d871c9a36229417ac06c8668ff842ae/results/duckdb2-tpch-10-m8id.metal/tpch-10-duckdb-q01-i1-20261012T105658501621.json)

> "system": "Polars (Parquet)", "date": "2026-11-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/polars/results/20261111/c6a.4xlarge.json)

> "system": "DuckDB (Parquet, single)", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/duckdb-parquet/results/20261110/c6a.4xlarge.json)

> "system": "Polars (DataFrame)", "date": "2026-11-18", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/polars-dataframe/results/20261118/c6a.metal.json)

> "system": "pandas", "date": "2026-10-12", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/pandas/results/20261012/c6a.metal.json)

> ip-172-31-2-217,1794048743,1794052664.8290217,groupby,G1_1e8_1e2_0_0,100000000,sum v1 by id1,100,2,polars,2.1.0,,.groupby,1,0.052,2.704,TRUE,299991302,0.0,,FALSE,c6id.metal
>
> — [github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc…](https://github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc3c3aea486c6fd/time.csv)

> ip-172-31-2-217,1794048743,1794048843.5792809,groupby,G1_1e8_1e2_0_0,100000000,sum v1 by id1,100,2,duckdb,2.0.0,d54cbbe3df,group_by,1,0.016,16.609,TRUE,299991302,0.001,,False,c6id.metal
>
> — [github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc…](https://github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc3c3aea486c6fd/time.csv)

> ip-172-31-13-90,1739179995,1739208481.3414016,groupby,G1_1e8_1e2_0_0,100000000,sum v1 by id1,100,2,pandas,2.2.3,0691c5cf90477d3503834d983f69350f250a6ff7,.groupby,1,1.528,20.565,TRUE,299991302,0.0,,FALSE,c6id.metal
>
> — [github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc…](https://github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc3c3aea486c6fd/time.csv)

</details>
