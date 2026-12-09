# Daft (distributed dataframe engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core with a Python API` · `Apache-2.0` · 🟢 active

> Python dataframe and SQL engine with a Rust core for tabular and multimodal data; 3.3x Spark on its own old TPC-H run, 2.4x on ClickBench, but well behind DuckDB on one machine.

| | |
|---|---|
| **Beats** | Apache Spark (AWS EMR Spark in Daft's runs, PySpark 3.5.5 in local mode in ClickBench), plus Dask, Modin and Ray Data in Daft's own runs |
| **Claimed result** | Docs: "Daft is consistently much faster (3.3x faster than EMR Spark, 7.7x faster than Dask Dataframes, and 44.4x faster than Modin)"; TPC-H Q1-Q10 at SF100 on 4 i3.2xlarge workers, Daft 785 s vs Spark 2648 s vs Dask 6010 s, Modin finished 5/10; at scale factor 1000 Daft 7774 s vs Spark 27161 s (3.5x). Multimodal AI workloads on 8 g6.xlarge workers (September 22, 2025, Daft 0.6.2): audio transcription 6m 22s vs Ray Data 29m 20s (4.6x) and EMR Spark 25m 46s (4.0x); document embedding 1m 54s vs 14m 32s (7.6x) and 8m 4s (4.2x); image classification 4m 23s vs 23m 30s (5.4x) and 45m 7s (10.3x); video object detection 11m 46s vs 25m 54s (2.2x) and 3h 36m (18.4x). ClickBench, c6a.4xlarge, Daft (2026-08-24) vs PySpark 3.5.5 (2026-05-11) over the 42 queries Daft completed: 122.13 vs 290.96 s summed hot (2.4x) and 231.21 vs 344.41 s cold (1.5x), 5.9x and 2.7x by geometric mean, faster on 40 of 42 hot queries (derived from page data); DuckDB (2026-11-10) took 33.33 s hot and 118.82 s cold, 3.7x and 1.9x faster than Daft (derived from page data) |
| **Workload** | Daft TPC-H: questions 1-10 over partitioned Parquet in S3 with no caching, at SF100 and SF1000 on 4 i3.2xlarge workers (EMR for Spark, Kubernetes for Ray and Dask). Daft AI: audio transcription with Whisper-tiny over 113,800 files, embeddings of 10,000 PDFs, ResNet18 over 803,580 images and YOLO11n over 1,000 videos, on 8 g6.xlarge GPU workers. ClickBench: 43 SQL queries over the 100-million-row hits table in one 14 GB Parquet file, three runs each, the first cold, Daft in one long-lived Python server; geometric means use ClickBench's (10 ms + time) ratio per query. |
| **Metric** | query or job time |
| **Hardware** | Daft TPC-H: AWS i3.2xlarge workers (8 vCPU, 61 GB, 1.9 TB NVMe); Daft AI: 8 AWS g6.xlarge workers; ClickBench: AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2) |
| **Toolchain** | Daft AI: Daft 0.6.2, Ray Data 2.49.2, AWS EMR Spark 7.10.0; Daft TPC-H: versions not stated; ClickBench: daft from PyPI (unpinned) on 2026-08-24, PySpark 3.5.5 |
| **Measured** | 2025-09-22 |
| **Last commit** | 2026-11-08 |
| **Platforms** | Python wheels for Linux, macOS and Windows; runs locally or distributed on Ray or Kubernetes |
| **Install** | pip install daft |
| **Links** | [repository](https://github.com/Eventual-Inc/Daft) · [documentation](https://docs.daft.ai/) · [benchmark](https://docs.daft.ai/en/stable/benchmarks/) |

## Verdict

Daft is faster than Spark in every published comparison, but its headline TPC-H figures (3.3x Spark, 7.7x Dask, 44.4x Modin) cover only queries 1 to 10, give no date and no engine versions, and the Modin ratio counts only the five queries Modin finished. Its dated September 2025 multimodal runs (Daft 0.6.2 against EMR Spark 7.10.0 and Ray Data 2.49.2) show 4.0x to 18.4x over Spark and 2.2x to 7.6x over Ray Data, but are first-party. On ClickBench's single-machine SQL run the margin over an older PySpark is smaller, 2.4x by summed hot time with one query failing, and DuckDB was 3.7x faster than Daft.

**Why tier B:** ClickBench runs Daft, Spark and DuckDB from public scripts in ClickHouse's repository on a stated machine. Daft's own TPC-H and AI benchmarks publish code and logs but are first-party, and the TPC-H section has no date or versions.

## Use it when

- You process images, audio, video or documents with models in Python at cluster scale, where Daft's dated runs beat Spark and Ray Data by 2x to 18x
- You run Spark-style dataframe jobs from Python and want a faster engine without the JVM

## Skip it when

- Your work is single-machine SQL analytics: DuckDB was 3.7x faster than Daft hot on ClickBench
- You need Spark's ecosystem, Spark SQL compatibility or its streaming APIs

## How it is fast

Daft plans DataFrame and SQL queries lazily and executes them with a vectorized Rust engine over Arrow data, streaming batches through operators rather than materializing whole partitions, with its own S3 Parquet reader. Images, audio, video and tensors are column types, so model inference runs inside the pipeline on batches; its distributed runner (Flotilla) schedules those stages across a Ray cluster, which is where its largest leads over Spark and Ray Data came from.

## What it costs

- A Python-first API; there is no supported Rust crate for embedding it
- Distributed execution depends on Ray, which adds its own cluster to operate
- Smaller connector and SQL surface than Spark

## Problems with the evidence

- The TPC-H table and its 3.3x, 7.7x and 44.4x figures carry no date or engine versions and cover only Q1-Q10; the 44.4x Modin figure uses only the queries Modin completed
- The AI benchmarks are Daft's own, with Spark and Ray Data configured by Daft's team
- ClickBench's Spark baseline is PySpark 3.5.5 in local mode with a new session per query, and ClickBench installs whatever Daft release was current; one of the 43 queries failed for Daft
- Neither result covers Daft's distributed SQL against a tuned Spark 4 cluster

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> 2. **Daft is consistently much faster** (3.3x faster than EMR Spark, 7.7x faster than Dask Dataframes, and 44.4x faster than Modin).
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> | Daft | 10/10 | 785 | 1.0x | | Spark | 10/10 | 2648 | 3.3x | | Dask | 10/10 | 6010 | 7.7x | | Modin | 5/10 | Did not finish | 44.4x* |
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> *\* Only for queries that completed.*
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> | Daft | 10/10 | 7774 | 1.0x | | Spark | 10/10 | 27161 | 3.5x |
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> #### 1000 Scale Factor
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> 1. We run questions 1 to 10 of the TPC-H benchmarks using Daft and other commonly used Python Distributed Dataframes.
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> First we run TPC-H 100 Scale Factor (around 100GB) benchmark on 4 i3.2xlarge worker instances.
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> **Benchmark Date**: September 22, 2025  **Engine Versions**: Daft 0.6.2, Ray Data 2.49.2, AWS EMR Spark 7.10.0
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> Each benchmark runs on AWS g6.xlarge instances with 8 worker nodes.
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> | Audio Transcription | 6m 22s | 29m 20s (4.6x slower) | 25m 46s (4.0x slower) | | Document Embedding | 1m 54s | 14m 32s (7.6x slower) | 8m 4s (4.2x slower) | | Image Classification | 4m 23s | 23m 30s (5.4x slower) | 45m 7s (10.3x slower) | | Video Object Detection | 11m 46s | 25m 54s (2.2x slower) | 3h 36m (18.4x slower) |
>
> — [github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd133…](https://github.com/Eventual-Inc/Daft/blob/865feff8cc479360afa5deed1645cd1338c07e29/docs/benchmarks/index.md)

> "system": "Daft (Parquet, single)", "date": "2026-08-24", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/daft-parquet/results/20260824/c6a.4xlarge.json)

> pip install --quiet pandas packaging daft fastapi uvicorn
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/daft-parquet/install)

> "system": "Spark", "date": "2026-05-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/spark/results/20260511/c6a.4xlarge.json)

> pip install -q pyspark==3.5.5 psutil
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/spark/install)

> "system": "DuckDB (Parquet, single)", "date": "2026-11-10", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/duckdb-parquet/results/20261110/c6a.4xlarge.json)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287…](https://github.com/ClickHouse/ClickBench/blob/ca11aef416a403ada9e0180a14287553ef13ffaf/README.md)

</details>
