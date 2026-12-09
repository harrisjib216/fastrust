# Parseable (observability data lake for logs, metrics and traces)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> Rust observability store that writes logs to Parquet on object storage and queries them with DataFusion; 2-3x faster than Elasticsearch on ClickBench, but well behind ClickHouse.

| | |
|---|---|
| **Beats** | Elasticsearch 9 from Elastic's apt repository on ClickBench's analytical queries; ClickHouse and DuckDB over Parquet, against which Parseable calls itself a top performer |
| **Claimed result** | Docs: "Parseable is a top performer on the ClickBench"; blog (March 2025): "ParseableDB now ranks among the fastest databases on ClickBench". Earlier README: "When compared with Elastic, Parseable uses ~80% lesser memory and ~50% lesser CPU, while offering a better ingestion rate", with no published test. ClickBench c6a.metal, Parseable (2026-08-27) vs Elasticsearch (2026-11-09): load 1959 s vs 8610 s, data 14004905018 vs 80086782361 bytes. Over the 42 queries both answer, Parseable is 2.57x faster hot and 2.19x faster cold by ClickBench's geometric mean of (10 ms + time) ratios, 72.77 vs 828.01 s summed hot, faster on 29 of 42 hot queries (derived from page data). Against ClickHouse (2026-12-09) on the same machine: 75.11 vs 2.13 s summed hot, 24.4x slower hot and 1.94x slower cold by geometric mean (derived from page data); against DuckDB over the partitioned Parquet files (2026-11-10): 5.9x slower hot and 3.0x slower cold (derived from page data). On c6a.4xlarge: 29.58 s summed hot against DuckDB's 32.17 s on partitioned Parquet (1.02x slower by geometric mean), ClickHouse 9.23 s (4.1x slower hot, 1.15x faster cold by geometric mean), and the September 2025 Elasticsearch run 459.73 s (7.2x slower than Parseable hot by geometric mean) (derived from page data). |
| **Workload** | ClickBench: the 100-million-row hits table, ingested into Parseable as JSON through its HTTP ingest API into a stream with a static schema (stored as partitioned Parquet on local disk in local-store mode), then 43 SQL queries, three runs each, the first after restarting the server and dropping the page cache, each sent through Parseable's HTTP query API and timed by wall clock. Elasticsearch runs the same queries hand-translated to its query DSL. Ratios are over the queries both systems answer; ClickBench's own ranking also penalises missing answers. |
| **Metric** | query time (cold and hot), load time, data size |
| **Hardware** | AWS c6a.metal (192 vCPU AMD EPYC) and c6a.4xlarge (16 vCPU, 32 GB), 500 GB gp2 |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Parseable OSS release binary (the entry's install script pins v3.0.0; the result files do not record the version), with P_EXECUTION_BATCH_SIZE set by core count; Elasticsearch 9.x from Elastic's apt repository; ClickHouse and DuckDB from their install scripts |
| **Measured** | 2026-08-27 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows; S3-compatible object storage as the backing store, or local disk |
| **Install** | curl -fsSL https://logg.ing/install-oss \| bash (Windows: the PowerShell installer in the README); see the installation guide for production deployments |
| **Links** | [repository](https://github.com/parseablehq/parseable) · [documentation](https://www.parseable.com/docs) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/parseable/results/20260827/c6a.metal.json) |

## Verdict

Against Elasticsearch the speed holds on ClickBench's independent harness: on the same c6a.metal, Parseable answered the 42 queries both systems run 2.6x faster hot and 2.2x faster cold by geometric mean (11x by summed hot time), and loaded the data 4.4x faster into a sixth of the space. Its own pitch, that it is "a top performer on the ClickBench", does not hold against the analytical engines it is listed beside: ClickHouse was 4.1x faster hot on a c6a.4xlarge and 24x faster on a c6a.metal, and DuckDB reading the same Parquet files was level on the smaller machine and 5.9x faster hot on the larger one.

**Why tier B:** ClickBench's scripts are public and its results carry the machine and date, but the Parseable entry and its tuning were submitted by Parseable, the result files do not record Parseable's version, and the Elasticsearch and Parseable runs are months apart. Parseable's own pages give no numbers of their own.

## Use it when

- You run aggregations and dashboards over large log volumes and want them faster and much smaller than in Elasticsearch: 2.6x faster hot and a sixth of the storage on ClickBench
- You want logs, metrics and traces on object storage with SQL and an observability UI in one binary

## Skip it when

- You need the fastest analytical engine: ClickHouse was 4x to 24x faster hot on the same machines
- Your data is already Parquet and you only need SQL: DuckDB over the same files matched or beat it
- You need full-text relevance search; Parseable's strength is SQL analytics, not ranked search

## How it is fast

Parseable converts incoming JSON or OpenTelemetry events to Arrow record batches, stages them in memory and on local disk, and writes them as compressed, time-partitioned Parquet files with a manifest, so queries run in Apache DataFusion as vectorised SQL scans that prune files by time and row group statistics. Against Elasticsearch, which answers analytical queries from per-document inverted indexes and doc values through a JSON DSL, columnar scans over a sixth of the bytes are what make aggregations cheaper; against ClickHouse or DuckDB it has no comparable advantage and pays for its general-purpose ingestion path and HTTP query API.

## What it costs

- Ingestion goes through an HTTP API that parses JSON into Arrow: loading the hits table took 1,959 s on c6a.metal against ClickHouse's 110 s
- AGPL-3.0 licence; Parseable also sells a cloud service and an enterprise build
- Queries go through an HTTP API that needs a time window and returns JSON, which adds overhead on small, fast queries

## Problems with the evidence

- Parseable's own pages make no measured speed claim beyond its ClickBench listing; its earlier memory and CPU comparison with Elastic was removed from the README in 2024 without a published test
- The ClickBench entry was submitted and tuned by Parseable (batch size chosen by core count) and runs Parseable in local-store mode on local disk, not on S3 as recommended for production
- Parseable's hot runs were 2.5x slower on the 192-vCPU c6a.metal than on the 16-vCPU c6a.4xlarge (75.11 vs 29.58 s summed), so its ranking depends heavily on the machine (derived from page data)
- Elasticsearch answers 42 of 43 queries and computes COUNT(DISTINCT) exactly with a scripted_metric, which is slow; the c6a.4xlarge Elasticsearch run is from September 2025 and is tagged no-cold
- Runs are months apart: Parseable August 2026, Elasticsearch November 2026, ClickHouse December 2026

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Parseable is a top performer on the ClickBench.
>
> — [parseable.com/docs/benchmarks](https://www.parseable.com/docs/benchmarks)

> ParseableDB now ranks among the fastest databases on ClickBench.
>
> — [parseable.com/blog/performance-is-table-stakes](https://www.parseable.com/blog/performance-is-table-stakes)

> When compared with Elastic, Parseable uses ~80% lesser memory and ~50% lesser CPU, while offering a better ingestion rate.
>
> — [github.com/parseablehq/parseable/blob/c0741f24cfe65d20b0ce36372289f…](https://github.com/parseablehq/parseable/blob/c0741f24cfe65d20b0ce36372289f662a4ee1404/README.md)

> "system": "Parseable (Parquet, partitioned)", "date": "2026-08-27", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/parseable/results/20260827/c6a.metal.json)

> "load_time": 1959, "data_size": 14004905018,
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/parseable/results/20260827/c6a.metal.json)

> "system": "Parseable (Parquet, partitioned)", "date": "2026-08-27", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/parseable/results/20260827/c6a.4xlarge.json)

> "system": "Elasticsearch", "date": "2026-11-09", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/elasticsearch/results/20261109/c6a.metal.json)

> "load_time": 8610, "data_size": 80086782361,
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/elasticsearch/results/20261109/c6a.metal.json)

> "date": "2025-09-08", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/elasticsearch/results/20250908/c6a.4xlarge.json)

> "tags": ["Java","search", "no-cold"],
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/elasticsearch/results/20250908/c6a.4xlarge.json)

> https://artifacts.elastic.co/packages/9.x/apt stable main
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/elasticsearch/install)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/clickhouse/results/20261209/c6a.metal.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/clickhouse/results/20261209/c6a.4xlarge.json)

> "system": "DuckDB (Parquet, partitioned)", "date": "2026-11-10", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/duckdb-parquet-partitioned/results/20261110/c6a.metal.json)

> "system": "DuckDB (Parquet, partitioned)", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/duckdb-parquet-partitioned/results/20261110/c6a.4xlarge.json)

> https://github.com/parseablehq/parseable/releases/download/v3.0.0/Parseable_OSS_x86_64-unknown-linux-gnu
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/parseable/install)

> nohup ./parseable local-store > parseable.log 2>&1 &
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/parseable/start)

> 2.a) True cold runs. Before each first run of each query, all operating system caches (page cache) and database caches (e.g. buffer pools) are cleared.
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/README.md)

> Instead, a `scripted_metric` collects the exact set of values
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/elasticsearch/README.md)

</details>
