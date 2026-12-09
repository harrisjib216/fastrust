# Quickwit (log search engine on object storage)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Log search engine on tantivy that searches straight from object storage; far faster than Loki on keyword search in its own test, level with Elasticsearch on ClickBench.

| | |
|---|---|
| **Beats** | Grafana Loki 2.9 on Google Cloud Storage for log search (Quickwit's own test), and Elasticsearch 9 from Elastic's apt repository on ClickBench's analytical queries |
| **Claimed result** | README: "We estimate that Quickwit can be up to 10x cheaper on average than Elastic" (cost, no speed figure). Quickwit vs Loki 2.9 (one n2-standard-16, both on GCS with caches off): ingestion 123 min vs 55 min; search for `queen` 0.6 s vs 9.3 s, CPU 2.7 s vs 146 s; search on the region label 0.6 s vs 1.0 s; log volume over all data 2.1 s vs 90 s (x42), for `queen` 0.4 s vs 565 s (x11,423). ClickBench, c6a.metal, Quickwit v0.9.0-rc (2026-05-09) vs Elasticsearch 9 (2026-11-09): load 2458 s vs 8610 s, data 74442146552 vs 80086782361 bytes. Quickwit is 1.20x faster hot and 1.24x slower cold by ClickBench's per-query geometric mean, faster on 26 of 42 queries hot, and answers 32 of 43 queries to Elasticsearch's 42, and on c6a.4xlarge against the September 2025 Elasticsearch run it is 1.07x faster hot and 1.74x slower cold (derived from page data). |
| **Workload** | Loki test: 243.5 million generated JSON logs (212 GB, Elastic integration corpus) ingested from GCS-backed storage; queries for the last 100 logs and log volume per level, matching all logs, a keyword present in 3% of logs, a label, or both; 10 runs each, averaged. ClickBench: the 43 analytical queries over the 100-million-row hits table, hand-translated to Elasticsearch query DSL for both engines, three runs each (first cold), timed by the engines' own took field. |
| **Metric** | query latency and CPU time; ingestion time |
| **Hardware** | Loki test: GCP n2-standard-16 (Intel Cascade Lake, 16 vCPU, 64 GB). ClickBench: AWS c6a.metal (192 vCPU AMD EPYC) and c6a.4xlarge (16 vCPU) |
| **Toolchain** | Quickwit nightly build of May 2024 (Loki test) and the quickwit/quickwit:v0.9.0-rc Docker image (ClickBench); Loki 2.9; Elasticsearch 9.x from Elastic's apt repository |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS (x86_64 and aarch64); Docker, Kubernetes (Helm) and AWS Lambda; indexes on S3, GCS, Azure or local disk |
| **Install** | Release binaries (see quickwit.io/docs/get-started/installation), or docker run quickwit/quickwit |
| **Links** | [repository](https://github.com/quickwit-oss/quickwit) · [documentation](https://quickwit.io/docs) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/quickwit/results/20260509/c6a.metal.json) |

## Verdict

Against Loki the claim holds on its own terms: in Quickwit's 2024 test a keyword search over 243 million logs took 0.6 s against 9.3 s and log-volume queries were 42x to 11,000x faster, while Quickwit indexed 2.2x slower. That is a first-party test against Loki 2.9 whose benchmark repository is gone. Against Elasticsearch, the comparison its README invites (in cost, not speed), ClickBench's independent runs put them roughly level: Quickwit v0.9 was 1.20x faster hot and 1.24x slower cold by geometric mean, loaded 3.5x faster, and couldn't express 11 of the 43 queries.

**Why tier B:** The Elasticsearch numbers are from ClickBench, whose scripts are public and whose Quickwit entry was written by ClickHouse's CTO, independent of Quickwit; hardware is stated, versions only as v0.9.0-rc and Elastic's 9.x repository. The Loki comparison is first-party, with versions and the machine stated but its configuration repository no longer public.

## Use it when

- You search large log volumes on object storage for keywords or phrases that labels can't narrow, where the Loki test showed 15x lower latency and 54x less CPU
- You want an Elasticsearch-compatible search API on cheap storage and can accept similar query speed
- Indexing throughput per node matters more than against Loki: on ClickBench it loaded the hits table 3.5x faster than Elasticsearch

## Skip it when

- You need the fastest ingestion into object storage: Loki ingested the same logs in 55 minutes against Quickwit's 123, with 80% less CPU
- Your queries need SQL or aggregations Quickwit's DSL lacks: 11 of ClickBench's 43 queries couldn't be expressed
- You expect it to answer analytical queries faster than Elasticsearch: on ClickBench it was ahead hot but behind cold

## How it is fast

Built on tantivy, it keeps an inverted index and columnar fast fields per immutable split on object storage, plus a small hotcache footer so a searcher can open a split with a handful of ranged GETs instead of downloading it. Searchers are stateless and fetch only the posting lists and columns a query touches, in parallel. Against Loki, which indexes only labels and scans compressed chunks for everything else, an inverted index turns a full scan into a lookup; against Elasticsearch, the gain is mostly in cost and indexing, not query speed.

## What it costs

- Indexing costs more CPU than Loki's label-only approach (about 80% more in the Loki test)
- Search latency on object storage is bounded by GET latency: sub-second needs the split hotcache kept in memory
- No SQL, no updates or deletes of individual documents, and a narrower aggregation set than Elasticsearch

## Problems with the evidence

- The Loki comparison was run by Quickwit's team on a Quickwit nightly against Loki 2.9; Loki 3 added bloom filters and structured metadata since, and the post's benchmark repository (quickwit-oss/benchmarks) is no longer public
- Loki was configured with region and level labels only; the post notes that the label-filtered queries are far closer (0.6 s vs 1.0 s)
- The ClickBench runs are six months apart (Quickwit May 2026, Elasticsearch November 2026), and Quickwit's run used a v0.9 release candidate because 0.8.2 lacked cardinality and wildcard
- On ClickBench Elasticsearch computes eight COUNT(DISTINCT) queries exactly through scripted_metric while Quickwit uses its cardinality aggregation; queries Quickwit can't express are scored with ClickBench's missing-result penalty
- Quickwit has been part of Datadog since 2025; development continues in the open repository

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> We estimate that Quickwit can be up to 10x cheaper on average than Elastic.
>
> — [github.com/quickwit-oss/quickwit/blob/770ef39770f15866c1c0fee0b20a4…](https://github.com/quickwit-oss/quickwit/blob/770ef39770f15866c1c0fee0b20a41cb382c15d0/README.md)

> Loki 2.9 was used and configured to optimize for various parameters such as chunk_encoding: snappy and remove ingestion limits.
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> Quickwit latest build was used, it contains some performance optimizations that will be available in the next release in June.
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> Both engines were configured to use Google Cloud Storage, with all internal caching disabled to ensure a fair comparison.
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> We used one instance n2-standard-16, the CPU is an Intel Cascade Lake (x86/64) with 16 vCPUs and 64GB of memory.
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> The dataset contains the first 200 files (generated-logs-v1-*), totaling approximately 212.40 GB across 243,527,673 logs.
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> Ingestion time (min) 123 (+123%) 55 Mean vCPU 2.2 2.75 Total CPU time (min) ~270 (+80%) ~151
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> Latency (s) 0.6s 9.3s (+1,425%) CPU Time (s) 2.7s 146s (+5,270%)
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> Latency (s) 0.6s 1.0s (+74%)
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> All dataset Latency (s) 2.1s 90s (x42) CPU Time (s) 22s 1,160s (x51)
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> Latency (s) 0.4s 565s (x11,423)
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> As expected, Quickwit is slower at indexing and consumes about 80% more CPU resources.
>
> — [quickwit.io/blog/benchmarking-quickwit-loki](https://quickwit.io/blog/benchmarking-quickwit-loki)

> "system": "Quickwit",     "date": "2026-05-09",     "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/quickwit/results/20260509/c6a.metal.json)

> "load_time": 2458,     "data_size": 74442146552,
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/quickwit/results/20260509/c6a.metal.json)

> "system": "Elasticsearch",       "date": "2026-11-09",       "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/elasticsearch/results/20261109/c6a.metal.json)

> "load_time": 8610,       "data_size": 80086782361,
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/elasticsearch/results/20261109/c6a.metal.json)

> - Single-node Quickwit **v0.9.0-rc** (Docker `quickwit/quickwit:v0.9.0-rc`).
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/quickwit/README.md)

> - Timing is taken from the `took` field returned by Quickwit (milliseconds, engine-internal). - Queries that are not expressible in Quickwit's DSL are recorded as `null`.
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/quickwit/README.md)

> Instead, a `scripted_metric` collects the exact set of values
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/elasticsearch/README.md)

</details>
