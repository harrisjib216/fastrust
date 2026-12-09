# Krishiv (Spark-compatible engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Spark-compatible SQL and DataFrame engine in Rust, run in-process with no JVM; 10.4x faster than Spark 4.2.0 on TPC-H SF100 and 7x on ClickBench.

| | |
|---|---|
| **Beats** | Apache Spark on one machine: Spark 4.2.0 in local[*] mode over Spark Connect in Krishiv's TPC-H run, PySpark 3.5.5 in local mode in ClickBench |
| **Claimed result** | README: "10.4× faster than Apache Spark 4.2.0 on one machine" (TPC-H-derived SF100, geometric mean over 22 queries); total 228 s vs 2,675 s (3,137 s with 12 shuffle partitions); SF1000: 22 of 22 completed vs 6 of 17 within 30 minutes. Per query "from 5.0x on q19 to 28.0x on q01". Against an unnamed embedded reference engine, Krishiv's geometric-mean time is 1.18x, 1.19x and 1.26x at SF10, SF100 and SF1000. ClickBench, c6a.4xlarge, Krishiv 0.3.0 (2026-11-28) vs PySpark 3.5.5 (2026-05-11): 47.72 vs 332.37 s summed hot (7.0x) and 217.44 vs 404.23 s cold (1.9x), 15.3x and 3.0x by geometric mean, faster on 43 of 43 hot and 41 of 43 cold queries (derived from page data); against DuckDB (2026-11-10) 1.41x slower hot and 1.76x slower cold by summed time, and level with DataFusion hot (47.72 vs 46.21 s) (derived from page data) |
| **Workload** | Krishiv: 22 queries derived from TPC-H over Parquet from tpchgen 3.0.0 at SF100 (and SF1000), read in place, cold runs with the page cache evicted, two runs per query, one engine at a time. ClickBench: 43 SQL queries over the 100-million-row hits table in one 14 GB Parquet file, three runs each, the first cold; Krishiv keeps one session alive in a FastAPI server, Spark starts a new session per query. Geometric means use ClickBench's (10 ms + time) ratio per query. |
| **Metric** | query time |
| **Hardware** | Krishiv: laptop with Intel i7-9750H (12 threads), 64 GB RAM, NVMe SSD; ClickBench: AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2) |
| **OS** | Linux |
| **Toolchain** | Krishiv: Krishiv 0.2 (commit f345c5e), 12 threads, 20 GB memory limit; Spark 4.2.0 local[*] over Spark Connect, 24 shuffle partitions, 20g driver. ClickBench: krishiv 0.3.0 from PyPI, PySpark 3.5.5 |
| **Measured** | 2026-11-28 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python package (krishiv on PyPI) and Rust crate (krishiv on crates.io), embedded in-process or as a single-node server speaking Spark Connect and Arrow Flight SQL |
| **Install** | pip install "krishiv[pyarrow]" (0.3), then spark = krishiv.session(); or cargo add krishiv (0.3.1) |
| **Links** | [repository](https://github.com/KrishivAI/krishiv-engine) · [documentation](https://docs.rs/krishiv) · [benchmark](https://krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark) |

## Verdict

Krishiv's own TPC-H-derived run at SF100 on a laptop has Krishiv 0.2 10.4x faster than Spark 4.2.0 by geometric mean (228 s against 2,675 s in total), faster on every query, and finishing all 22 queries at SF1000 where Spark finished 6 of 17. ClickBench's run of Krishiv 0.3.0 on a c6a.4xlarge agrees on direction: 7.0x faster than Spark by summed hot time (15.3x by geometric mean) and 1.9x by summed cold time, faster on all 43 hot queries. That Spark is older and starts a new JVM for each query. Krishiv is not the fastest single-node engine: its own post puts an embedded reference engine 1.19x ahead, and on ClickBench DuckDB was 1.4x faster hot and 1.8x faster cold.

**Why tier B:** ClickBench's results for Krishiv, Spark, DuckDB and DataFusion come from public scripts in ClickHouse's repository on a stated machine with pinned Krishiv and PySpark versions. Krishiv's TPC-H run is first-party but states the laptop, versions, settings, cold-run method and reproduction command, with per-query times.

## Use it when

- You run PySpark or Spark SQL batch jobs on a single machine and want them much faster without rewriting them
- Your data exceeds memory on one node: Krishiv completed TPC-H SF1000 within a 20 GB limit where Spark did not

## Skip it when

- You can write the job in SQL for a single-node engine: DuckDB was faster on ClickBench and Krishiv's own post names a faster reference engine
- You need distributed execution, streaming or Spark's RDD and JVM APIs; 0.3 is single-node batch and its APIs can change before 1.0
- Cold first queries matter: on ClickBench its cold runs were 1.2x slower than DataFusion and 1.8x slower than DuckDB by summed time

## How it is fast

Krishiv parses Spark SQL and PySpark DataFrame calls and runs them on its own vectorized executor over Arrow arrays (on a fork of arrow-rs), inside the calling process: no JVM start-up, no garbage collector, no Spark Connect round trip when embedded, and no row-to-column conversion. It prunes Parquet row groups and dictionaries, applies runtime filters, orders joins by cost, and spills aggregations, joins, sorts and windows to disk under a memory limit, which is how it finished all 22 queries at SF1000 in 20 GB while Spark mostly timed out.

## What it costs

- Spark compatibility is checked against real Spark runs but not complete; the compatibility page lists known differences
- Single-node only for now, so it replaces Spark on one machine, not on a cluster
- Very recent toolchain to build from source (rust-version 1.97) and a forked arrow-rs dependency

## Problems with the evidence

- Krishiv's TPC-H run is first-party, on one laptop, with Spark's runs taken two days before Krishiv's and Spark's answers not checked
- The ClickBench Spark baseline is PySpark 3.5.5 from May 2026, with a new session per query so its 'hot' runs have no JIT warm-up; a long-running Spark 4 session would narrow that gap
- Krishiv is young: 0.2 was its first release (November 2026) and 0.3 followed weeks later
- Queries are derived from TPC-H, not audited TPC-H results; q11 returns no rows at SF100 and SF1000 in both engines

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> **10.4× faster than Apache Spark 4.2.0 on one machine**
>
> — [github.com/KrishivAI/krishiv-engine/blob/55fcd74fd8ed2657ee201cbfc9…](https://github.com/KrishivAI/krishiv-engine/blob/55fcd74fd8ed2657ee201cbfc9d363c3e547d969/README.md)

> | SF100, all 22 queries | **228 s** | 2,675 s (3,137 s with 12 shuffle partitions) | | SF1000 (about 1 TB of Parquet), queries completed | **22 of 22** | 6 of 17 within 30 minutes |
>
> — [github.com/KrishivAI/krishiv-engine/blob/55fcd74fd8ed2657ee201cbfc9…](https://github.com/KrishivAI/krishiv-engine/blob/55fcd74fd8ed2657ee201cbfc9d363c3e547d969/README.md)

> - **Machine:** one laptop, i7-9750H (12 threads), 64 GB RAM, NVMe SSD, Linux.
>
> — [github.com/KrishivAI/krishiv-engine/blob/55fcd74fd8ed2657ee201cbfc9…](https://github.com/KrishivAI/krishiv-engine/blob/55fcd74fd8ed2657ee201cbfc9d363c3e547d969/README.md)

> Krishiv was faster than Spark on every query, from 5.0x on Q19 to 28.0x on Q01
>
> — [krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark](https://krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark)

> Krishiv's geometric-mean time is 1.18x, 1.19x and 1.26x that engine's at SF10, SF100 and SF1000.
>
> — [krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark](https://krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark)

> Spark's runs are from 10 November and Krishiv 0.2's from 12 and 13 November. Spark was not rerun for the release build.
>
> — [krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark](https://krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark)

> Spark's answers were not verified.
>
> — [krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark](https://krishiv.ai/blog/krishiv-0-2-10x-faster-than-spark)

> "system": "Krishiv (Parquet, single)", "date": "2026-11-28", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/krishiv/results/20261128/c6a.4xlarge.json)

> pip install --quiet "krishiv[pyarrow]==0.3.0" fastapi uvicorn
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/krishiv/install)

> The entry keeps one Krishiv session alive in a small FastAPI server (`server.py`),
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/krishiv/README.md)

> "system": "Spark", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/spark/results/20260511/c6a.4xlarge.json)

> pip install -q pyspark==3.5.5 psutil
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/spark/install)

> Reads SQL on stdin, runs it once via PySpark, prints the result on stdout
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/spark/query.py)

> "system": "DuckDB (Parquet, single)", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/duckdb-parquet/results/20261110/c6a.4xlarge.json)

> "system": "DataFusion (Parquet, single)", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/datafusion/results/20261112/c6a.4xlarge.json)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/README.md)

</details>
