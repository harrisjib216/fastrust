# DataFusion Comet (native Spark accelerator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust and Scala` · `Apache-2.0` · 🟢 active

> Spark plugin that runs Spark SQL operators natively on DataFusion; 2x faster than Spark 4.2 on 1 TB TPC-DS, but no faster on ClickBench in an older release.

| | |
|---|---|
| **Beats** | Vanilla Apache Spark 4.2.0 (and 4.1.3) on the same Kubernetes cluster and the same Parquet files; PySpark 3.5.5 in local mode in ClickBench |
| **Claimed result** | README: "Comet provides a ~2x speedup over Spark 4.2 for TPC-DS @ SF 1000 (1TB), resulting in ~50% cost savings." TPC-DS results page: across 103 queries Comet 1.2.0 488 s, Comet 1.1.0 601 s, Spark 4.2.0 994 s, "2.0x faster than Spark"; against Spark 4.1.3: 1,336 s vs 532 s (2.51x). Ballista's TPC-H run at 1 TB: Spark 4.1.3 898.17 s vs Spark 4.1.3 + Comet 1.1.0 455.09 s, 1.97x (derived from page data). ClickBench, c6a.4xlarge, one machine, Comet 0.9.0 on Spark 3.5.6 vs Spark 3.5.5 (both 2026-05-11): 309.24 vs 332.37 s summed hot and 437.92 vs 404.23 s cold, 1.05x slower hot and 1.14x slower cold by geometric mean of per-query ratios (derived from page data) |
| **Workload** | TPC-DS-derived, 103 queries (99 plus variants) over 1 TB of zstd Parquet in S3, each query run twice and the mean reported; TPC-H-derived 22 queries at 1 TB in Ballista's comparison; ClickBench's 43 queries over one 14 GB Parquet file on a single machine, a new Spark session per query. |
| **Metric** | query time (total) |
| **Hardware** | AWS EKS cluster of r6i instances with EBS storage, 32 executors (TPC-DS); r6i.24xlarge and r6i.16xlarge nodes (Ballista's TPC-H); AWS c6a.4xlarge (ClickBench) |
| **Toolchain** | Spark 4.2.0 and 4.1.3 (Scala 2.13), Comet 1.2.0 and 1.1.0, off-heap memory 32G per executor; ClickBench: Comet 0.9.0 jar from Maven Central on PySpark 3.5.6, OpenJDK 17 |
| **Measured** | 2026-11-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Spark 3.5, 4.0, 4.1 and 4.2 on JDK 17 or later; Maven Central jars bundle native libraries for Linux on amd64 (built for x86-64-v3, so AVX2 is required) and arm64; macOS on Apple Silicon needs a source build |
| **Install** | Add the comet-spark-spark4.2_2.13 jar from Maven Central and set spark.plugins=org.apache.spark.CometPlugin with off-heap memory enabled |
| **Links** | [repository](https://github.com/apache/datafusion-comet) · [documentation](https://datafusion.apache.org/comet/) · [benchmark](https://github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e69925b03ce72c/docs/source/contributor-guide/benchmark-results/tpc-ds.md) |

## Verdict

The claim is narrow and its own data supports it: on TPC-DS at 1 TB, Comet 1.2.0 ran all 103 queries in 488 s against 994 s for Spark 4.2.0 (2.0x). A separate run by the Ballista team found Comet 1.1.0 1.97x faster than Spark 4.1.3 on TPC-H at 1 TB (derived from page data). The only independent result, ClickBench on one machine with the year-older Comet 0.9.0, found no gain: 1.07x faster by summed hot time and 1.05x slower by geometric mean. So the 2x is for large joins and aggregations on a cluster, not every Spark workload.

**Why tier C:** First-party: versions, data, run count and every non-default Spark setting are stated and the benchmark scripts are public, but the cluster is described only as r6i instances and the per-query results are charts. The TPC-H corroboration comes from Ballista, a sibling Apache DataFusion project; ClickBench is independent but tested an old release.

## Use it when

- You run large Spark SQL or DataFrame jobs (joins and aggregations over Parquet) and want them faster without changing code
- Cluster cost matters: at 1 TB the same TPC-DS workload took about half the executor time

## Skip it when

- Your queries use many expressions or operators Comet does not support natively; they fall back to Spark and conversions can erase the gain, as in ClickBench, where Comet 0.9.0 was no faster
- Short single-machine queries, where Spark's start-up and planning dominate and a native engine such as Sail or DuckDB is several times faster

## How it is fast

Comet replaces Spark's physical operators and expressions with native implementations that work on Arrow columnar batches, most of them DataFusion operators in Rust, plus its own native shuffle and Parquet scan. Data stays columnar from scan to shuffle instead of passing through Spark's row-based engine, and native memory is managed off-heap. Operators Comet cannot run fall back to Spark, with a columnar-to-row conversion at the boundary.

## What it costs

- Needs a dedicated off-heap memory pool, so memory has to be split between Spark and Comet
- Some expressions are incompatible with Spark's semantics unless explicitly allowed (for example regular expressions and some Parquet types)
- Another native dependency in the Spark deployment, matched to a specific Spark and Scala version

## Problems with the evidence

- The 2x headline is first-party, from mean times of two runs on a cluster described only as r6i instances
- Against Spark 4.1.3 the speedup is 2.51x, mostly because Spark 4.1.3's default S3 reader is slower; Spark 4.2.0 with the old reader took 1,294 s
- ClickBench's Comet result is Comet 0.9.0 from July 2025 on Spark 3.5.6, with off-heap memory taking half of the memory given to Spark and several queries falling back to Spark; it does not reflect Comet 1.2.0
- ClickBench's 'hot' runs start a new JVM for each query, which hides most of the difference between engines on short queries
- The Ballista team's TPC-H run is from a sibling Apache DataFusion project and used proprietary scripts for the Spark and Comet columns

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> **Comet provides a ~2x speedup over Spark 4.2 for TPC-DS @ SF 1000 (1TB), resulting in ~50% cost savings.**
>
> — [github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e…](https://github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e69925b03ce72c/README.md)

> The following benchmarks were performed on an EKS cluster (`r6i` instances with EBS storage) with data stored in S3, using Apache Spark 4.2.0 (Scala 2.13), Comet 1.1.0 and Comet 1.2.0.
>
> — [github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e…](https://github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e69925b03ce72c/docs/source/contributor-guide/benchmark-results/tpc-ds.md)

> Across all 103 queries, Comet 1.2.0 finished in 488 seconds, Comet 1.1.0 in 601 seconds and Spark in 994 seconds, so Comet 1.2.0 is 2.0x faster than Spark and 1.2x faster than Comet 1.1.0.
>
> — [github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e…](https://github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e69925b03ce72c/docs/source/contributor-guide/benchmark-results/tpc-ds.md)

> | Spark 4.1.3 | 1,336 s | | | Comet 1.1.0 | 613 s | 2.18x | | Comet 1.2.0 | 532 s | 2.51x |
>
> — [github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e…](https://github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e69925b03ce72c/docs/source/contributor-guide/benchmark-results/tpc-ds.md)

> Spark 4.2.0 with `spark.hadoop.fs.s3a.input.stream.type=classic` took 1,294 s.
>
> — [github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e…](https://github.com/apache/datafusion-comet/blob/18f71a30d63fc7f7d66d3379d7e69925b03ce72c/docs/source/contributor-guide/benchmark-results/tpc-ds.md)

> | **Total** | **389.42** | **252.88** | **326.04** | **898.17** | **455.09** | **411.62** |
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/index.md)

> | Query | Ballista staged (s) | Ballista pipelined (s) | DataFusion Distributed (s) | Spark 4.1.3 (s) | Spark 4.1.3 + Comet 1.1.0 (s) | Trino 483 (s) |
>
> — [github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cd…](https://github.com/apache/datafusion-ballista/blob/4ce4227cb796bfaca7b7b2cda6f8b43c258e7b94/docs/source/contributors-guide/benchmarking/index.md)

> "system": "Spark (Comet)", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/spark-comet/results/20260511/c6a.4xlarge.json)

> "system": "Spark", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/spark/results/20260511/c6a.4xlarge.json)

> pip install -q pyspark==3.5.6 psutil COMET_JAR_URL='https://repo1.maven.org/maven2/org/apache/datafusion/comet-spark-spark3.5_2.12/0.9.0/comet-spark-spark3.5_2.12-0.9.0.jar'
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/spark-comet/install)

> pip install -q pyspark==3.5.5 psutil
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/spark/install)

</details>
