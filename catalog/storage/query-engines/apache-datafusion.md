# Apache DataFusion (embeddable SQL query engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Extensible Rust SQL engine over Arrow and Parquet; its 'fastest Parquet engine' ClickBench claim held on hot runs in 2024, but DuckDB 2.0 is now level or ahead.

| | |
|---|---|
| **Beats** | DuckDB querying the same Parquet files: DuckDB 2.0 in ClickBench's November 2026 runs and in Polars' PDS-H/PDS-DS runs, DuckDB 2.0.0 in DuckDB Labs' db-benchmark (in-memory group-by and join), and the DuckDB of late 2024 for the original claim |
| **Claimed result** | Claimed (DataFusion blog, November 2024, DataFusion 43): "the fastest engine for querying Apache Parquet files in ClickBench", "faster than DuckDB, chDB and Clickhouse using the same hardware", on hot runs over the partitioned dataset on a c6a.4xlarge, with DuckDB "slightly faster on the 'cold' run". ClickBench at the time, c6a.4xlarge: DataFusion partitioned (2024-11-15) 1.10x faster than DuckDB single-file hot by geometric mean of per-query ratios, 1.68x slower cold (derived from page data). ClickBench now, c6a.4xlarge, both partitioned: DataFusion 54.0.0 (2026-08-20) vs DuckDB 2.0 (2026-11-10) 1.05x slower hot and 1.32x slower cold, 41.87 vs 32.17 s summed hot and 191.03 vs 124.22 s cold, faster on 19 of 43 queries (derived from page data); on c6a.metal equal hot, on c8g.4xlarge (Graviton4) 1.23x faster hot (derived from page data); single-file runs on c6a.4xlarge 1.12x slower hot, 1.29x slower cold (derived from page data). Polars' runs on a 16 vCPU c7a.4xlarge: PDS-H at 10 GB, DataFusion 54 7.41 s vs DuckDB 2.0 4.27 s; at 100 GB 78.04 vs 42.12 s; PDS-DS at 100 GB 198.48 vs 98.59 s. DuckDB Labs' db-benchmark, c6id.metal, 2026-11-07 batch, first runs summed over 100 million rows: group-by 3.77 vs 2.12 s and join 7.02 vs 2.31 s against DuckDB 2.0.0 (derived from page data) |
| **Workload** | ClickBench: 43 SQL queries over the 100-million-row hits table as one 14 GB Parquet file or 100 partitioned files, each query run three times, the first run cold (page cache dropped) and the best of the next two hot; ratios use ClickBench's own scoring, (10 ms + time) / (10 ms + other time) per query, then a geometric mean. Polars' PDS-H and PDS-DS: the 22 TPC-H-derived and 99 TPC-DS-derived queries over Parquet at scale factors 10 and 100, best of five runs, each in its own process. db-benchmark: 10 group-by and 5 join questions on 100 million rows loaded into memory. |
| **Metric** | query time |
| **Hardware** | ClickBench: AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2), also c6a.metal and c8g.4xlarge; Polars' runs: AWS c7a.4xlarge (16 vCPU, 32 GB); db-benchmark: AWS c6id.metal |
| **Toolchain** | ClickBench: datafusion-cli 54.0.0 built from source with CARGO_PROFILE_RELEASE_LTO=true and -C codegen-units=1 (rustc not pinned); DuckDB's official CLI build. Polars' runs: the datafusion Python package 54.0.0 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | portable Rust (MSRV 1.95); Python bindings (datafusion), datafusion-cli; the base of Comet, Ballista, Sail and many other engines |
| **Install** | cargo add datafusion (56.0.0) |
| **Links** | [repository](https://github.com/apache/datafusion) · [documentation](https://docs.rs/datafusion) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/datafusion-partitioned/results/20260820/c6a.4xlarge.json) |

## Verdict

In November 2024 DataFusion did lead ClickBench's hot runs on partitioned Parquet, as its blog says, though it was slower than DuckDB cold. ClickBench's current runs on the same c6a.4xlarge have DataFusion 54 a little behind DuckDB 2.0 (1.05x hot, 1.32x cold) and well behind ClickHouse on Parquet, though ahead of DuckDB on Graviton. On TPC-H-style queries and in-memory group-by and join benchmarks it is 1.7x-3x slower than DuckDB. It is a competitive engine, not the fastest one.

**Why tier B:** ClickBench runs every system with public scripts from its own CI (results committed by github-actions, machine and versions in the repository), independent of the DataFusion project though run by ClickHouse, a competitor; Polars' PDS runs and DuckDB Labs' db-benchmark are also independent of DataFusion but come from competing engines. The original claim is a first-party blog post with a chart.

## Use it when

- You need an embeddable SQL engine inside a Rust program that you can extend with your own functions, optimizer rules, table providers or file formats
- You are building a database or query service and want Arrow-native execution as a library rather than a separate process
- Hot queries over partitioned Parquet on ARM servers, where ClickBench now has it ahead of DuckDB

## Skip it when

- You just need the fastest single-node SQL over local files or tables: DuckDB (through the duckdb crate) was faster cold on ClickBench and 1.7x-3x faster on TPC-H-style and in-memory group-by and join benchmarks
- Large joins at high scale factors with default settings: it ran out of memory on PDS-H query 18 at 100 GB on a 32 GB machine where Polars and DuckDB finished

## How it is fast

Vectorized, multi-threaded execution over Arrow record batches with a pull-based streaming model and a cost-light optimizer. Its Parquet reader prunes row groups and pages with statistics, bloom filters and the page index, decodes strings into Arrow StringView to avoid copies, and can push filters into the scan; group-by uses vectorized multi-column hash tables and skips the partial aggregation phase when it does not reduce rows. Every stage is a trait you can replace, which is why other engines embed it.

## What it costs

- A library to build on rather than a finished database: catalog, storage, and concurrency control are yours to supply
- A new major version about every two months, each with API changes
- A large dependency tree (arrow, parquet, object_store, sqlparser) and long compile times

## Problems with the evidence

- ClickBench's runs are dated months apart: the DataFusion runs used 54.0.0 (August and November 2026), while the crate is at 56.0.0; DuckDB was the 2.0 CLI of November 2026
- ClickBench is a single wide table with mostly scan, filter and aggregate queries; it rewards Parquet scanning and string handling more than join planning
- The other two comparisons come from competing engines (Polars and DuckDB Labs), each running DataFusion through its Python package with default settings
- The 2024 blog chart was relative to the best result per query on 'different hardware', and DuckDB was faster on the cold run even then
- On large machines, raw results in Polars' benchmark repository (not shown on its page) show DataFusion scaling poorly with its default thread count (one partition per core), which a tuned target_partitions setting may fix

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> I am extremely excited to announce that Apache DataFusion is the fastest engine for querying Apache Parquet files in ClickBench.
>
> — [datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-nod…](https://datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-node-parquet-clickbench/)

> It is faster than DuckDB, chDB and Clickhouse using the same hardware.
>
> — [datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-nod…](https://datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-node-parquet-clickbench/)

> run against the partitioned 14 GB Parquet dataset (100 files, each ~140MB) on a c6a.4xlarge (16 CPU / 32 GB RAM) VM. Measurements are relative ( 1.x ) to results using different hardware.
>
> — [datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-nod…](https://datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-node-parquet-clickbench/)

> Note that DuckDB is slightly faster on the ‘cold’ run.
>
> — [datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-nod…](https://datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-node-parquet-clickbench/)

> ClickBench performance improved over 30% between DataFusion 34 (released Dec. 2023) and DataFusion 43 (released Nov. 2024).
>
> — [datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-nod…](https://datafusion.apache.org/blog/2024/11/18/datafusion-fastest-single-node-parquet-clickbench/)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/README.md)

> 3. For every query, if the result is present, calculate the ratio to the baseline, but add a constant 10ms to the nominator and denominator, so the formula will be: `(10ms + query_time) / (10ms + baseline_query_time)`.
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/README.md)

> "system": "DataFusion (Parquet, partitioned)", "date": "2024-11-15", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/datafusion-partitioned/results/20241115/c6a.4xlarge.json)

> "system": "DuckDB (Parquet, single)",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/duckdb-parquet/results/20241127/c6a.4xlarge.json)

> "system": "DataFusion (Parquet, partitioned)", "date": "2026-08-20", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/datafusion-partitioned/results/20260820/c6a.4xlarge.json)

> "system": "DuckDB (Parquet, partitioned)", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/duckdb-parquet-partitioned/results/20261110/c6a.4xlarge.json)

> "system": "DataFusion (Parquet, single)", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/datafusion/results/20261112/c6a.4xlarge.json)

