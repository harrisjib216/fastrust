# Databend (cloud data warehouse)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust cloud data warehouse on object storage; its 1.25x-faster-than-Snowflake claim is a 2024 first-party TPC-H run, and independent runs have it well behind ClickHouse.

| | |
|---|---|
| **Beats** | Snowflake on a Small warehouse in AWS us-east-2 (Databend's own TPC-H SF100 and ingestion tests, January and March 2024); ClickHouse and Snowflake on ClickBench and JSONBench |
| **Claimed result** | README: TPC-H SF100 vs. Snowflake "1.25× faster, ~60% lower cost" and data ingestion vs. Snowflake "5.15× faster, 91% lower cost". Databend's TPC-H page, Small warehouses ($4/hour Snowflake, $2/hour Databend Cloud): cold total Snowflake 207s vs Databend 166s, hot 138s vs 124s, with Snowflake faster on Q17 (5.363 vs 14.315 s cold); ingestion of the ClickBench hits table 51m 17s vs 9m 58s. That is 1.25x cold, 1.11x hot and 5.15x on hits ingestion (derived from page data). ClickBench, c6a.4xlarge, Databend v0.9.53-nightly (run 2026-09-26): load 383 s and 20916845041 bytes vs ClickHouse's 165 s and 9423990782 bytes. It is 3.13x slower hot and 1.69x slower cold than ClickHouse (2026-12-08) and 2.73x faster hot than Snowflake Gen2 Small, by ClickBench's per-query geometric mean (derived from page data). JSONBench, m6i.8xlarge, one billion documents, Databend 1.2.881: 196.999 to 199.055 s cold on each of the five queries, against 0.633 to 7.463 s for ClickHouse 26.10.3.7. |
| **Workload** | Databend's tests: TPC-H-derived 22 queries at SF100 (600 million rows, 100 GB) loaded from S3, run once cold after a warehouse suspend/resume and once hot; COPY INTO loading of TPC-H and of ClickBench's 76 GB, 105-column hits table. ClickBench: 43 analytical queries over the 100-million-row hits table, three runs each, first cold. JSONBench: five aggregation queries over one billion Bluesky JSON events. |
| **Metric** | query time; load time |
| **Hardware** | Databend Cloud and Snowflake Small warehouses (16 vCPU per the ingestion page) in AWS us-east-2; ClickBench: AWS c6a.4xlarge (16 vCPU, 32 GB); JSONBench: AWS m6i.8xlarge (32 vCPU, 128 GB) |
| **Toolchain** | Databend Cloud as of early 2024; ClickBench: the databend-v0.9.53-nightly musl release binary; JSONBench: Databend 1.2.881 release |
| **Measured** | 2024-01 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (x86_64 and aarch64) and macOS; self-hosted with S3-compatible or local storage, Docker, Kubernetes; the managed Databend Cloud |
| **Install** | Release tarballs (databend-query and databend-meta), docker run -d -p 127.0.0.1:8000:8000 datafuselabs/databend, or Databend Cloud |
| **Links** | [repository](https://github.com/databendlabs/databend) · [documentation](https://docs.databend.com/) · [benchmark](https://docs.databend.com/guides/benchmark/tpch) |

## Verdict

The README's "1.25x faster than Snowflake" is Databend Cloud's own TPC-H SF100 cold run from January 2024 (166 s vs 207 s); hot it was 1.11x, and Snowflake won 4 of 22 queries cold, by 2.7x on Q17. The 5.15x is ingestion time for one wide table, not query speed. The independent ClickBench runs don't help much: they still install a February 2023 nightly, which is 2.7x faster than Snowflake hot but 3.1x slower than ClickHouse, and JSONBench's run of the current 1.2.881 took about 200 s for every query where ClickHouse and Elasticsearch took seconds.

**Why tier C:** The claim is first-party, run on the managed Databend Cloud with the SQL published but no harness, dates or repetitions stated beyond cold and hot totals. ClickBench and JSONBench are independent and scripted, but ClickBench pins a 2023 build.

## Use it when

- You want a Snowflake-style warehouse (separate storage and compute on S3) that you can self-host or run more cheaply, where Databend's own tests show similar TPC-H times at half the hourly price
- Bulk loading wide files from object storage is a bottleneck: it loaded ClickBench's hits table 5.15x faster than Snowflake in its test

## Skip it when

- You need the fastest single-node analytics: ClickHouse was 3.1x faster hot on ClickBench, and on JSONBench Databend 1.2.881 took about 200 s per query against seconds for ClickHouse and Elasticsearch
- Your workload resembles TPC-H Q17 or Q19 (correlated subqueries, complex predicates), where Snowflake was faster in Databend's own run

## How it is fast

A vectorized, columnar SQL engine (its own fork of Arrow-style columns, with a ClickHouse-like expression framework) over its own Fuse table format on object storage: blocks carry min/max, bloom and inverted indexes so scans prune segments and blocks before fetching them, and compute nodes cache hot data on local disk. Loading is fast because COPY INTO parses files in parallel straight into compressed blocks; queries pay object-storage latency on a cold cache.

## What it costs

- A small set of enterprise features in the same repository is under the Elastic License 2.0 and needs a paid key; the databend-query-oss and databend-meta-oss binaries leave them out and are Apache-2.0 only
- Cold queries pay object-storage latency: on ClickBench its cold runs were 4.4x its hot runs (derived from page data)
- Needs a separate meta service (databend-meta) besides the query nodes, even for a single node

## Problems with the evidence

- The Snowflake comparison was run by Databend Labs on its managed Databend Cloud in January (TPC-H) and March (ingestion) 2024; the README added it in October 2026 without dates
- One cold and one hot pass, no repetitions or variance; Snowflake's cold run is after a warehouse suspend/resume, which doesn't necessarily clear its remote cache the same way
- ClickBench still installs databend-v0.9.53-nightly, tagged in February 2023, so its Databend numbers are of a build almost four years old; ClickBench also tags Snowflake no-cold, so only hot runs compare
- JSONBench's Databend run took 165 to 199 s on all five queries, a flat profile that points to each query re-reading the whole document column rather than to typical performance

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Published results on Databend Cloud with default settings. Each page includes the SQL to reproduce it.
>
> — [github.com/databendlabs/databend/blob/aa008bb9ebbdbf09fd210b0f90879…](https://github.com/databendlabs/databend/blob/aa008bb9ebbdbf09fd210b0f908793f2c80ebf42/README.md)

> | [TPC-H SF100 vs. Snowflake](https://docs.databend.com/guides/benchmark/tpch) | 1.25× faster, ~60% lower cost |
>
> — [github.com/databendlabs/databend/blob/aa008bb9ebbdbf09fd210b0f90879…](https://github.com/databendlabs/databend/blob/aa008bb9ebbdbf09fd210b0f908793f2c80ebf42/README.md)

> | [Data ingestion vs. Snowflake](https://docs.databend.com/guides/benchmark/data-ingest) | 5.15× faster, 91% lower cost |
>
> — [github.com/databendlabs/databend/blob/aa008bb9ebbdbf09fd210b0f90879…](https://github.com/databendlabs/databend/blob/aa008bb9ebbdbf09fd210b0f908793f2c80ebf42/README.md)

> Query Snowflake(Total 207s, Cost $0.23) Databend Cloud(Total 166s, Cost $0.09)
>
> — [docs.databend.com/guides/benchmark/tpch](https://docs.databend.com/guides/benchmark/tpch)

> Query Snowflake (Total 138s, Cost $0.15) Databend Cloud (Total 124s, Cost $0.07)
>
> — [docs.databend.com/guides/benchmark/tpch](https://docs.databend.com/guides/benchmark/tpch)

> TPC-H 17 5.363 14.315
>
> — [docs.databend.com/guides/benchmark/tpch](https://docs.databend.com/guides/benchmark/tpch)

> Warehouse Size Small Small Price $4/hour $2/hour
>
> — [docs.databend.com/guides/benchmark/tpch](https://docs.databend.com/guides/benchmark/tpch)

> Cold Run: The data warehouse was suspended and resumed before executing the queries.
>
> — [docs.databend.com/guides/benchmark/tpch](https://docs.databend.com/guides/benchmark/tpch)

> Total Time 51m 17s 9m 58s
>
> — [docs.databend.com/guides/benchmark/data-ingest](https://docs.databend.com/guides/benchmark/data-ingest)

> tarball="databend-v0.9.53-nightly-${arch}-unknown-linux-musl.tar.gz"
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/databend/install)

> "date": "2026-09-26",       "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/databend/results/20260926/c6a.4xlarge.json)

> "load_time": 383,       "data_size": 20916845041,
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/databend/results/20260926/c6a.4xlarge.json)

> "load_time": 165,     "data_size": 9423990782,
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/clickhouse/results/20261208/c6a.4xlarge.json)

> "tags": ["managed", "column-oriented", "no-cold"],
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/snowflake/results/20260727/s_gen2.json)

> "version": "1.2.881",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/databend/results/20261103/m6i.8xlarge_bluesky_1000m.json)

> [196.999, 164.766, 195.049],     [199.055, 170.603, 191.329],     [197.44, 169.657, 195.022],     [197.809, 169.634, 194.725],     [197.823, 166.386, 194.985]
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/databend/results/20261103/m6i.8xlarge_bluesky_1000m.json)

> [0.633, 0.487, 0.508],     [7.463, 7.136, 7.135],
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/clickhouse/results/20261102/m6i.8xlarge_bluesky_1000m.json)

> "version": "26.10.3.7",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/json/clickhouse/results/20261102/m6i.8xlarge_bluesky_1000m.json)

</details>
