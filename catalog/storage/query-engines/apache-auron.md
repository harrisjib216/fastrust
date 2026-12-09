# Apache Auron, formerly Blaze (native Spark accelerator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust and Scala` · `Apache-2.0` · 🟢 active

> Kuaishou's Spark plugin, now an Apache top-level project, that runs Spark plans natively on DataFusion; ~2x on its own TPC-H/TPC-DS runs, 1.2x on ClickBench.

| | |
|---|---|
| **Beats** | Vanilla Apache Spark 3.5 with the same executor memory on the same YARN cluster (Spark 3.5.1 for TPC-H, 3.5.6 for TPC-DS); PySpark 3.5.5 in local mode in ClickBench |
| **Claimed result** | Homepage: "Comparing to Apache Spark-3.5, Apache Auron is running ~2x faster and save ~50% cluster resources" and "2x faster on TPC-DS benchmark". TPC-DS 1TB with Auron 6.0.0-preview (dc8d7a9) against Spark 3.5.6 is published only as a per-query chart. Blaze 4.0.0 TPC-H 1TB against Spark 3.5.1 on 7 nodes: 625.804 s vs 1325.169 s in total, "2.12x query time speed-up" with the same CPU and memory. ClickBench, c6a.4xlarge, Blaze/Auron 5.0.0 snapshot on PySpark 3.5.5 vs Spark 3.5.5 (both 2026-05-11): 265.25 vs 332.37 s summed hot (1.25x) and 411.32 vs 404.23 s cold (1.02x slower), 1.20x faster hot and 1.10x faster cold by geometric mean of (10 ms + time) ratios, faster on 40 of 43 queries, and 1.20x to 1.21x faster hot by geometric mean on c6a.large, c6a.xlarge and c6a.2xlarge (derived from page data). Against Gluten 1.4.0 on Velox (C++) on the c6a.4xlarge, Auron is 1.17x slower by summed hot time (265.25 vs 226.96 s) and 1.11x slower by geometric mean, and against Comet 0.9.0 it is 1.25x faster by geometric mean (derived from page data). On c6a.metal Auron is 7.6x slower than Spark hot by geometric mean (2,269.94 vs 292.07 s summed), and 7.9x slower on c7a.metal-48xl, slower on all 43 queries (derived from page data) |
| **Workload** | First-party: TPC-H (22 queries) and TPC-DS (99 queries plus variants) at 1 TB in zstd Parquet on HDFS, run on YARN with tools derived from databricks/spark-sql-perf. ClickBench: 43 SQL queries over the 100-million-row hits table in one 14 GB Parquet file, three runs each with the first cold, a new Spark session per query; query 29 rewritten because Auron's regexp_replace falls back to Spark. |
| **Metric** | query time (total) |
| **Hardware** | First-party TPC-H: Kwai Hadoop 2.10.2 cluster of 7 nodes, 2x Intel Xeon E5-2680 v4 (56 threads) per node, HDD disks; TPC-DS: not stated. ClickBench: AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB), also c6a.large to c6a.metal (192 vCPU) and c7a.metal-48xl, 500 GB gp2 |
| **Toolchain** | TPC-H: Blaze 4.0.0 vs Spark 3.5.1, Java 1.8.0_102, 6 GB per executor in both (3g heap + 3 GB overhead for Blaze, 4g + 2 GB for Spark). TPC-DS: Auron 6.0.0-preview vs Spark 3.5.6, 24 GB per executor in both. ClickBench: blaze-engine-spark-3.5-release-5.0.0-SNAPSHOT jar on PySpark 3.5.5, OpenJDK 17 |
| **Measured** | 2026-05-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Spark 3.0 to 3.5 and 4.0 to 4.2 (Scala 2.12 or 2.13) on JDK 8, 11, 17 or 21, Linux; build images for CentOS 7, Ubuntu 24, Rocky Linux 8, Debian 11 and Azure Linux 3; Flink extension in development |
| **Install** | Download a pre-built jar for your Spark version from auron.apache.org/archives (v9.0.0) or build with ./auron-build.sh, put it on Spark's classpath and set spark.auron.enable=true with the AuronSparkSessionExtension and AuronShuffleManager |
| **Links** | [repository](https://github.com/apache/auron) · [documentation](https://auron.apache.org/) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-auron/results/20260511/c6a.4xlarge.json) |

## Verdict

Auron's ~2x over Spark 3.5 is first-party: Blaze 4.0.0 ran TPC-H at 1 TB in 625.804 s against 1,325.169 s (2.12x) on Kwai's 7-node cluster, and the current TPC-DS 1 TB result for 6.0.0-preview is a chart only, with no hardware stated. The only independent run, ClickBench with the year-older Blaze 5.0.0 build, found 1.25x by summed hot time (1.20x by geometric mean) on a 16-vCPU machine, behind Gluten on Velox, and Auron 7.6x slower than Spark on 192-vCPU machines, where no query finished in under 11.9 s.

**Why tier C:** The TPC-H and TPC-DS numbers are first-party, from Kwai's production-style YARN cluster, with configurations and the benchmark tools published; the TPC-H page states CPU model, disks, node count and Java version, but the current TPC-DS result gives only a chart and no hardware. ClickBench is independent and public but tested a 5.0.0 snapshot jar on one machine, not the release the headline describes.

## Use it when

- You run large Spark SQL batch jobs (joins and aggregations over Parquet or ORC on HDFS or object stores) and want them faster without code changes
- You run Spark on YARN with remote shuffle services such as Celeborn or Uniffle, which Auron supports

## Skip it when

- Single-machine or many-core jobs: on ClickBench's 192-vCPU machines every query took at least 11.9 s and Auron was 7.6x slower than Spark
- Your queries rely on expressions Auron does not run natively (ClickBench hit regexp_replace, date_add and timestamp casts); they fall back to Spark
- You have already measured Comet or Gluten for your workload: on ClickBench Gluten on Velox was faster

## How it is fast

Auron takes Spark's optimized physical plan, converts the parts it supports into DataFusion execution plans and runs them in Rust over Arrow columnar batches through JNI, with its own native shuffle manager and multi-level memory management. Data stays columnar through scans, joins, aggregations and shuffle, so the work runs vectorized instead of through Spark's row-based, JVM-generated code; unsupported expressions fall back to Spark at the boundary.

## What it costs

- Memory must be split between the JVM heap and native memory overhead (Auron's examples give the native side the larger share)
- Another native library matched to a specific Spark and Scala version
- Semantics can differ from Spark's for some expressions; Auron provides fallback switches for sort-merge join and UDAFs

## Problems with the evidence

- The ~2x headline comes from Kwai's own cluster; the current TPC-DS result is a chart with no hardware and no table, and the TPC-H table is for Blaze 4.0.0 against Spark 3.5.1 from 2024
- Auron's TPC-DS configuration sets spark.auron.forceShuffledHashJoin, which Kwai's TPC-H page calls a benchmark-only setting that makes results 'much faster' and is 'unacceptable in production environment'
- ClickBench tested a blaze-engine 5.0.0 SNAPSHOT jar from 2025 under the old Blaze class names, not Auron 9.0.0, and starts a new JVM for every query
- ClickBench's cold total is slightly slower than Spark's mainly because Auron's first query took 60.8 s
- The ClickBench slowdown on 192-vCPU machines is unexplained in the result files; it looks like a per-query fixed cost that grows with core count

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Comparing to Apache Spark-3.5, Apache Auron is running ~2x faster and save ~50% cluster resources.
>
> — [auron.apache.org/](https://auron.apache.org/)

> Powered by Rust, 2x faster on TPC-DS benchmark.
>
> — [auron.apache.org/](https://auron.apache.org/)

> Here is the benchmark result of TPC-DS 1TB Dataset, running under Apache Spark-3.5.6 and Apache Auron-6.0.0-preview (dc8d7a9).
>
> — [auron.apache.org/documents/benchmarks.html](https://auron.apache.org/documents/benchmarks.html)

> # benchmark without auron #spark.executor.memory 20g #spark.executor.memoryOverhead 4096 # benchmark with auron spark.executor.memory 8g spark.executor.memoryOverhead 16384
>
> — [auron.apache.org/documents/benchmarks.html](https://auron.apache.org/documents/benchmarks.html)

> spark.auron.forceShuffledHashJoin true
>
> — [auron.apache.org/documents/benchmarks.html](https://auron.apache.org/documents/benchmarks.html)

> Auron takes a fully optimized physical plan from a distributed computing framework, mapping it into DataFusion's execution plan, and performs native
>
> — [github.com/apache/auron/blob/93a67ba8caccf5d92f569d2c876bee3c8c4f29…](https://github.com/apache/auron/blob/93a67ba8caccf5d92f569d2c876bee3c8c4f298d/README.md)

> Blaze shows 2.12x query time speed-up comparing with Spark 3.5, with the same CPU/memory resources.
>
> — [github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9…](https://github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9b4/benchmark-results/tpch.md)

> | sum | 1325.169 | 625.804 | 2.12 |
>
> — [github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9…](https://github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9b4/benchmark-results/tpch.md)

> - Vanilla spark version: spark-3.5.1
>
> — [github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9…](https://github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9b4/benchmark-results/tpch.md)

> Hadoop 2.10.2 cluster mode running on 7 nodes
>
> — [github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9…](https://github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9b4/benchmark-results/tpch.md)

> you can set `spark.blaze.forceShuffledHashJoin true` to force using HashJoin instead of SortMergeJoin and get much faster benchmark result, but this is unacceptable in production environment
>
> — [github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9…](https://github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9b4/benchmark-results/tpch.md)

> Model name: Intel(R) Xeon(R) CPU E5-2680 v4 @ 2.40GHz
>
> — [github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9…](https://github.com/apache/auron/blob/36cb159ee441e3815ec865d8221e6f3e5465c9b4/benchmark-results/kwai1-hardware-conf.md)

> "system": "Spark (Auron)", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-auron/results/20260511/c6a.4xlarge.json)

> "system": "Spark (Auron)", "date": "2026-05-11", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-auron/results/20260511/c6a.metal.json)

> "system": "Spark", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark/results/20260511/c6a.4xlarge.json)

> "system": "Spark (Gluten-on-Velox)", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-gluten/results/20260511/c6a.4xlarge.json)

> "system": "Spark (Comet)", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-comet/results/20260511/c6a.4xlarge.json)

> AURON_JAR_URL='https://github.com/apache/auron/releases/download/v5.0.0/blaze-engine-spark-3.5-release-5.0.0-SNAPSHOT.jar'
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-auron/install)

> pip install -q pyspark==3.5.5 psutil
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-auron/install)

> GLUTEN_JAR_URL='https://github.com/apache/incubator-gluten/releases/download/v1.4.0/apache-gluten-1.4.0-incubating-bin-spark35.tar.gz'
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-gluten/install)

> For Auron modification of 29 query (containing `REGEXP_REPLACE`) is done similar to Apache Spark (see corresponding README.md) since Auron doesn't execute this function natively and falls back to Spark
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/spark-auron/README.md)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a…](https://github.com/ClickHouse/ClickBench/blob/4d222936728517bbd576fa7f5be8a37b97aff885/README.md)

</details>
