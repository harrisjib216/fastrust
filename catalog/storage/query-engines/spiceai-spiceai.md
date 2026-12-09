# Spice.ai OSS (Cayenne accelerator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> SQL federation and acceleration runtime on DataFusion; its Cayenne accelerator beats plain DataFusion hot on ClickBench, but not standalone DuckDB as its blog implies.

| | |
|---|---|
| **Beats** | DuckDB: in Spice's test, DuckDB v1.4.2 as Spice's own file-mode accelerator; on ClickBench, standalone DuckDB with its native format, plus Apache DataFusion over Parquet, the engine Spice is built on |
| **Claimed result** | Spice blog: "Cayenne was 14% faster than DuckDB file mode, and used 3.4x less memory" on ClickBench and "accelerated TPC-H queries 1.4x faster than DuckDB (file mode)" at SF100, against DuckDB v1.4.2 with Spice v1.9.0. ClickBench, c6a.4xlarge, Spice v2.3.1 with Cayenne (2026-09-20) vs DuckDB (2026-11-12): load 137 s vs 111 s, data 16613805752 vs 20453011456 bytes. Summed hot time 34.65 vs 25.35 s and cold 195.37 vs 115.08 s, and by ClickBench's geometric mean of (10 ms + time) ratios Cayenne is 1.34x slower hot and 2.21x slower cold, faster on 8 of 43 hot queries (derived from page data). Against DataFusion over one Parquet file (2026-11-12) it is 1.36x faster hot (34.65 vs 46.21 s summed) and 1.55x slower cold, and against ClickHouse (2026-12-09) 4.05x slower hot (derived from page data). Spice querying the Parquet file without acceleration is level with DataFusion hot, 42.56 vs 46.21 s summed and 1.01x slower by geometric mean (derived from page data). |
| **Workload** | ClickBench: the 100-million-row hits table. Spice loads hits.parquet into a disk-backed Cayenne acceleration and answers the 43 queries through its HTTP SQL API, with the results cache off; DuckDB loads into its own database file; DataFusion reads the Parquet file in place. Three runs per query, the first after a restart and page-cache drop. Spice's own test: TPC-H SF100 and ClickBench in the Spice runtime, Cayenne against the DuckDB accelerator in file mode. |
| **Metric** | query time (cold and hot); memory in Spice's own test |
| **Hardware** | ClickBench: AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB, 500 GB gp2). Spice's test: "16 vCPU / 64 GiB RAM instance (AWS c6i.8xlarge equivalent)" with local NVMe |
| **OS** | Ubuntu 24.04 (ClickBench) |
| **Toolchain** | Spice.ai OSS v2.3.1 release binary (ClickBench); Spice v1.9.0 and DuckDB v1.4.2 (Spice's test); DuckDB and DataFusion from their ClickBench install scripts |
| **Measured** | 2026-09-20 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS and Windows (WSL) binaries, Docker and Kubernetes |
| **Install** | curl -fsSL https://install.spiceai.org \| sh (or brew install spiceai/spiceai/spice), then define datasets with acceleration engine: cayenne in spicepod.yaml |
| **Links** | [repository](https://github.com/spiceai/spiceai) · [documentation](https://spiceai.org/docs) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/spiceai-cayenne/results/20260920/c6a.4xlarge.json) |

## Verdict

Spice's claim that Cayenne is 14% faster than DuckDB on ClickBench (1.4x on TPC-H SF100) compares two accelerators inside Spice v1.9.0 in December 2025, and can no longer be rerun: the DuckDB accelerator was removed in v2.5. On ClickBench's own harness, Spice v2.3.1 with Cayenne was slower than standalone DuckDB on the same c6a.4xlarge: 1.34x hot and 2.2x cold by geometric mean, faster on 8 of 43 hot queries. It does beat plain DataFusion over Parquet when hot (1.36x by geometric mean, 33 of 43 queries), so the accelerator adds speed over the engine it sits on, but not past DuckDB.

**Why tier B:** The ClickBench runs use public scripts on a stated machine with Spice pinned to v2.3.1 and results committed by ClickHouse; the Spice entries were written to match Spice's own ClickBench setup. Spice's DuckDB comparison is first-party, gives the machine and versions, and shows results only in charts.

## Use it when

- You already serve queries through Spice and want accelerated datasets: Cayenne was 1.36x faster hot than DataFusion over Parquet on ClickBench
- You need to federate queries across several sources and keep hot working sets local, which a standalone engine does not do

## Skip it when

- You want the fastest single-node analytics on one dataset: standalone DuckDB was 1.34x faster hot and 2.2x faster cold, ClickHouse 4x faster hot
- Your workload is mostly cold queries: Cayenne was 1.55x slower cold than DataFusion reading Parquet directly

## How it is fast

Spice federates SQL over databases, warehouses and lakes through Apache DataFusion and can materialise a dataset locally in an accelerator. Cayenne stores the accelerated copy as Vortex files, with lightweight encodings that can be scanned without full decompression and fast random access, plus a SQLite-backed metadata layer instead of a single database file. Against querying Parquet in place, that saves decoding work on repeated queries, which is where its hot-run lead over DataFusion comes from; cold runs pay for restarting the runtime and reading a larger accelerated copy.

## What it costs

- Accelerating means loading a copy: 137 s and 16.6 GB for the hits table, against DataFusion reading the 14.8 GB Parquet file in place
- A runtime with a much larger surface (federation, search, AI APIs) than an embedded engine, and a recent Rust toolchain to build from source

## Problems with the evidence

- Spice's 14% and 1.4x figures compare accelerators inside Spice v1.9.0 against DuckDB v1.4.2, are shown only in charts, and the DuckDB accelerator was removed in v2.5, so the comparison cannot be rerun on current Spice
- Spice's test machine is described as 16 vCPU / 64 GiB and as "c6i.8xlarge equivalent", which has 32 vCPU
- ClickBench times Spice through its HTTP API with JSON results, while DuckDB and DataFusion run through their CLIs, which costs Spice some time on the shortest queries
- The ClickBench runs are two months apart (Spice September 2026, DuckDB and DataFusion November 2026), and Spice has since moved to v2.4 and v2.5

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> We benchmarked Cayenne against DuckDB v1.4.2 using industry standard benchmarks (TPC-H SF100 and ClickBench), comparing both query performance and memory efficiency.
>
> — [spice.ai/blog/introducing-spice-cayenne-data-accelerator](https://spice.ai/blog/introducing-spice-cayenne-data-accelerator)

> All tests ran on a 16 vCPU / 64 GiB RAM instance (AWS c6i.8xlarge equivalent) with local NVMe storage.
>
> — [spice.ai/blog/introducing-spice-cayenne-data-accelerator](https://spice.ai/blog/introducing-spice-cayenne-data-accelerator)

> Cayenne was tested with Spice v1.9.0
>
> — [spice.ai/blog/introducing-spice-cayenne-data-accelerator](https://spice.ai/blog/introducing-spice-cayenne-data-accelerator)

> Figure 4: Cayenne accelerated TPC-H queries 1.4x faster than DuckDB (file mode) and used nearly 3x less memory
>
> — [spice.ai/blog/introducing-spice-cayenne-data-accelerator](https://spice.ai/blog/introducing-spice-cayenne-data-accelerator)

> Figure 5: Cayenne was 14% faster than DuckDB file mode, and used 3.4x less memory.
>
> — [spice.ai/blog/introducing-spice-cayenne-data-accelerator](https://spice.ai/blog/introducing-spice-cayenne-data-accelerator)

> On TPC-H SF-100, Spice Cayenne runs 1.4x faster than DuckDB file mode and uses 3x less memory, and 14% faster and 3.4x less memory on ClickBench.
>
> — [spice.ai/blog/vortex-at-spice-ai-the-columnar-format-for-data-inten…](https://spice.ai/blog/vortex-at-spice-ai-the-columnar-format-for-data-intensive-workloads)

> the DuckDB acceleration engine was removed in v2.5 (#15684), so a Spicepod cannot accelerate into DuckDB.
>
> — [github.com/spiceai/spiceai/blob/9ea6cd492619845e60fa88b634ee05aba54…](https://github.com/spiceai/spiceai/blob/9ea6cd492619845e60fa88b634ee05aba548b3f5/docs/dev/cayenne_vs_duckdb_benchmarks.md)

> "system": "Spice.ai OSS (Cayenne)", "date": "2026-09-20", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/spiceai-cayenne/results/20260920/c6a.4xlarge.json)

> "load_time": 137, "data_size": 16613805752,
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/spiceai-cayenne/results/20260920/c6a.4xlarge.json)

> https://github.com/spiceai/spiceai/releases/download/v2.3.1/$asset
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/spiceai-cayenne/install)

> The SQL results cache (enabled by default in Spice) is disabled in   `spicepod.yaml` per the benchmark caching rules.
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/spiceai-cayenne/README.md)

> # Reads a SQL query from stdin, runs it via the Spice HTTP API.
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/spiceai-cayenne/query)

> "system": "Spice.ai OSS (Parquet, single)", "date": "2026-09-20", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/spiceai-parquet/results/20260920/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/duckdb/results/20261112/c6a.4xlarge.json)

> "load_time": 111, "data_size": 20453011456,
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/duckdb/results/20261112/c6a.4xlarge.json)

> "system": "DataFusion (Parquet, single)", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/datafusion/results/20261112/c6a.4xlarge.json)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/clickhouse/results/20261209/c6a.4xlarge.json)

> All tests were originally run on AWS c6a.4xlarge EC2 VMs with 500 GB gp2 disks.
>
> — [github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d…](https://github.com/ClickHouse/ClickBench/blob/d82763be7cdaa6883c1c2e007727d1b3996b538e/README.md)

</details>
