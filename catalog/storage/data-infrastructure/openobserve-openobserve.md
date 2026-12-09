# OpenObserve (logs, metrics and traces platform)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> Rust observability backend on Parquet and object storage; its own 1.1 TB test shows 8x better compression and 4-32x faster aggregations than Elasticsearch, not the README's 140x.

| | |
|---|---|
| **Beats** | Elasticsearch 8.19 with default dynamic mapping, fed the same Fluent Bit log stream |
| **Claimed result** | 1.1 TB synthetic Kubernetes logs: compression 9.5x vs 1.14x, stored on disk 118 GB vs 375 GB, RAM at peak ingestion 1.9 GB vs 19 GB; ingestion ~94,900 events/s on 8 vCPU vs ~71,300 on 16 vCPU; queries (Elasticsearch on 16 vCPU, OpenObserve on 8): high-cardinality aggregation 951 vs 21,239 ms cold and 678 vs 21,590 ms warm (31.8x), full-text 'failed' 30 vs 748 ms cold, namespace filter 38 vs 5,549 ms cold but 32 vs 46 ms warm, COUNT(*) 55 vs 35 ms (ES 1.6x faster). README: '140x lower storage cost'; the post's own storage-cost calculation: 87x cheaper |
| **Workload** | A Python generator writes Kubernetes-format JSON logs (seed 42) that Fluent Bit ships to both systems at once; storage, CPU and RAM are read during ingestion of 1,122 GB, then a longer run measures ingestion rate, then 15 queries (filters, full-text, aggregations, combined, count) run cold and warm. |
| **Metric** | compression, RAM, CPU, ingestion rate and query latency |
| **Hardware** | AWS r7gd.2xlarge (8 vCPU, 64 GB, 474 GB NVMe) for both in the storage phase; Elasticsearch moved to m7gd.4xlarge (16 vCPU) for ingestion speed and queries |
| **Toolchain** | OpenObserve v0.90.3 Enterprise; Elasticsearch 8.19.16 |
| **Measured** | 2026-06-03 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows; Docker and Kubernetes |
| **Install** | Single binary or Docker image public.ecr.aws/zinclabs/openobserve, or the Helm charts for HA |
| **Links** | [repository](https://github.com/openobserve/openobserve) · [documentation](https://openobserve.ai/docs/) · [benchmark](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md) |

## Verdict

OpenObserve's own 1.1 TB benchmark backs a real gap: 9.5x vs 1.14x compression, 10x less RAM while ingesting, and 14 of 15 queries faster with OpenObserve on half Elasticsearch's CPU (aggregations 4-32x, warm full-text search 5-17x). But the README's '140x lower storage cost' is a pricing figure, not a measurement (the post's own S3-vs-replicated-EBS calculation gives 87x, and stored bytes differ 3.2x), the headline 146x query result is a single cold-cache run whose warm time is 1.4x, and simple warm filters gain only 1.3-2.1x. Elasticsearch rejected 62% of documents on dynamic-mapping conflicts, OpenObserve ran the Enterprise build, and Elasticsearch still wins COUNT(*).

**Why tier C:** Vendor-run; instance types, versions, dataset generator and the reproduction repository are published, but the Elasticsearch side was left on default mappings, hardware changed between phases, and each query result is a single cold and warm run.

## Use it when

- Log analytics dominated by aggregations, dashboards and full-text filters over large volumes
- Cost-sensitive retention where object storage replaces replicated block storage
- Schemas that drift (Kubernetes labels), which Elasticsearch's dynamic mapping rejects

## Skip it when

- Workloads built on Elasticsearch's query DSL, plugins or relevance tuning
- Mostly point counts and small hot filters, where the gap is small or Elasticsearch wins

## How it is fast

Logs land in compressed columnar Parquet files on local disk or S3 and are queried with Apache DataFusion, so aggregations read only the needed columns; schemas evolve per field instead of being fixed by Elasticsearch's first-seen mapping, and there is no JVM heap to size.

## What it costs

- AGPL licensing for the open-source edition
- Younger query engine and ecosystem than Elasticsearch/Kibana

## Problems with the evidence

- Elasticsearch ran with default dynamic mapping and dropped 62% of documents in the storage phase
- The 140x and 87x are cost calculations assuming 3x-replicated EBS for Elasticsearch against single-copy S3
- OpenObserve held about 30% more documents during the query phase
- The tested build is OpenObserve Enterprise v0.90.3

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> | **140x lower storage cost** | Parquet columnar storage + S3-native architecture dramatically reduce costs vs Elasticsearch |
>
> — [github.com/openobserve/openobserve/blob/38bdef3064f2981394be85bf727…](https://github.com/openobserve/openobserve/blob/38bdef3064f2981394be85bf727695b57ec102f1/README.md)

> | **High performance** | Better query performance than Elasticsearch on a quarter of the hardware |
>
> — [github.com/openobserve/openobserve/blob/38bdef3064f2981394be85bf727…](https://github.com/openobserve/openobserve/blob/38bdef3064f2981394be85bf727695b57ec102f1/README.md)

> Published: 2026-06-03
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | bench-elasticsearch | Elasticsearch 8.19       | r7gd.2xlarge | 8 / 64 GB  | 474 GB NVMe |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Docs accepted          | 487 million (38%)     | 1.27 billion (100%)                      | | Docs dropped           | 780 million (62%)     | 0                                        |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Stored on disk         | 375 GB                | 118 GB                                   | | True compression ratio | 1.14x                 | 9.5x                                     |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> OpenObserve used 1.9 GB of RAM at peak ingestion. Elasticsearch consumed 19 GB, 10x more on the same 64 GB machine.
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> For this test, Elasticsearch was deliberately given an advantage: it ran on an `m7gd.4xlarge` (16 vCPU, 64 GB RAM, 950 GB NVMe). OpenObserve remained on the original `r7gd.2xlarge` (8 vCPU, 64 GB RAM, 474 GB NVMe).
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Ingestion speed      | \~71,300 events/sec (16 vCPU) | **\~94,900 events/sec (8 vCPU)**      |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> OpenObserve also held more data: 1.71 billion documents against Elasticsearch's 1.32 billion, so it scanned roughly 30% more rows per query.
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | OpenObserve   | v0.90.3 Enterprise, r7gd.2xlarge (8 vCPU, 64 GB RAM, 474 GB NVMe)   |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Elasticsearch | v8.19.16, m7gd.4xlarge (16 vCPU, 64 GB RAM, 950 GB NVMe)            |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Q01 Filter-Namespace | Simple Filter    | 5,549ms  | 38ms    | ✅ O2 146x     | 46ms     | 32ms    | ✅ O2 1.4x      |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Q06 FTS-Failed       | Full Text Search | 748ms    | 30ms    | ✅ O2 24.9x    | 498ms    | 30ms    | ✅ O2 16.6x     |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Q11 Agg-Host         | Aggregation      | 21,239ms | 951ms   | ✅ O2 22.3x    | 21,590ms | 678ms   | ✅ O2 **31.8x** |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Q14 Count-All        | Heavy            | 35ms     | 55ms    | ✅ **ES 1.6x** | 36ms     | 54ms    | ✅ **ES 1.5x**  |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> - Elasticsearch: HA mode with 1 primary \+ 2 replicas \= 3x replication on EBS (`$0.08/GB/month`)
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> | Cost ratio             | baseline      | **87x cheaper** |
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

> Total raw data sent: **1,122 GB (\~1.1 TB)**.
>
> — [openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md](https://openobserve.ai/blog/elasticsearch-openobserve-benchmarking.md)

</details>