> git checkout 54.0.0 CARGO_PROFILE_RELEASE_LTO=true RUSTFLAGS="-C codegen-units=1"
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/datafusion-partitioned/install)

> # -no-agent: the 2.0 CLI turns on "agent mode"
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/duckdb-parquet/query)

> We ran open-source Polars 2.0, DuckDB 2.0 and DataFusion 54 on the same AWS machine, with 16 vCPUs and 32 GB of memory.
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> PDS-H at 10 GB SF10 · 16 vCPUs, 32 GB · 22 queries, lower is better Polars 2.0 3.22 s DuckDB 2.0 4.27 s DataFusion 54 7.41 s
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> PDS-H at 100 GB SF100 · 16 vCPUs, 32 GB · 21 queries, lower is better · Q18 excluded, DataFusion ran out of memory Polars 2.0 34.63 s DuckDB 2.0 42.12 s DataFusion 54 78.04 s
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> Polars 2.0 85.83 s DuckDB 2.0 98.59 s DataFusion 54 198.48 s
>
> — [pola.rs/benchmarks/](https://pola.rs/benchmarks/)

> ip-172-31-2-217,1794048743,1794051845.8228443,groupby,G1_1e8_1e2_0_0,100000000,sum v1 by id1,100,2,datafusion,55.0.0,,.groupby,1,0.057,18.866,TRUE,299991302,0.02,,FALSE,c6id.metal
>
> — [github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc…](https://github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc3c3aea486c6fd/time.csv)

> ip-172-31-2-217,1794048743,1794048843.5792809,groupby,G1_1e8_1e2_0_0,100000000,sum v1 by id1,100,2,duckdb,2.0.0,d54cbbe3df,group_by,1,0.016,16.609,TRUE,299991302,0.001,,False,c6id.metal
>
> — [github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc…](https://github.com/duckdblabs/db-benchmark/blob/8bcbaa3bd952a14a236b2fe42dc3c3aea486c6fd/time.csv)

</details>
