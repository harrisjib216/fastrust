# polars-bio (genomic interval operations for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust + Python` · `Apache-2.0` · 🟢 active

> Genomic interval operations for Polars and pandas on a Rust/DataFusion core, 6.5x to 38x faster than Bioframe in its peer-reviewed benchmark.

| | |
|---|---|
| **Beats** | Bioframe 0.7.2 (pandas-based genomic intervals); PyRanges, pybedtools, PyGenomics and GenomicRanges also measured |
| **Claimed result** | Real data: overlap 6.5x, nearest 15.5x, count_overlaps 38x and coverage 15x faster than Bioframe; synthetic equal-sized sets: 1.6x, 5.5x, 6x and 6x. Smallest overlap case (S-size 1-2) on an Apple M3 Max: polars_bio 0.033394 s vs bioframe 0.101119 s and pyranges0 0.025589 s. |
| **Workload** | Interval overlap, nearest, count_overlaps and coverage between pairs of genomic interval sets from the AIList benchmark datasets (up to about 10^7 vs 1.2x10^6 intervals for the real-data comparison), single-threaded unless stated. |
| **Metric** | time and peak memory |
| **Hardware** | Apple M3 Max (16 cores, 64 GB) for the macOS runs; AMD Genoa and Intel Emerald Rapids Linux machines also used |
| **OS** | macOS 15.2 and Linux |
| **Toolchain** | Python 3.12.4; Rust build settings not stated |
| **Measured** | 2025 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Linux (x86_64, arm64), macOS (arm64, x86_64) and Windows wheels on PyPI |
| **Install** | pip install polars-bio |
| **Links** | [repository](https://github.com/biodatageeks/polars-bio) · [documentation](https://biodatageeks.org/polars-bio/) · [benchmark](https://github.com/biodatageeks/polars-bio/blob/a870b2eb43a488333babb7a96c3c01447142c1b2/README.md) |

## Verdict

The peer-reviewed paper (Bioinformatics, 2025) has polars-bio running overlap, nearest, count_overlaps and coverage 6.5x to 38x faster than Bioframe on a real dataset pair and 1.6x to 6x on synthetic ones, with far less memory in streaming mode. It is not the fastest everywhere: on the smallest overlap case on the project's own performance page PyRanges0 beats it.

**Why tier C:** From the authors, though peer-reviewed; benchmark code and datasets (AIList) are public and the machines are listed, but no Rust toolchain or build flags are given.

## Use it when

- Python genomics pipelines doing overlap, nearest or coverage on millions of intervals
- Data larger than memory, where the streaming mode keeps peak memory low

## Skip it when

- Small interval sets, where PyRanges can be as fast or faster

## How it is fast

Interval operations run in Rust on Apache DataFusion with Arrow memory, using dedicated interval-join operators from the authors' datafusion-bio-functions crates instead of pandas operations, multi-threaded and with an out-of-core streaming mode.

## What it costs

- Pulls in DataFusion and Arrow, a large native wheel
- Results come back as Polars or pandas frames with polars-bio's column conventions

## Problems with the evidence

- The benchmark is the authors' own, though published in a peer-reviewed journal
- Some timings exclude data loading for the other libraries but not for polars-bio's native reader
- Speedups vary widely with dataset shape (1.6x to 38x against Bioframe)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> our library runs overlap queries 6.5x, nearest queries 15.5x, count\_overlaps queries 38x, and coverage queries 15x faster than Bioframe.
>
> — [github.com/biodatageeks/polars-bio/blob/a870b2eb43a488333babb7a96c3…](https://github.com/biodatageeks/polars-bio/blob/a870b2eb43a488333babb7a96c3c01447142c1b2/README.md)

> the corresponding speedups are 1.6x, 5.5x, 6x, and 6x.
>
> — [github.com/biodatageeks/polars-bio/blob/a870b2eb43a488333babb7a96c3…](https://github.com/biodatageeks/polars-bio/blob/a870b2eb43a488333babb7a96c3c01447142c1b2/README.md)

> journal = {Bioinformatics},
>
> — [github.com/biodatageeks/polars-bio/blob/a870b2eb43a488333babb7a96c3…](https://github.com/biodatageeks/polars-bio/blob/a870b2eb43a488333babb7a96c3c01447142c1b2/README.md)

> cpu name: Apple M3 Max cpu cores: 16 memory: 64 GB
>
> — [biodatageeks.org/polars-bio/performance/](https://biodatageeks.org/polars-bio/performance/)

> bioframe 0.100738 0.101541 0.101119 0.25x polars_bio 0.032156 0.035501 0.033394 0.77x pyranges0 0.024100 0.028271 0.025589 1.00x
>
> — [biodatageeks.org/polars-bio/performance/](https://biodatageeks.org/polars-bio/performance/)

> Bioframe -0.7.2
>
> — [biodatageeks.org/polars-bio/performance/](https://biodatageeks.org/polars-bio/performance/)

</details>
