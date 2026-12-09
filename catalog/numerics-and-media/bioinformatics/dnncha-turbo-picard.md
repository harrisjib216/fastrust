# Turbo Picard (native Rust Picard commands)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with HTSlib and libdeflate for BAM/CRAM I/O)` · `MIT` · 🟢 active

> Native Rust reimplementation of 35 Picard commands with Picard-checked output; MarkDuplicates 3.6x faster and CollectWgsMetrics 26x faster than Picard on a 36x genome.

| | |
|---|---|
| **Beats** | Broad Institute Picard 3.4.0/3.5.0 (Java) MarkDuplicates, CollectWgsMetrics, SortSam and other commands; samtools markdup and FastDup for duplicate marking |
| **Claimed result** | ~36x GRCh38 WGS (740,367,510 records), 8 vCPU: MarkDuplicates 59m 01s vs 3h 30m 07s for Picard 3.4.0 (3.6x faster, 97x less RAM, 4.3x more temp disk); CollectWgsMetrics 5m 08s vs 2h 13m 55s (26x faster). 4x WGS CollectWgsMetrics on an i7-8700: ~47x faster than single-threaded Picard and 1.3x faster than riker; at 30x, riker was faster (147.4 s vs 193.5 s). Duplicate marking on 1 pinned CPU, paired-600k: 1.054 s vs 1.982 s for samtools markdup and 5.423 s for Picard (5.15x). |
| **Workload** | Picard command replacements on 1000 Genomes HG02675 GRCh38 BAMs (4x, 15x, ~36x) and small fixtures; wall time and peak RSS, Picard output parity checked per run. |
| **Metric** | time and memory |
| **Hardware** | 8 vCPU / 50 GB RAM cloud host (Intel Xeon, Host A) for the ~36x run; Intel i7-8700 for the coverage comparison; 1 pinned x86_64 CPU for duplicate marking |
| **OS** | Linux x86_64 |
| **Measured** | 2026-11-23 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux x86_64 and ARM64, macOS Intel and Apple Silicon |
| **Install** | pip install turbo-picard, or bioconda turbo-picard |
| **Links** | [repository](https://github.com/dnncha/turbo-picard) · [documentation](https://turbo-picard.readthedocs.io/en/latest/) · [benchmark](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md) |

## Verdict

On a ~36x 1000 Genomes BAM, MarkDuplicates ran 3.6x faster than Picard 3.4.0 with 97x less RAM and CollectWgsMetrics 26x faster, with outputs checked against Picard. On one pinned CPU it marked duplicates in 1.054 s against 1.982 s for samtools markdup and 5.423 s for Picard. The 30x numbers are single runs on a cloud VM, and the 85-270x small-fixture figures mostly measure JVM startup, which the authors say themselves.

**Why tier C:** First-party. Benchmark runners and saved bundles are in the repository and the CPU is named for some runs, but whole-genome runs are single runs on an 8-vCPU cloud host, and no rustc version or build flags are given.

## Use it when

- Your pipeline calls Picard MarkDuplicates, CollectWgsMetrics, SortSam or similar and you want lower wall time and much lower memory with the same outputs
- You want a per-command rollout: unsupported commands or flags fall back to upstream Picard

## Skip it when

- You need commands or options outside its native scope and cannot install Picard as a fallback
- You run deep (30x) WGS coverage metrics and only care about speed: riker was faster there in the project's own table

## How it is fast

It removes the JVM (startup and heap) on supported commands, streams BAM/CRAM through HTSlib and libdeflate instead of Java codecs, avoids repeated decompression passes, and uses bounded external sorting so memory stays in the hundreds of megabytes.

## What it costs

- Only a subset of Picard commands is native; the rest need Java and the Picard jar
- Some chart PDFs are lightweight summaries rather than Picard's R-rendered plots

## Problems with the evidence

- The 30x whole-genome numbers are single runs; the parity-exact MarkDuplicates build ran on a different host (AMD EPYC) from the timed Picard run
- The 4x coverage comparison gives Turbo Picard 6 workers against single-threaded Picard
- The 22.88x-272.12x small-fixture suite is dominated by JVM startup and does not predict whole-genome ratios, as the README notes
- Some newer speedups (PR #76, Apple M5) are marked indicative only: raw runs were not retained
- MarkDuplicates used 4.3x more temporary disk than Picard in the 30x run

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Turbo Picard removes the JVM on native paths, streams directly through HTSlib/libdeflate, uses bounded external sorting, and validates outputs against Picard 3.4.0 and 3.5.0 in CI.
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> 1000 Genomes `HG02675` (`ERR3242389`, 740,367,510 records, ~36x GRCh38 BAM) · 8 vCPU / 50 GB RAM · single run per tool
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | **`MarkDuplicates`** | **Turbo Picard** `9a15db96` (Host A) | **59m 01s** | **355 MB** | 99.2 GB | **3.6x faster · 97x less RAM** · 4.3x more temp disk (#86) |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | `MarkDuplicates` | Picard 3.4.0 (`-Xmx32g`, Host A) | 3h 30m 07s | 34.4 GB | **23.3 GB** | 1.0x reference |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | **`CollectWgsMetrics`** | **Turbo Picard** `9a15db96` (Host A) | **5m 08s** | **352 MB** | — | **26x faster · 11x less RAM** |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | `CollectWgsMetrics` | Picard 3.4.0 (`-Xmx8g`, Host A) | 2h 13m 55s | 4.0 GB |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> Different CPU host (AMD EPYC vs Intel Xeon)
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> 1000 Genomes `HG02675` GRCh38 alignments · Intel i7-8700 · 6 threads (Picard 1T) · cold page cache
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> **~47x faster vs Picard · 1.3x faster & 4.0x less RAM vs Riker**
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | **30x WGS** | Turbo Picard *(pre-PR #76)* | 193.5 s | **412 MB** |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | 30x WGS | `riker wgs` 0.5.0 (6 threads) | **147.4 s** | 510 MB |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> Linux x86_64 · **1 pinned CPU** · BAM compression level 5
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | **`paired-600k`** | **Turbo Picard** | **1.054 s** | **94.1 MiB** | **5.15x** |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | `paired-600k` | `samtools markdup` | 1.982 s | 235.7 MiB | 2.74x |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> | `paired-600k` | Picard 3.4.0 | 5.423 s | 1,052.6 MiB | 1.00x |
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> `samtools markdup` requires query-grouped `fixmate -m` and coordinate sorting, so its timer includes those preparation stages from a coordinate-sorted BAM.
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> (where JVM startup contributes materially and does not by itself predict whole-genome ratios)
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

> The raw runs, input hashes and exact options were not retained, so treat these as indicative until a benchmark bundle is checked in
>
> — [github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c…](https://github.com/dnncha/turbo-picard/blob/bb23669b5299d7ed80b4231cdbed44c7afbc4f7d/README.md)

</details>
