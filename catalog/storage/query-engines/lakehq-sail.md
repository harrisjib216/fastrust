# Sail (Spark-compatible engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust engine built on DataFusion that serves Spark SQL and DataFrame code over Spark Connect; about 10x faster than Spark on TPC-H, and 2x-16x on ClickBench.

| | |
|---|---|
| **Beats** | Apache Spark on one machine: Spark 4.2.0 in LakeSail's TPC-H run, PySpark 3.5.5 in local mode in ClickBench |
| **Claimed result** | README: "~10× faster than Spark with 98% lower infrastructure costs"; TPC-H-based run at scale factor 100 on an r8g.4xlarge, Spark 534.78 s vs Sail 52.81 s total, per-query speed-up 176% – 2819%, peak memory 72 GB vs 26 GB, shuffle spill 115 GB vs 0 GB. ClickBench, c6a.4xlarge, Sail 0.7.2 (2026-10-12) vs PySpark 3.5.5 (2026-05-11): 51.49 vs 332.37 s summed hot (6.5x) and 183.52 vs 404.23 s cold (2.2x), 15.6x and 5.6x by geometric mean of per-query ratios, faster on 43 of 43 queries (derived from page data); against DuckDB 2.0 on the same Parquet file 1.10x slower hot and 1.43x slower cold (derived from page data) |
| **Workload** | LakeSail: the 22 TPC-H-derived queries over 100 GB of Parquet generated with tpchgen-cli, 64 partitions, join reordering enabled for Sail, on one machine. ClickBench: 43 SQL queries over the 100-million-row hits table in a single 14 GB Parquet file, each run three times in a new client and server process, first run cold (page cache dropped), best of the other two hot; geometric means use ClickBench's (10 ms + time) / (10 ms + other time) ratio per query. |
| **Metric** | query time (and peak memory in LakeSail's run) |
| **Hardware** | LakeSail: AWS r8g.4xlarge (16 vCPU Graviton4, 128 GB RAM) with separate EBS volumes; ClickBench: AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2) |
| **Toolchain** | LakeSail: Sail 0.7.0 built from source as a standalone binary, Spark 4.2.0; ClickBench: pysail 0.7.2 wheels from PyPI, PySpark 3.5.5 on OpenJDK 17 |
| **Measured** | 2026-10-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows wheels of the Python package (pysail) and standalone server binary, Kubernetes for clusters; clients connect over the Spark Connect protocol. Not published on crates.io |
| **Install** | pip install pysail (0.8.0), then point PySpark at it with SparkSession.builder.remote("sc://localhost:50051") |
| **Links** | [repository](https://github.com/lakehq/sail) · [documentation](https://docs.lakesail.com/sail/latest/) · [benchmark](https://docs.lakesail.com/sail/latest/introduction/benchmark-results/) |

## Verdict

LakeSail's own TPC-H run at scale factor 100 has Sail 10.1x faster than Spark 4.2.0 in total time. ClickBench's independent runs on a c6a.4xlarge agree: Sail 0.7.2 was faster than Spark on all 43 queries, 6.5x by summed hot time (15.6x by geometric mean) and 2.2x by summed cold time. That Spark is older and starts a new JVM for every query. Against single-node engines rather than Spark, Sail is about as fast as DataFusion, whose engine it uses, and 1.1x behind DuckDB hot.

**Why tier B:** ClickBench runs Sail and Spark from public scripts in its own CI, independent of LakeSail, on a stated machine with pinned versions. LakeSail's TPC-H result is first-party, with the machine, versions and setup stated but per-query times only in a chart.

## Use it when

- You run PySpark or Spark SQL jobs on single machines or small clusters and want them faster and cheaper without rewriting the code
- Spark's JVM start-up and memory tuning dominate short jobs: ClickBench's cold runs, which include a fresh server per query, were 2.2x faster

## Skip it when

- You can rewrite the job: single-node engines such as DuckDB were as fast or faster on ClickBench, and Sail itself runs on DataFusion
- You depend on Spark features Sail does not implement yet, such as some functions, RDD APIs or custom JVM code; check with its compatibility scanner first
- You want a Rust library: Sail ships as a server and a Python package, not as crates

## How it is fast

Sail parses Spark SQL and Spark Connect plans itself and executes them on Apache DataFusion: vectorized, multi-threaded Rust operators over Arrow batches, with no JVM, no garbage collector and no row-to-column conversion. On one machine it keeps shuffles in memory rather than spilling to disk as Spark did, and Python UDFs receive Arrow data without serialization.

## What it costs

- Spark compatibility is broad but not complete; behaviour can differ where Arrow semantics differ from Spark's
- A younger engine with a much smaller ecosystem of connectors and operators than Spark
- Very recent toolchain needed to build from source (MSRV 1.99.1)

## Problems with the evidence

- The ClickBench Spark result is PySpark 3.5.5 from May 2026, in local mode with a new JVM for each query, so its 'hot' runs have no JIT warm-up; a long-running Spark 4 session would narrow the gap
- LakeSail's 10x figure is a total over 22 queries where a few long queries dominate; its per-query times are in a chart only
- LakeSail's run regenerated the data with tpchgen-cli, which changed the Spark baseline from its earlier results, as the page notes
- Both results are single-machine; the cluster TPC-DS results LakeSail publishes have no Spark comparison
- The README's ClickBench claim also names Databricks and Snowflake, whose ClickBench entries run on different hardware

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> - **~10× faster** than Spark with **98% lower infrastructure costs**.
>
> — [github.com/lakehq/sail/blob/2880211d67f8e95eba23636080d06e23dcc3efb…](https://github.com/lakehq/sail/blob/2880211d67f8e95eba23636080d06e23dcc3efb7/README.md)

> | Total Query Time           | 534.78 s | **52.81 s**      | | Query Speed-Up             | Baseline | **176% – 2819%** | | Peak Memory Usage          | 72 GB    | **26 GB**        | | Disk Write (Shuffle Spill) | 115 GB   | **0 GB**         |
>
> — [github.com/lakehq/sail/blob/2880211d67f8e95eba23636080d06e23dcc3efb…](https://github.com/lakehq/sail/blob/2880211d67f8e95eba23636080d06e23dcc3efb7/README.md)

> These results come from a derived TPC-H benchmark (22 queries, scale factor 100, Parquet format) on AWS `r8g.4xlarge` instances.
>
> — [github.com/lakehq/sail/blob/2880211d67f8e95eba23636080d06e23dcc3efb…](https://github.com/lakehq/sail/blob/2880211d67f8e95eba23636080d06e23dcc3efb7/README.md)

> Host: AWS EC2 r8g.4xlarge (16 vCPU, 128 GB RAM)
>
> — [docs.lakesail.com/sail/latest/introduction/benchmark-results/](https://docs.lakesail.com/sail/latest/introduction/benchmark-results/)

> The experiments were run using Sail 0.7.0 and Spark 4.2.0.
>
> — [docs.lakesail.com/sail/latest/introduction/benchmark-results/](https://docs.lakesail.com/sail/latest/introduction/benchmark-results/)

> From the results, we can see that Sail completes the workload 10x faster than Spark.
>
> — [docs.lakesail.com/sail/latest/introduction/benchmark-results/](https://docs.lakesail.com/sail/latest/introduction/benchmark-results/)

> "system": "Sail (Parquet)", "date": "2026-10-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/sail/results/20261012/c6a.4xlarge.json)

> "system": "Spark", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/spark/results/20260511/c6a.4xlarge.json)

> pip install --no-cache-dir "pysail==0.7.2"
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/sail/install)

> pip install -q pyspark==3.5.5 psutil
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/spark/install)

> .config("spark.driver", "local[*]") # To ensure using all cores
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/spark/query.py)

> "system": "DuckDB (Parquet, single)", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/duckdb-parquet/results/20261110/c6a.4xlarge.json)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70…](https://github.com/ClickHouse/ClickBench/blob/89f46f61f8868d5e4ba0adb902c70c975e73c3c9/README.md)

</details>
