# delta-rs (native Rust/Python Delta Lake library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Reads and writes Delta Lake tables from Rust or Python without Spark or a JVM; on small tables it was 10x-40x faster to write than a Kafka-plus-Spark ingestion pipeline in an independent thesis.

| | |
|---|---|
| **Beats** | Hopsworks' legacy offline feature store write path: a Python client streams rows to Kafka and a Spark job (Hudi DeltaStreamer) materializes them into Apache Hudi tables on HopsFS; reads went through an Arrow Flight server with DuckDB |
| **Claimed result** | Thesis (2024): delta-rs beat the Spark system "in all write operations with a latency reduction from ten up to forty times" and in reads "with a latency reduction of forty-seven percent, up to forty times", on small-scale (1 GB - 100 GB) data. Follow-up thesis on the same feature store: an Iceberg-based writer showed "reduced write latency for large tables -- up to 7 times lower" than delta-rs with "equal read latency". First-party: Scribd's kafka-delta-ingest, built on delta-rs, cut data ingestion costs by 95%. |
| **Workload** | Writing a pandas DataFrame from a Python client into the Hopsworks offline feature store and reading it back, on TPC-H supplier and lineitem tables from 10K to 60M rows, with 1, 2, 4 and 8 CPU cores; delta-rs writing Delta tables to HopsFS (and to local disk) versus the legacy Kafka + Spark + Hudi pipeline |
| **Metric** | end-to-end write and read latency (seconds); throughput (rows/second) |
| **Hardware** | Virtualized shared workstation with an AMD Ryzen Threadripper PRO 5955WX (16 cores), 192 GB RAM, SSD; at most 8 cores used (stated in the thesis PDF) |
| **Measured** | 2024-12-11 |
| **Last commit** | 2026-12-09 |
| **Platforms** | portable Rust (toolchain 1.95.0); Python package deltalake with prebuilt wheels; object stores (S3, Azure, GCS), local disk and HDFS |
| **Install** | pip install deltalake, or cargo add deltalake |
| **Links** | [repository](https://github.com/delta-io/delta-rs) · [documentation](https://delta-io.github.io/delta-rs/) · [benchmark](https://www.politesi.polimi.it/handle/10589/229575) |

## Verdict

An independent master's thesis found delta-rs writes 10x to 40x faster and reads 47% to 40x faster than Hopsworks' Spark-based pipeline on small tables (1 GB - 100 GB, up to eight cores), so going JVM-free does pay off at that scale. But the baseline is a whole Kafka-plus-Spark ingestion pipeline writing a different table format (Hudi), not a Spark writer for Delta tables, so the ratio measures removing that pipeline rather than Rust against the JVM; a follow-up thesis on the same platform measured an Iceberg-based Python writer up to 7 times faster than delta-rs on large tables.

**Why tier B:** Measured by a Politecnico di Milano/KTH master's student working with Hopsworks, not by the delta-rs maintainers, with each configuration repeated fifty times (per the thesis PDF); the student did write the HopsFS storage backend that was measured. The machine (an AMD Threadripper PRO 5955WX workstation, virtualized and shared) and the per-table results are only in the thesis PDF, which the catalog's verifier cannot read; the quotable abstract gives only the ranges.

## Use it when

- Python or Rust services write or read small to medium Delta tables (gigabytes, not terabytes) and running a Spark cluster for each write costs more than the data does
- You want Delta tables usable from pandas, Polars, DuckDB or DataFusion without a JVM

## Skip it when

- Tables are large and writes need a cluster: the thesis only went up to 60M rows on eight cores, and delta-rs write latency improved only modestly as cores were added
- You need Delta features delta-rs has not implemented yet; check the protocol support table against your tables' reader and writer features

## How it is fast

delta-rs implements the Delta transaction log and Parquet writing natively on Arrow, so a Python process writes a DataFrame's Arrow buffers straight to object storage and commits the log itself. The legacy pipeline it replaced converted the columnar DataFrame to rows, sent them through Kafka one at a time, and waited for a Spark job to rebuild columns and write them, paying a JVM job's fixed start-up and scheduling cost on every write; for small tables that fixed cost is nearly all of the time.

## What it costs

- Write latency scales modestly with cores on one machine; there is no distributed execution
- Feature coverage of the Delta protocol trails Spark's reference implementation

## Problems with the evidence

- The 10x-40x baseline is Hopsworks' Kafka + Spark + Hudi ingestion pipeline, whose write time is dominated by a Spark materialization job and row-by-row Kafka upload; it is not a comparison with Spark writing the same Delta table
- Table format differs between the two sides (Hudi before, Delta after), so format overheads are mixed into the result
- Numbers beyond the abstract (per-table latencies, hardware) are in the thesis PDF only; delta-rs's HopsFS backend was written for the thesis by its author
- The 95% cost figure is first-party (Scribd created delta-rs) and is for kafka-delta-ingest as a whole, with no published method

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Results confirmed the superior performance of the delta-rs library over the Spark system in all write operations with a latency reduction from ten up to forty times. Delta-rs also surpassed the Spark alternative in read operations with a latency reduction of forty-seven percent, up to forty times.
>
> — [politesi.polimi.it/handle/10589/229575](https://www.politesi.polimi.it/handle/10589/229575)

> The system was then evaluated by performing and measuring read and write operations increasing the number of CPU cores up to eight.
>
> — [politesi.polimi.it/handle/10589/229575](https://www.politesi.polimi.it/handle/10589/229575)

> These findings encourage future research investigating Spark alternative when optimizing perfor- mance in small-scale (1 GB - 100 GB) data management systems.
>
> — [politesi.polimi.it/handle/10589/229575](https://www.politesi.polimi.it/handle/10589/229575)

> The hypothesis of this work is that the limitation is caused by Spark, which the system uses to write data on Apache Hudi tables.
>
> — [politesi.polimi.it/handle/10589/229575](https://www.politesi.polimi.it/handle/10589/229575)

> Data 11-dic-2024
>
> — [politesi.polimi.it/handle/10589/229575](https://www.politesi.polimi.it/handle/10589/229575)

> Compared to delta-rs, IcedHops demonstrates reduced write latency for large tables -- up to 7 times lower -- and equal read latency
>
> — [politesi.polimi.it/handle/10589/234607](https://www.politesi.polimi.it/handle/10589/234607)

> This talk discusses the kafka-delta-ingest connector that enabled Scribd to reduce data ingestion costs by 95%.
>
> — [delta.io/user-stories/scribd/](https://delta.io/user-stories/scribd/)

> Using Delta Lake with delta-rs avoids the JVM entirely.
>
> — [delta.io/blog/delta-lake-without-spark/](https://delta.io/blog/delta-lake-without-spark/)

> channel = "1.95.0"
>
> — [github.com/delta-io/delta-rs/blob/ad2cd77bc93caa4cc05d2162e224d427d…](https://github.com/delta-io/delta-rs/blob/ad2cd77bc93caa4cc05d2162e224d427de02a8bd/rust-toolchain.toml)

> license = "Apache-2.0"
>
> — [github.com/delta-io/delta-rs/blob/ad2cd77bc93caa4cc05d2162e224d427d…](https://github.com/delta-io/delta-rs/blob/ad2cd77bc93caa4cc05d2162e224d427de02a8bd/Cargo.toml)

</details>
