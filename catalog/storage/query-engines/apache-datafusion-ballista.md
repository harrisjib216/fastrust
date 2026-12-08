# Ballista (distributed DataFusion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Distributed SQL engine that runs DataFusion plans across a cluster; its 2.3x-3.6x over Spark is first-party, against Spark 4.1.3 run separately.

| | |
|---|---|
| **Beats** | Apache Spark 4.1.3 (vanilla apache/spark:4.1.3 image) on the same Kubernetes cluster shape, run earlier with separate scripts |
| **Claimed result** | README: "Ballista is **2.3x faster than Spark** in staged mode and **3.6x faster** in pipelined mode" on a 1 TB TPC-H-derived benchmark. Benchmarking page, 22 queries at 1 TB, mean of 2 iterations including the cold first one: Ballista staged 389.42 s, Ballista pipelined 252.88 s, DataFusion Distributed 326.04 s, Spark 4.1.3 898.17 s, Spark 4.1.3 + Comet 1.1.0 455.09 s, Trino 483 411.62 s. Staged Ballista is 2.31x faster than Spark, 1.17x faster than Spark with Comet and 1.06x faster than Trino; pipelined is 3.55x faster than Spark (derived from page data) |
| **Workload** | 22 TPC-H-derived queries over 1 TB of Parquet in S3, partitioned lineitem, on Kubernetes with 32 executors of 8 vCPUs; each query run twice and the mean reported, including the cold first run (Trino and DataFusion Distributed: mean of 3 after a warm-up). |
| **Metric** | query time (total of 22 queries) |
| **Hardware** | AWS Kubernetes nodes, a mix of r6i.24xlarge (96 vCPU, 768 GiB) and r6i.16xlarge (64 vCPU, 512 GiB), EBS only; executor pods of 8 vCPU with 64 GiB (Ballista) or 64 GiB plus 10 GiB overhead (Spark) |
| **Toolchain** | Ballista 56.0.0 (commit 40a6197a) on DataFusion 56.0.0; Spark 4.1.3 from the apache/spark:4.1.3 image |
| **Measured** | 2026-11-29 |
| **Last commit** | 2026-12-08 |
| **Platforms** | portable Rust (MSRV 1.95); scheduler and executor binaries and Docker images, Kubernetes deployment; Python client |
| **Install** | cargo add ballista (56.0.0) |
| **Links** | [repository](https://github.com/apache/datafusion-ballista) · [documentation](https://docs.rs/ballista) · [benchmark](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/index.md) |

## Verdict

On its own 1 TB TPC-H-derived run, Ballista 56.0.0 totals 389.42 s in the default staged mode and 252.88 s pipelined, against 898.17 s for Spark 4.1.3: the README's 2.3x and 3.6x. But the Spark column comes from an earlier run with different scripts and its own wording of the queries, and Spark 4.1.3 is the release with the slower default S3 reader, which Comet's maintainers measured costing Spark about a third more time on a similar cluster. In the same table, staged Ballista is only 1.06x faster than Trino and 1.17x faster than Spark with Comet (derived from page data).

**Why tier C:** First-party. The Ballista runs use public scripts, pinned commits and stated cluster settings, with per-query JSON in the repository, but the Spark, Comet and Trino runs used proprietary scripts and cannot be reproduced exactly from it.

## Use it when

- You already use DataFusion and need the same plans to run across a cluster, from Rust
- Batch SQL over terabytes of Parquet where you would otherwise stand up Spark, and you control the SQL rather than needing Spark's APIs
- Interactive queries on a cluster, where pipelined mode avoided shuffle files and was the fastest engine in the table

## Skip it when

- You need Spark's DataFrame API, UDF ecosystem or exact semantics: Comet or Sail keep Spark code running
- You need the most proven distributed engine: Trino and Spark have far larger deployments, and Trino was within 6% of staged Ballista here

## How it is fast

Ballista schedules DataFusion physical plans across executors, so every task runs DataFusion's vectorized Rust operators on Arrow batches with no JVM. In the default staged mode it splits plans at shuffle boundaries like Spark, with adaptive query execution; in pipelined mode it schedules all stages at once and streams Arrow record batches between them over Arrow Flight instead of writing shuffle files.

## What it costs

- Pipelined mode keeps every stage's tasks running at once, which needs enough executor slots and gives up adaptive query execution
- A smaller ecosystem and fewer operational tools than Spark or Trino
- Releases follow DataFusion's major versions, about every two months

## Problems with the evidence

- The Spark, Comet and Trino numbers come from an earlier run with proprietary scripts and their own phrasing of the queries, as the benchmarking page says
- Spark 4.1.3 defaults to the classic S3A input stream; on a similar r6i cluster, Comet's maintainers measured Spark 4.2.0 at 994 s against 1,336 s for 4.1.3 on TPC-DS at 1 TB, so a current Spark would narrow Ballista's lead
- Means of two runs including the cold first run, on a cluster of mixed node types with pods not pinned, so network and node placement add noise
- First-party results from the Apache DataFusion project, which also develops Comet

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> On a 1 TB benchmark derived from TPC-H, Ballista is **2.3x faster than Spark** in staged mode and **3.6x faster** in
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/README.md)

> Ballista is measured against Apache Spark 4.1.3 on the same cluster shape: Kubernetes on AWS, with 32 executors of 8 vCPUs running the 22 TPC-H-derived queries over 1 TB of Parquet in S3.
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/README.md)

> | Query | Ballista staged (s) | Ballista pipelined (s) | DataFusion Distributed (s) | Spark 4.1.3 (s) | Spark 4.1.3 + Comet 1.1.0 (s) | Trino 483 (s) |
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/index.md)

> | **Total** | **389.42** | **252.88** | **326.04** | **898.17** | **455.09** | **411.62** |
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/index.md)

> **Spark, Spark + Comet and Trino** were run earlier, with proprietary scripts that are not part of this repository.
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/index.md)

> mean of 2 iterations, including the cold first iteration.
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/index.md)

> a mix of `r6i.24xlarge` (96 vCPU, 768 GiB memory) and `r6i.16xlarge` (64 vCPU, 512 GiB memory), EBS-only
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/environment.md)

> Spark 4.1.3 is slower than Spark 4.2.0 on this cluster (1,336 s vs 994 s), so the speedups are larger than with Spark 4.2.0.
>
> — [github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e…](https://github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e69925b03ce72c/docs/source/contributor-guide/benchmark-results/tpc-ds.md)

</details>
