# GreptimeDB (observability database for metrics, logs and traces)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust database for metrics, logs and traces on object storage; about 2x faster than Elasticsearch on JSONBench, but no longer first and behind ClickHouse.

| | |
|---|---|
| **Beats** | InfluxDB v2 on TSBS for metrics (Greptime's own test); Elasticsearch 9.5.6 and ClickHouse 26.10 on JSONBench's billion Bluesky JSON documents for logs |
| **Claimed result** | README: "JSONBench billion-record cold run: first place as of March 2025"; Greptime's post: "GreptimeDB ranked No.1 in 1 billion cold run". JSONBench, m6i.8xlarge, 1 billion documents, November 2026: per-query cold/best-hot seconds for GreptimeDB v1.3.0 are 1.662885/1.036056, 23.323107/18.824053, 2.269606/1.52274, 1.254067/0.370802 and 2.074326/1.279885, against Elasticsearch 9.5.6 at 2.154/0.618, 7.482/4.93, 5.876/14.213, 5.566/3.443 and 6.267/3.887, and ClickHouse 26.10.3.7 at 0.633/0.487, 7.463/7.135, 3.397/2.16, 1.212/0.751 and 1.187/0.814. That makes GreptimeDB 1.70x faster cold and 2.09x faster hot than Elasticsearch, slower on query 2, and 1.58x slower cold and 1.25x slower hot than ClickHouse, by JSONBench's geometric mean of (0.01 s + time) ratios (derived from page data). Total size 108322464568 bytes vs 384737949332 for Elasticsearch. Greptime vs InfluxDB v2 (TSBS, 103,680,000 rows): "GreptimeDB's write throughput is more than 2x that of InfluxDB" and heavy queries "being 2 to 11 times faster", while "For queries with smaller amounts of data, InfluxDB is slightly faster". |
| **Workload** | JSONBench: one billion Bluesky events as JSON, loaded with each system's own schema (GreptimeDB through its pipeline, which extracts kind, collection and operation into indexed tag columns and keeps the commit as JSON), then five aggregation queries, each run three times on the same m6i.8xlarge (32 vCPU, 128 GB); the first run counts as cold. TSBS (Greptime's test): the cpu-only use case, 103.68 million rows with 10 tags and 10 fields, written over InfluxDB line protocol, then the standard TSBS query types. |
| **Metric** | query time; write throughput (rows/s) |
| **Hardware** | JSONBench: AWS m6i.8xlarge (32 vCPU, 128 GB) with gp3 storage; TSBS: AWS c5d-series instances (details only in an image) |
| **OS** | Ubuntu 24.04 (JSONBench) |
| **Toolchain** | GreptimeDB v1.3.0 release binary; Elasticsearch 9.5.6; ClickHouse 26.10.3.7 (JSONBench); InfluxDB v2 (TSBS report) |
| **Measured** | 2026-11-02 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS (x86_64 and aarch64), Docker and Kubernetes; S3, GCS or Azure Blob as primary storage |
| **Install** | docker run greptime/greptimedb:latest standalone start, release binaries, or the Helm charts and operator for Kubernetes |
| **Links** | [repository](https://github.com/GreptimeTeam/greptimedb) · [documentation](https://docs.greptime.com/) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/greptimedb/results/20261102/m6i.8xlarge_bluesky_1000m.json) |

## Verdict

On JSONBench, run independently by ClickHouse, GreptimeDB 1.3 is 1.7x faster cold and 2.1x faster hot than Elasticsearch 9.5.6 by geometric mean and stores the data in under a third of the space, so the log-analytics speed claim holds against the JVM default. Its README's "first place" in the billion-document cold run has not: the same November 2026 batch has ClickHouse 26.10 1.58x faster cold and 1.25x faster hot, and GreptimeDB is counted among the systems that flatten documents, which JSONBench discourages. The InfluxDB comparison (2x writes, 2x to 11x on heavy queries) is first-party, against InfluxDB v2, with the figures in charts.

**Why tier B:** JSONBench's runs are scripted, launched from GitHub Actions on fresh m6i.8xlarge machines and collected by ClickHouse, independent of Greptime though run by a competitor; versions and machine are in each result file. The InfluxDB report is first-party, with its hardware and per-query numbers in images.

## Use it when

- You run analytical queries over large volumes of structured logs and want them faster and smaller than in Elasticsearch: 1.7x to 2.1x faster on JSONBench in under a third of the storage
- You want metrics, logs and traces in one database on object storage, queried with SQL and PromQL
- You are hitting InfluxDB 2's limits on high-cardinality writes, where Greptime's test had InfluxDB 2 fail to ingest 1.15 billion rows

## Skip it when

- You need the fastest JSON analytics engine: ClickHouse was 1.25x to 1.58x faster in the same JSONBench batch and 3x faster a month later
- You need to keep the original documents intact or query arbitrary nested fields with indexes: JSONBench counts GreptimeDB as flattening, and its JSON2 type has no subpath index options
- You are on InfluxDB 3, which Greptime's comparison did not test

## How it is fast

Built on Apache DataFusion and Arrow with its own LSM-style storage engine (mito) writing Parquet to object storage: data is sorted by tag columns and time, so time-range and tag filters prune whole files and row groups through inverted, skipping and full-text indexes before decoding. For JSON logs its ingestion pipeline extracts chosen fields into typed, indexed columns at write time, which is where much of its lead over Elasticsearch's per-document storage comes from, and what JSONBench counts as flattening.

## What it costs

- Indexes have to be chosen per column (inverted, skipping or full-text); unindexed tag filters fall back to scans
- Deduplication by primary key on by default; append-only tables are needed to skip it for immutable logs
- Some features, such as parts of the cluster management, are in an enterprise edition under a separate licence

## Problems with the evidence

- The "first place" claim refers to a March 2025 run (a v0.13 nightly); it still sits in the README though newer systems and versions have overtaken it
- JSONBench gives GreptimeDB retains_structure "no": its pipeline extracts fields into tag columns at ingestion, a grey zone JSONBench discourages; Elasticsearch here keeps the source documents
- JSONBench is run by ClickHouse, a competitor of both GreptimeDB and Elasticsearch, with each system at its defaults
- On query 2 Elasticsearch was 3.8x faster than GreptimeDB hot (derived from page data), and GreptimeDB's cold and hot runs are within 2x, so much of its time is computation rather than I/O
- The InfluxDB comparison (August 2024) is against InfluxDB v2 on Greptime's fork of TSBS; its hardware table and per-query results are images

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> * [JSONBench billion-record cold run: first place as of March 2025](https://greptime.com/blogs/2025-03-18-jsonbench-greptimedb-performance)
>
> — [github.com/GreptimeTeam/greptimedb/blob/c757d00c8b44ce4a992378a4bde…](https://github.com/GreptimeTeam/greptimedb/blob/c757d00c8b44ce4a992378a4bde754980f64f9b8/README.md)

> In terms of query speed, GreptimeDB ranked No.1 in 1 billion cold run
>
> — [greptime.com/blogs/2025-03-18-jsonbench-greptimedb-performance](https://greptime.com/blogs/2025-03-18-jsonbench-greptimedb-performance)

> "retains_structure": "no",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/greptimedb/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> "version": "v1.3.0",   "os": "Ubuntu 24.04",   "date": "2026-11-02",   "machine": "m6i.8xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/greptimedb/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> "total_size": 108322464568,   "result": [     [1.662885, 1.036056, 1.051603],     [23.323107, 18.824053, 19.84297],     [2.269606, 1.5416, 1.52274],     [1.254067, 0.392994, 0.370802],     [2.074326, 1.288091, 1.279885]   ]
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/greptimedb/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> "version": "9.5.6",   "os": "Ubuntu 24.04",   "date": "2026-11-02",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/elasticsearch/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> "total_size": 384737949332,   "result": [     [2.154, 0.653, 0.618],     [7.482, 4.973, 4.93],     [5.876, 14.442, 14.213],     [5.566, 3.533, 3.443],     [6.267, 3.887, 3.906]
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/elasticsearch/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> [0.633, 0.487, 0.508],     [7.463, 7.136, 7.135],     [3.397, 2.16, 2.207],     [1.212, 0.776, 0.751],     [1.187, 0.826, 0.814]
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/clickhouse/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> "version": "26.10.3.7",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/clickhouse/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> In the scope of JSONBench, we generally discourage flattening.
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/README.md)

> Because the version of InfluxDB 3.x is not stable yet , our test is based on InfluxDB v2.
>
> — [greptime.com/blogs/2024-08-07-performance-benchmark](https://greptime.com/blogs/2024-08-07-performance-benchmark)

> GreptimeDB's write throughput is more than 2x that of InfluxDB.
>
> — [greptime.com/blogs/2024-08-07-performance-benchmark](https://greptime.com/blogs/2024-08-07-performance-benchmark)

> GreptimeDB demonstrates significant query performance advantages, being 2 to 11 times faster
>
> — [greptime.com/blogs/2024-08-07-performance-benchmark](https://greptime.com/blogs/2024-08-07-performance-benchmark)

> For queries with smaller amounts of data, InfluxDB is slightly faster, but GreptimeDB remains competitive.
>
> — [greptime.com/blogs/2024-08-07-performance-benchmark](https://greptime.com/blogs/2024-08-07-performance-benchmark)

> The generated data exceeds 100 million rows (a total of 103,680,000 rows)
>
> — [greptime.com/blogs/2024-08-07-performance-benchmark](https://greptime.com/blogs/2024-08-07-performance-benchmark)

> the open-source version of InfluxDB can't handle such scenarios
>
> — [greptime.com/blogs/2024-08-07-performance-benchmark](https://greptime.com/blogs/2024-08-07-performance-benchmark)

</details>
