# CtrlB (observability data lake, query engine over Parquet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · No open-source license · `Rust (closed source; per the tags on its ClickBench entry)` · 🟢 active

> Closed-source observability lake that queries Parquet in place; its October ClickBench run is 2.4-3.9x faster than DuckDB hot, though native ClickHouse still leads.

| | |
|---|---|
| **Beats** | DuckDB reading the same single Parquet file on ClickBench (the comparison CtrlB's blog makes); ClickHouse, native and over Parquet, and DataFusion on the same runs |
| **Claimed result** | Blog (August 2026), "A faster alternative to DuckDB": on c6a.4xlarge, hot run, "CtrlB ×1.56, DuckDB ×1.63"; on c6a.2xlarge CtrlB ×1.49 against DuckDB ×1.65 hot; Q0 8 ms against 51 ms. Earlier post: "CtrlB scored ×1.43 and took the #1 position on the single-node Parquet leaderboard", ahead of DuckDB (×1.49), DataFusion (×1.71) and ClickHouse (×1.72). ClickBench c6a.4xlarge, CtrlB (2026-07-28) vs DuckDB over Parquet (2026-05-11): 1.04x faster hot and 1.15x slower cold by ClickBench's geometric mean of (10 ms + time) ratios (derived from page data). CtrlB's rerun (2026-10-25) vs DuckDB over Parquet (2026-11-10): 11.66 vs 33.86 s summed hot and 96.42 vs 123.44 s cold, 3.88x faster hot and 2.76x faster cold by geometric mean, faster on 43 of 43 hot queries (derived from page data). Against native DuckDB (2026-11-12) 2.39x faster hot and 2.50x cold, against ClickHouse over Parquet (2026-12-09) 1.49x hot and 1.67x cold, against DataFusion (2026-11-12) 4.34x hot; against native ClickHouse (2026-12-09) 1.27x slower hot (11.66 vs 9.23 s summed) but 4.1x faster cold by geometric mean (derived from page data). The October run is 3.62x faster hot than CtrlB's own July run (derived from page data). |
| **Workload** | ClickBench: the 100-million-row hits table as one 14.8 GB hits.parquet, registered as an external table in a CtrlB container (schema inferred in the untimed start step) and queried in place through CtrlB's HTTP query API, timed by client-side wall clock including the full JSON response; 43 queries, three runs each, the first after a container restart and page-cache drop; hot is the better of runs two and three. |
| **Metric** | query time (cold and hot) |
| **Hardware** | AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB) and c6a.2xlarge, c6a.metal, 500 GB gp2 |
| **OS** | Ubuntu 24.04 (ClickBench) |
| **Toolchain** | CtrlB Docker image ghcr.io/ctrlb-hq/ctrlb-public:ddce3b4; DuckDB, ClickHouse and DataFusion from their ClickBench install scripts |
| **Measured** | 2026-10-25 |
| **Platforms** | CtrlB cloud service, or the Docker image on Linux |
| **Install** | Sign up at ctrlb.ai, or docker pull ghcr.io/ctrlb-hq/ctrlb-public and query Parquet through the HTTP API |
| **Links** | [documentation](https://docs.ctrlb.ai) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/results/20261025/c6a.4xlarge.json) |

## Verdict

CtrlB's August 2026 post claimed a narrow hot-run lead over DuckDB on the same Parquet file, and its July results show exactly that: 1.04x faster hot and 1.15x slower cold on a c6a.4xlarge. Its October rerun on ClickBench is far faster: 3.9x faster hot and 2.8x faster cold than DuckDB on the Parquet file, 2.4x faster hot than DuckDB's native format, and 1.5x faster hot than ClickHouse reading the same Parquet, faster than DuckDB-Parquet on all 43 hot queries. Native ClickHouse stays 1.3x faster hot on that machine and 2.1x on a c6a.metal.

**Why tier B:** The numbers come from ClickBench's public harness with scripts and per-query results committed to ClickHouse's repository and machines stated, but the CtrlB entry was written by CtrlB, runs a closed Docker image, and its blog's comparisons are first-party readings of the leaderboard.

## Use it when

- You are choosing an observability backend that keeps telemetry as Parquet you own and want fast SQL over it: CtrlB beat DuckDB and ClickHouse on the same Parquet file in ClickBench
- Your queries are mostly short, selective lookups and aggregations over Parquet, where its lead is largest

## Skip it when

- You need an open-source or embeddable engine: CtrlB is closed and runs as a service or container
- You can load data into a native format: native ClickHouse was 1.3x faster hot on a c6a.4xlarge and 2.1x on a c6a.metal

## How it is fast

CtrlB is a closed observability platform whose query layer runs SQL over Parquet in object storage or on disk; its ClickBench DDL (CREATE EXTERNAL TABLE ... STORED AS PARQUET with binary_as_string) is Apache DataFusion's syntax. On the single hits.parquet file it answers counts and min/max from footer statistics, prunes row groups, and runs vectorised parallel scans; its largest wins over DuckDB are on short queries such as filtered counts and bounded scans, where its per-query overhead is lower. How the October build got 3.6x faster than July's is not documented.

## What it costs

- Proprietary: no source, and the benchmarked engine is reachable only as a container or CtrlB's cloud service
- Queries go through an HTTP API returning JSON, which adds per-query overhead compared with an embedded engine

## Problems with the evidence

- CtrlB's posts quote its July 2026 results; the much faster October rerun has no public explanation and its image is closed, so the source of the speedup cannot be inspected
- In the October run several queries were much faster on the third run than the second (Q23 0.418 s then 0.066 s), so some state is being warmed within a session (derived from page data)
- The entry infers the schema from the Parquet footer in the untimed start step, so cold runs exclude that work
- The Rust implementation is stated only through the tags on CtrlB's ClickBench entry
- Runs are months apart: CtrlB October 2026, DuckDB November 2026, ClickHouse December 2026

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> CtrlB is ahead on the hot run on both instances we tested
>
> — [ctrlb.ai/blogs/a-faster-alternative-to-duckdb](https://ctrlb.ai/blogs/a-faster-alternative-to-duckdb)

> CtrlB ×1.56, DuckDB ×1.63.
>
> — [ctrlb.ai/blogs/a-faster-alternative-to-duckdb](https://ctrlb.ai/blogs/a-faster-alternative-to-duckdb)

> CtrlB posts ×1.49 against DuckDB at ×1.65.
>
> — [ctrlb.ai/blogs/a-faster-alternative-to-duckdb](https://ctrlb.ai/blogs/a-faster-alternative-to-duckdb)

> Q0 is a plain COUNT(*): 8 ms on CtrlB against 51 ms on DuckDB.
>
> — [ctrlb.ai/blogs/a-faster-alternative-to-duckdb](https://ctrlb.ai/blogs/a-faster-alternative-to-duckdb)

> On its first submission, CtrlB scored ×1.43 and took the #1 position on the single-node Parquet leaderboard. That is a lower relative time across the 43 queries than DuckDB (×1.49), DataFusion (×1.71), and ClickHouse itself (×1.72).
>
> — [ctrlb.ai/blogs/ctrlb-vs-clickhouse](https://ctrlb.ai/blogs/ctrlb-vs-clickhouse)

> "proprietary": "yes",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/template.json)

> "tags": ["Rust", "column-oriented", "stateless"]
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/template.json)

> CTRLB_IMAGE="${CTRLB_IMAGE:-ghcr.io/ctrlb-hq/ctrlb-public:ddce3b4}"
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/config.sh)

> CREATE EXTERNAL TABLE hits_raw STORED AS PARQUET LOCATION 'hits.parquet' OPTIONS ('binary_as_string' 'true');
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/create.sql)

> Because ./start is UNtimed, that # schema/footer parse is excluded from the cold-query number
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/start)

> "system": "CtrlB (Parquet, single)", "date": "2026-10-25", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/results/20261025/c6a.4xlarge.json)

> [2.032, 0.418, 0.066],
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/results/20261025/c6a.4xlarge.json)

> "system": "CtrlB (Parquet, single)", "date": "2026-07-28", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/results/20260728/c6a.4xlarge.json)

> "system": "CtrlB (Parquet, single)", "date": "2026-10-25", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/ctrlb/results/20261025/c6a.metal.json)

> "system": "DuckDB (Parquet, single)", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb-parquet/results/20260511/c6a.4xlarge.json)

> "system": "DuckDB (Parquet, single)", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb-parquet/results/20261110/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261112/c6a.4xlarge.json)

> "system": "ClickHouse (Parquet, single)", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse-parquet/results/20261209/c6a.4xlarge.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c6a.4xlarge.json)

> "system": "DataFusion (Parquet, single)", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/datafusion/results/20261112/c6a.4xlarge.json)

</details>
