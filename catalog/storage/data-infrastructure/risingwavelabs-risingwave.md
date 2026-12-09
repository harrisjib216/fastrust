# RisingWave (streaming database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Postgres-compatible streaming database in Rust; its 2023 Nexmark run beat Flink 1.16 on 22 of 27 queries, with the 520x and 660x wins on two corner cases.

| | |
|---|---|
| **Beats** | Apache Flink 1.16 SQL with RocksDB state on EBS (also with EBS raised to 12000 IOPS and 500 MB/s), reading Nexmark data from Kafka |
| **Claimed result** | The report says RisingWave "claims to provide a 10X improvement in performance compared to Flink". Its Nexmark comparison (RisingWave 0.19 vs Flink 1.16, one c5.2xlarge each): RisingWave "outperformed Flink in 22 out of 27 queries", "12 queries showed performance improvements of ≥50%", "10 queries demonstrated more than 2x performance improvement", with q102 "520x faster", q104 "660x faster" and q7 "62x faster"; Flink was faster on q5 and q16, and stateless queries were within 90 to 110 percent. RisingWave-only throughput on a later nightly (8 vCPU, 16 GB): up to 893.2 kr/s on q1 and 770.0 kr/s on q7-rewrite. |
| **Workload** | Nexmark: the standard streaming queries (q0-q22, minus q6, q11, q13 and q14) plus five extra queries (q101-q105) over a 2-billion-event bid/auction/person stream pre-generated into Kafka, each query run alone for up to 60 minutes with exactly-once checkpoints to S3; throughput into a blackhole sink. |
| **Metric** | throughput (thousand records per second, as a percentage of Flink's) |
| **Hardware** | AWS c5.2xlarge (8 vCPU, 16 GB) for the compute node or task manager, a second for the frontend/meta or job manager, and one for Kafka |
| **Toolchain** | RisingWave 0.19 release build; Flink 1.16 with RocksDB state backend |
| **Measured** | 2023-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS; single-node binary, Docker, and Kubernetes (Helm or operator) with S3-compatible object storage for state |
| **Install** | curl -L https://risingwave.com/sh \| sh, Docker image risingwavelabs/risingwave, or the Kubernetes operator |
| **Links** | [repository](https://github.com/risingwavelabs/risingwave) · [documentation](https://docs.risingwave.com/) · [benchmark](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/) |

## Verdict

RisingWave's own 2023 Nexmark run (RisingWave 0.19 against Flink 1.16) shows it ahead on 22 of 27 queries, but only 10 by more than 2x; the 520x and 660x headline wins are two of its own extra queries where Flink's plan or state handling falls over, the stateless queries are roughly level, and Flink is clearly faster on q5 and q16. The per-query results are only in an image, the Flink side is three major versions old, and the docs page still repeats the figures with no newer run.

**Why tier C:** First-party: versions, instance types and the Kafka-based Nexmark harness are published, but the per-query Flink and RisingWave throughputs for the comparison are in an image and no independent run exists.

## Use it when

- Your streaming SQL keeps large state, such as multi-way joins and aggregations over long histories, where RisingWave's run showed its largest leads
- You want to query materialized views directly over the Postgres wire protocol rather than sink them to a separate serving database

## Skip it when

- Your jobs are mostly stateless filtering and projection, where the run found the two engines within about 10% because Kafka I/O dominates
- You need Flink's DataStream API, CEP library or connector ecosystem
- Your queries resemble q5 (window aggregation feeding a join) or q16 (distinct aggregation), where Flink was faster in this run

## How it is fast

State lives in Hummock, its own LSM tree on S3 with a local block cache that knows which operator owns each key, instead of RocksDB used as a black box, so large join and aggregation state is cached and compacted with the query in mind. Plans are built straight from SQL (no general Java API underneath), and the executors are vectorized Rust over columnar chunks. Its biggest wins come from queries with 10-20 GB of state and from plans (dynamic filters, anti-joins) that Flink SQL executes poorly.

## What it costs

- State on object storage means cache misses go to S3; the report notes that shrinking compute-node memory or irregular access patterns degrade it
- SQL only, with Python, Java or JavaScript UDFs, and no low-level programming API
- Several moving parts (frontend, meta, compute and compactor nodes, plus a metadata store) for a production cluster

## Problems with the evidence

- Run by RisingWave's team, who say they tuned Flink with nearly a year of experience; Flink's side is Flink 1.16 (2022) against RisingWave 0.19, and both have changed substantially since (Flink 2.x added disaggregated state)
- The per-query results are an image; the docs page lists only RisingWave's throughput, from a nightly of March 2023, not Flink's
- q101 to q105 are RisingWave's own additions to Nexmark, and the two largest ratios (q102, q104) come from them
- Flink defined watermarks and so used emit-on-window-close semantics; RisingWave did not yet support it, which the report says explains q5

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Developed in Rust and specifically tailored for cloud environments, RisingWave claims to provide a 10X improvement in performance compared to Flink.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> To compare Flink and RisingWave, we used Flink version 1.16 and RisingWave version 0.19.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> For our tests, we utilized AWS EC2 c5.2xLarge instances, each of which features eight vCPUs and 16GB of memory.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> we increased the performance parameters to 12000 IOPS and 500 MB/s on top of using the default EBS gp3 to enhance Flink's performance.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> we allocated a separate machine for Kafka and generated a 2 billion data points dataset using the data generation tool.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> Each query was constrained to a maximum execution time of 60 minutes, and if it exceeded this time limit, it was promptly terminated.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> Notably, q102 achieved a performance improvement of over 520 times, and q104 achieved a performance improvement of 660 times compared to Flink.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> However, the main reason why we did not observe such performance improvement in these tests is that the network I/O introduced by the information transfer between Flink/RisingWave and Kafka became the primary bottleneck.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> The RisingWave team has accumulated nearly a year of experience in optimizing Flink's performance.
>
> — [risingwave.com/blog/the-preview-of-stream-processing-performance-re…](https://risingwave.com/blog/the-preview-of-stream-processing-performance-report-apache-flink-and-risingwave-comparison/)

> RisingWave outperformed Flink in 22 out of 27 queries 12 queries showed performance improvements of ≥50% compared to Flink 10 queries demonstrated more than 2x performance improvement
>
> — [docs.risingwave.com/get-started/rw-benchmarks-stream-processing](https://docs.risingwave.com/get-started/rw-benchmarks-stream-processing)

> Dynamic filtering operations (q102: 520x faster) Anti-join operations (q104: 660x faster) Complex state management queries (q7: 62x faster)
>
> — [docs.risingwave.com/get-started/rw-benchmarks-stream-processing](https://docs.risingwave.com/get-started/rw-benchmarks-stream-processing)

> Comparable performance (90 to 110 percent of Flink)
>
> — [docs.risingwave.com/get-started/rw-benchmarks-stream-processing](https://docs.risingwave.com/get-started/rw-benchmarks-stream-processing)

> Window aggregations without EOWC support (q5) Distinct aggregations without split optimization (q16)
>
> — [docs.risingwave.com/get-started/rw-benchmarks-stream-processing](https://docs.risingwave.com/get-started/rw-benchmarks-stream-processing)

> reaching up to 893.2 thousand records per second (kr/s) in q1 and 770.0 kr/s in q7-rewrite.
>
> — [docs.risingwave.com/get-started/rw-benchmarks-stream-processing](https://docs.risingwave.com/get-started/rw-benchmarks-stream-processing)

> Hardware: Cloud Isolation Environment using single-node instances (8 vCPUs, 16GB memory) with S3 storage.
>
> — [docs.risingwave.com/get-started/rw-benchmarks-stream-processing](https://docs.risingwave.com/get-started/rw-benchmarks-stream-processing)

> RisingWave version: nightly-20230309
>
> — [docs.risingwave.com/get-started/rw-benchmarks-stream-processing](https://docs.risingwave.com/get-started/rw-benchmarks-stream-processing)

> replacing the traditional event streaming stack (e.g., Debezium + Kafka + Flink + serving DB) with a single system.
>
> — [github.com/risingwavelabs/risingwave/blob/088bafa1b886a0f993f3aef9d…](https://github.com/risingwavelabs/risingwave/blob/088bafa1b886a0f993f3aef9db3efc3e02d43bf0/README.md)

</details>
