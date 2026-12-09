# riker (Picard-compatible sequencing QC metrics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust rewrite of Picard's QC metrics tools; 12-38x faster than Picard single-threaded and 1.2-1.4x faster than mosdepth for WGS depth in a public benchmark pipeline.

| | |
|---|---|
| **Beats** | Picard 3.4.0 CollectWgsMetrics, CollectHsMetrics, CollectRnaSeqMetrics and CollectMultipleMetrics (Java); mosdepth 0.3.14 for WGS depth |
| **Claimed result** | Single thread, cold cache: WGS depth 12.0x-12.9x faster than Picard CollectWgsMetrics (30x HG02675: 4:00 vs 51:12) and 1.20x-1.42x faster than mosdepth (4:00 vs 4:53 at 30x); exome 12.7x-13.6x faster than CollectHsMetrics; RNA-seq 31x-38x faster than CollectRnaSeqMetrics (paired-end: 0:37 vs 23:47). riker multi (4 threads) vs the Picard CMM+CWM bundle: 23.3x-28.3x. Peak RSS at or below ~1.2 GB vs 9.6 GB for Picard on RNA BAMs. |
| **Workload** | 1000 Genomes WGS BAMs at 4x-30x, the GIAB Ashkenazi exome trio and two ENCODE RNA-seq BAMs; wall time per tool with the page cache dropped before each run, read and base filters harmonized across tools. |
| **Metric** | time |
| **Hardware** | AWS m8a.2xlarge: 8 vCPU AMD EPYC 9R45, 32 GB RAM, gp3 EBS at 1000 MiB/s |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | riker 0.4.0 built with cargo-multivers (x86-64 v1/v2/v4 variants) on stable Rust; version not stated |
| **Measured** | 2026-07-06 |
| **Last commit** | 2026-11-09 |
| **Platforms** | Linux and macOS (single static executable) |
| **Install** | conda install -c bioconda riker, or cargo install riker-ngs |
| **Links** | [repository](https://github.com/fulcrumgenomics/riker) · [documentation](https://docs.rs/riker-ngs) · [benchmark](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md) |

## Verdict

In a published, reproducible pipeline on one AWS host with cold caches, riker computed WGS depth metrics 12.0-12.9x faster than Picard CollectWgsMetrics, exome metrics 12.7-13.6x faster than CollectHsMetrics, and RNA-seq metrics 31-38x faster than CollectRnaSeqMetrics, single-threaded. It also beat mosdepth by 1.20-1.42x while filtering on base quality, which mosdepth does not. Each cell is a single replicate.

**Why tier A:** The Snakemake benchmark pipeline, install script and tool versions are public, with the instance type, CPU, OS, storage and cache handling stated, and riker built with cargo-multivers as the bioconda recipe does. First-party, one replicate per cell, and the rustc version is only pinned to stable.

## Use it when

- You run Picard CollectWgsMetrics, CollectHsMetrics, CollectRnaSeqMetrics or CollectMultipleMetrics on many samples
- You want several QC metric families from one read of each BAM
- You need base-quality-aware depth (Picard semantics) at mosdepth speed or better

## Skip it when

- Downstream tools parse Picard's exact metrics file format: riker writes plain one-table TSVs
- You need bit-identical Picard metric values: Turbo Picard's README reports riker wgs output differing from Picard

## How it is fast

No JVM, and a single pass over the BAM can compute WGS, alignment, insert-size, GC-bias and hybrid-capture metrics together (riker multi), where Picard needs separate invocations that each re-read the file. It also threads, which Picard's metrics tools do not.

## What it costs

- Output format differs from Picard's, so parsers need updating
- Covers only Picard's metrics tools, not MarkDuplicates or sorting

## Problems with the evidence

- One replicate per timed cell on one host; benchmark used riker 0.4.0, while the repository is now at 0.5.0
- Turbo Picard's README (a competing project) times riker wgs 0.5.0 and reports its output differs from Picard; it also has riker 1.3x slower than Turbo Picard at 4x but faster at 30x
- mosdepth does no base-quality filtering, so the riker vs mosdepth comparison has riker doing more work

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> - **Instance:** AWS `m8a.2xlarge` — 8 vCPU AMD EPYC 9R45, 32 GB RAM.
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> - **OS:** Ubuntu 24.04 (glibc 2.39)
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> - **Tool versions:** riker 0.4.0 (built from source exactly the say the bioconda recipe does it), Picard 3.4.0 on OpenJDK 25.0.2, mosdepth 0.3.14, RustQC 0.2.1, samtools 1.23.1 — every comparator from bioconda.
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> - **Scale:** 92 timed cells, 1 replicate each
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> ## The 2026-07-06 run
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> Every timed cell drops the OS page cache immediately before the tool runs
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | HG02675 | 4×  | 7.1 GB  | 0:51 | 10:13 | 1:12 | **12.0×** | **1.42×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | HG00188 | 30× | 37.5 GB | 3:46 | 48:43 | 4:31 | **12.9×** | **1.20×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | HG02675 | 30× | 41.1 GB | 4:00 | 51:12 | 4:53 | **12.8×** | **1.22×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | HG02675 | 4×  | 0:45 | 17:18 (7:09 + 10:08)     | **23.3×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | HG00188 | 30× | 3:05 | 1:27:14 (38:27 + 48:47)  | **28.3×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | HG003 | 9.0 GB  | 0:48 | 10:54 | **13.6×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | HG004 | 10.2 GB | 0:55 | 11:35 | **12.7×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | ENCFF028IUE | single-end | 2.7 GB | 31.4 M | 0:22 | 11:33 | 6:52 | **31×** | **18.5×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> | ENCFF482AEE | paired-end | 4.2 GB | 54.7 M | 0:37 | 23:47 | 13:04 | **38×** | **21.1×** |
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> riker's peak resident set stays at or below ~1.2 GB across every workload.
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> Picard `CollectRnaSeqMetrics` peaks at 9.6 GB and RustQC at 15 GB
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> riker and Picard filter on base quality (BQ ≥ 20); mosdepth has no switch for it.
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/README.md)

> Building riker with cargo-multivers (x86-64 v1/v2/v4 variants)
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/benchmark-pipeline/install.sh)

> Starting fresh also made it easy to compute _all_ the metrics in a single pass over the input via one `multi` command
>
> — [github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d1…](https://github.com/fulcrumgenomics/riker/blob/629bd9cec6d1a5a1b7a54043eb1d162696295a82/README.md)

> `riker wgs` uses simplified TSV output and documented metric differences.
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

</details>
