# Pivot (Pivotlake analytics database on Parquet, Iceberg and Delta Lake)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust analytics database that queries Parquet, Iceberg and Delta Lake in place; on ClickBench it beats DuckDB 2-3x and matches or beats native ClickHouse.

| | |
|---|---|
| **Beats** | ClickHouse with its native MergeTree storage and DuckDB with its native format and over the same Parquet file, on ClickBench; DuckDB and ClickHouse on TPC-H and the Star Schema Benchmark at SF1000 in Pivot's own runs |
| **Claimed result** | Homepage, ClickBench relative time (lower is better), all runs on AWS c8gd.metal-48xl: pivot (Parquet) 1.09×, ClickHouse (native) 2.17×, DataFusion (Parquet) 3.09×, ClickHouse (Parquet) 3.61×, DuckDB (native) 4.17×, DuckDB (Parquet) 4.31×; TPC-H SF1000 pivot 1.00× vs DuckDB (Parquet) 2.16× and ClickHouse (native) 4.68×. ClickBench c8g.metal-48xl, Pivot over one Parquet file (2026-10-01) vs ClickHouse (2026-12-09): 1.18x faster hot and 3.62x faster cold by ClickBench's geometric mean of (10 ms + time) ratios, 1.05 vs 1.44 s summed hot, faster on 26 of 43 hot queries, and against DuckDB (2026-11-10) 3.0x faster hot and cold, 5.8x faster hot than DuckDB on the same Parquet file and 5.0x faster than DataFusion (derived from page data). On c6a.4xlarge Pivot is 1.42x slower hot than ClickHouse (10.64 vs 9.23 s summed, faster on 13 of 43) but 3.3x faster cold, and 2.14x faster hot and 2.02x faster cold than DuckDB (2026-11-12) (derived from page data). |
| **Workload** | ClickBench: the 100-million-row hits table as the single 14.8 GB hits.parquet, adopted in place by a Pivot table (no ingestion, load time 0); 43 SQL queries sent through psql to a Pivot server, three runs each, the first after a restart and page-cache drop; hot is the better of runs two and three. Pivot's TPC-H and SSB numbers are power runs at SF1000 over Parquet written by Pivot. |
| **Metric** | query time (cold and hot) |
| **Hardware** | ClickBench: AWS c8g.metal-48xl (192 vCPU Graviton4) and c6a.4xlarge (16 vCPU AMD EPYC, 32 GB), 500 GB gp2. Pivot's page: AWS c8gd.metal-48xl |
| **OS** | Ubuntu 24.04 (ClickBench) |
| **Toolchain** | Pivot release from the official installer (curl https://pivotlake.io \| sh, unpinned; the repository is at 0.1.1); ClickHouse and DuckDB from their install scripts |
| **Measured** | 2026-10-01 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux (installer, Debian package, Docker); a server speaking the PostgreSQL protocol or a local standalone CLI; tables on S3, GCS, Azure Blob or local disk |
| **Install** | curl https://pivotlake.io \| sh, then pivot server --config config.yaml (or pivot open s3://... locally) and connect with psql |
| **Links** | [repository](https://github.com/pivotlake/pivot) · [documentation](https://pivotlake.io/docs) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pivot-parquet/results/20261001/c8g.metal-48xl.json) |

## Verdict

Pivot's homepage puts it about 2x ahead of native ClickHouse and 3.8x ahead of native DuckDB on ClickBench, all on a c8gd.metal-48xl. ClickBench's own runs of Pivot reading the plain hits.parquet agree on the matching c8g.metal-48xl: 1.18x faster than ClickHouse hot and 3.6x faster cold by geometric mean, and 3.0x faster than DuckDB's native format both hot and cold. The lead over ClickHouse depends on the machine, though: on the 16-vCPU c6a.4xlarge ClickHouse was 1.42x faster hot, while Pivot still led DuckDB by 2.1x hot and every engine there cold.

**Why tier B:** ClickBench's scripts and results are public and committed by ClickHouse on stated machines, though the Pivot entry was submitted by Pivot's authors and installs the latest release rather than a pinned one. Pivot's own TPC-H and SSB comparisons come with a public harness repository but are first-party and shown as relative scores only.

## Use it when

- Your data already lives in Parquet, Iceberg or Delta Lake and you want ClickHouse-class query latency without copying it into a native format
- You run on large many-core machines, where ClickBench put Pivot ahead of native ClickHouse hot and well ahead cold

## Skip it when

- You need a production-ready system: the README says it is in early development with breaking changes between releases
- Your hot dashboard queries run on a small or mid-size machine, where native ClickHouse was 1.4x faster on ClickBench

## How it is fast

Pivot plans SQL over open table formats and executes it with morsel-driven parallelism, SIMD kernels, NUMA-aware scheduling and cache-conscious hash aggregation and joins. Its ingestion path continuously compacts and soft-orders files so that Parquet statistics prune more row groups. On ClickBench's single Parquet file there is no reordering to exploit, so its lead over DuckDB and DataFusion on the same file comes from the executor; on large machines it scales better than ClickHouse's hot runs while cold runs avoid a native-format load altogether.

## What it costs

- Very young project (0.1.x), developed by Epsio Labs, with breaking changes expected
- Queries go through the PostgreSQL protocol to a server, or a standalone CLI; there is no embedded library API like DuckDB's

## Problems with the evidence

- Pivot's homepage chart is its own run on a c8gd.metal-48xl, scored against the fastest engine in its own selection; ClickBench's runs are on a c8g.metal-48xl, which differs in local NVMe
- The ClickBench entry installs whatever release pivotlake.io serves, so the result does not name the Pivot version measured
- The Pivot runs are from October 2026 and ClickHouse's from December 2026
- Advantage over ClickHouse is machine-dependent: ClickHouse was faster hot on the c6a.4xlarge and c6a.metal, Pivot on the c7a and c8g metal machines (derived from page data)

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> pivot (Parquet) 1.09× ClickHouse (native) 2.17× DataFusion (Parquet) 3.09× ClickHouse (Parquet) 3.61× DuckDB (native) 4.17× DuckDB (Parquet) 4.31×
>
> — [pivotlake.io/](https://pivotlake.io/)

> TPC-H SF1000 pivot (Parquet) 1.00× DuckDB (Parquet) 2.16× DuckDB (native) 3.10× ClickHouse (native) 4.68×
>
> — [pivotlake.io/](https://pivotlake.io/)

> All runs: AWS c8gd.metal-48xl
>
> — [pivotlake.io/](https://pivotlake.io/)

> Written in Rust and built on state-of-the-art columnar execution techniques, including morsel-driven parallelism, SIMD, NUMA-aware execution, and cache-conscious aggregation and joins
>
> — [github.com/pivotlake/pivot/blob/4674662146a55b0cd75e6b679c0f14a1578…](https://github.com/pivotlake/pivot/blob/4674662146a55b0cd75e6b679c0f14a1578aa273/README.md)

> Pivot is in early development and not yet production ready.
>
> — [github.com/pivotlake/pivot/blob/4674662146a55b0cd75e6b679c0f14a1578…](https://github.com/pivotlake/pivot/blob/4674662146a55b0cd75e6b679c0f14a1578aa273/README.md)

> the geometric mean over queries of `(time + 10ms) / (fastest engine's time + 10ms)`; 1.00 is fastest everywhere
>
> — [github.com/pivotlake/benchmarks/blob/037f8e57847427fc24a6521199f62a…](https://github.com/pivotlake/benchmarks/blob/037f8e57847427fc24a6521199f62a0bcdd29391/README.md)

> "system": "Pivotlake (Parquet)"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pivot-parquet/results/20261001/c8g.metal-48xl.json)

> "date": "2026-10-01"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pivot-parquet/results/20261001/c8g.metal-48xl.json)

> "machine": "c6a.4xlarge"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pivot-parquet/results/20261001/c6a.4xlarge.json)

> curl https://pivotlake.io | sh
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pivot-parquet/install)

> # No ingestion: the table adopts the parquet in place
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/pivot-parquet/load)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c8g.metal-48xl.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-10", "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261110/c8g.metal-48xl.json)

> "system": "DuckDB (Parquet, single)"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb-parquet/results/20261110/c8g.metal-48xl.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261112/c6a.4xlarge.json)

> "system": "DataFusion (Parquet, single)"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/datafusion/results/20260820/c8g.metal-48xl.json)

</details>
