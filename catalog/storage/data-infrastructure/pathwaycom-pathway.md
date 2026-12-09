# Pathway (Python stream processing on a Rust engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · No open-source license · `Rust + Python` · `BUSL-1.1` · 🟢 active

> A Python stream processor on a Rust differential-dataflow engine; on par with Flink for WordCount, about 20x to 50x faster on iterative PageRank in its own 2023 runs.

| | |
|---|---|
| **Beats** | Apache Flink (default and minibatching set-ups); Spark Structured Streaming, Spark GraphX and Kafka Streams also measured |
| **Claimed result** | Streaming PageRank: an advantage over Flink with a factor of about 50x. Backfilling PageRank: approximately 20x faster than Flink on the first dataset; Flink ran out of memory or did not finish the full LiveJournal backfill within 2 hours on 6 cores. WordCount streaming: Flink and Pathway on par. |
| **Workload** | WordCount over 76 million words in streaming mode (latency vs throughput), and PageRank on LiveJournal-derived graphs in batch, streaming (results updated every 1000 edges) and backfilling modes, on up to 6 cores. |
| **Metric** | p95 latency, sustained throughput, total running time |
| **Hardware** | 12-core AMD Ryzen 9 5900X, 128 GB RAM, SSD; up to 6 cores used |
| **OS** | Linux (Docker containers) |
| **Measured** | 2023-06 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and macOS (Python 3.10+) |
| **Install** | pip install -U pathway |
| **Links** | [repository](https://github.com/pathwaycom/pathway) · [documentation](https://pathway.com/developers/) · [benchmark](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md) |

## Verdict

The authors' own write-up has Pathway on par with Flink on streaming WordCount latency, behind Spark GraphX on batch PageRank, and well ahead of Flink only on streaming and backfilling PageRank (about 50x and about 20x). The numbers are from mid-2023 and the detailed results are only in charts.

**Why tier D:** The benchmark code is public and the hardware is stated, but the results are published as images; the text gives only rounded factors.

## Use it when

- Incremental or iterative computations over streams (graph algorithms, temporal joins) that Flink handles poorly
- Teams that want a Python API without a JVM cluster

## Skip it when

- Simple stateless or windowed streaming, where Flink performed the same
- You need an OSI open-source licence: Pathway is under the Business Source License

## How it is fast

Pipelines written in Python compile to a Rust engine based on Differential Dataflow, which updates results incrementally from changes instead of recomputing, so iterative computations like PageRank only redo the work affected by new edges.

## What it costs

- Business Source License 1.1, not an OSI open-source licence
- A smaller connector and operator ecosystem than Flink or Spark

## Problems with the evidence

- All results are from the Pathway team and date from 2023
- Detailed numbers are only in charts
- Runs limited to 6 cores of one machine

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> all benchmarks were run on dedicated machines with: 12-core AMD Ryzen 9 5900X Processor, 128GB of RAM and SSD drives.
>
> — [github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9…](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md)

> Out of the four tested solutions, Flink and the Pathway Live Data Framework are on-par, both clearly outperforming Spark Structured Streaming and Kafka Streams.
>
> — [github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9…](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md)

> The fastest performance is achieved by the Spark GraphX implementation and the more aggressively-optimized Pathway Live Data Framework build.
>
> — [github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9…](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md)

> It is hard to say whether this advantage is “constant” (with a factor of about 50x) or increases “asymptotically” with dataset size.
>
> — [github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9…](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md)

> completing the first of the datasets considered approximately 20x faster than Flink.
>
> — [github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9…](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md)

> For backfilling on the complete LiveJournal dataset, Flink either ran out of memory or failed to complete the task on 6 cores within 2 hours, depending on the setup.
>
> — [github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9…](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md)

> The WordCount benchmarks are run on a dataset of 76 million words
>
> — [github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9…](https://github.com/pathwaycom/pathway-benchmarks/blob/26ed67dba581fcf3d3de9d49497f2c5ecca37905/README.md)

> license = "BUSL-1.1"
>
> — [github.com/pathwaycom/pathway/blob/c7895dfc607287890d00b990f136d95c…](https://github.com/pathwaycom/pathway/blob/c7895dfc607287890d00b990f136d95c7b07e512/Cargo.toml)

</details>
