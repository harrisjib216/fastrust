# bonefish (long-read aligner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust long-read aligner using minimap2's method and scoring; ONT reads to a sorted BAM about 3x faster than minimap2 plus samtools sort with the same variant-calling accuracy.

| | |
|---|---|
| **Beats** | minimap2 2.31 (-ax lr:hq, splice presets) piped to samtools sort |
| **Claimed result** | 16 threads, Intel Core i5-12600K: HG002 27x ONT reads to sorted, indexed BAM 38.4 min vs 114.8 min for minimap2 + samtools sort (3.0x), CPU time 6.8 h vs 25.3 h. Aligner alone: 65 s vs 542 s on ultra-long DNA (8.3x), 44 s vs 202 s on a genome-wide sample (4.6x), 227 s vs 1,223 s on cDNA (5.4x), 177 s vs 456 s on direct RNA (2.6x). |
| **Workload** | Oxford Nanopore R10.4.1 GIAB HG002/HG005/HG001 DNA, cDNA and direct RNA reads aligned to GRCh38 no-alt; variant calls scored with Clair3/rtg vcfeval and Sniffles2/Truvari against GIAB truth sets. |
| **Metric** | time |
| **Hardware** | Intel Core i5-12600K (16 threads, AVX2), 31 GB RAM, NVMe SSD |
| **OS** | Linux |
| **Measured** | 2026-10-15 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Linux x86_64 and arm64, macOS Apple silicon; AVX-512, AVX2 and NEON kernels chosen at run time |
| **Install** | cargo install bonefish-aligner --features jemalloc, or prebuilt release binaries |
| **Links** | [repository](https://github.com/DylanCosto/bonefish) · [documentation](https://docs.rs/bonefish-aligner) · [benchmark](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md) |

## Verdict

On whole human ONT genomes, reads to a sorted, indexed BAM took 38.4 min against 114.8 min for minimap2 plus samtools sort (3.0x), using 6.8 h of CPU against 25.3 h, with the same SNP and indel F1 against GIAB. The aligner alone was 4.0-8.3x faster on DNA. About 5-10% of primary alignments differ from minimap2's, and the process peaks at 19.9 GB of memory.

**Why tier C:** First-party. Machine, thread count, minimap2 version, datasets, commands and per-run validation reports are in the repository, but no build flags or rustc version are given for the timed builds, and each comparison is a single run on a desktop.

## Use it when

- You align ONT DNA, cDNA or direct RNA, or PacBio HiFi DNA, with minimap2 and the alignment step dominates pipeline cost
- You want reads straight to a sorted, indexed BAM with dorado's tags kept

## Skip it when

- You need short-read, assembly or Iso-Seq presets, or CRAM output
- You need output identical to minimap2: 5-10% of primary alignments differ or move
- Your reads are low accuracy (about 93% identity), where minimap2 map-ont maps about 1% more reads

## How it is fast

It keeps minimap2's seed-chain-align method and scoring but does much less dynamic-programming alignment: narrower adaptive DP bands, gaps tried first without indels and long gaps split at unique matches, and each cDNA chain aligned once for both strands. On top of that are hand-written AVX-512, AVX2 and NEON kernels, multithreaded I/O and a built-in BAM sorter that replaces the samtools sort step.

## What it costs

- Peak memory 19.9 GB, against 16.9 GB for minimap2 plus 7.2 GB for the separate sort
- Heuristic DP banding means some alignments differ from minimap2's

## Problems with the evidence

- Single runs on one desktop; the HG005 v0.1.5 run was disturbed by a concurrent download, so its timing is from v0.1.1
- Most per-dataset aligner-alone timings were made with v0.1.1-equivalent builds
- First-party; no independent benchmark found

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> All figures compare bonefish with minimap2 2.31 (`-ax lr:hq`, minimap2's preset for accurate Nanopore reads) on the same reads, reference (GRCh38 no-alt analysis set) and machine.
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> **Machine.** Intel Core i5-12600K (16 threads, AVX2), 31 GB RAM, NVMe SSD, Linux; 16 threads for both aligners.
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> | reads to sorted, indexed BAM | 114.7 min | **34.8 min (3.3x)*** | 114.8 min | **38.4 min (3.0x)** |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> | CPU time | 25.3 h | 6.9 h | 25.3 h | 6.8 h |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> | peak memory (process) | 16.7 GB + sort 7.3 GB | 19.9 GB | 16.9 GB + sort 7.2 GB | 19.9 GB |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> | primary alignments identical / moved | | 90.6% / 1.1% | | 95.0% / 1.4% |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> bonefish v0.1.5 (15 Oct; minimap2 results from 12 Oct)
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> the v0.1.5 run of HG005 shared its NTFS drive with a download, which stalled the sort's final write
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> The whole-genome section was re-run with v0.1.5; the other sections are v0.1.1.
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/docs/benchmarks.md)

> | HG002, 27x | 115 min | **38 min** | 0.9971 / 0.9971 | 0.8737 / 0.8737 | 0.8055 / 0.8053 |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> | DNA, HG002 ultra-long (3.4 Gbp) | 542 s | 65 s | 8.3x |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> | DNA, HG001 genome-wide sample (2.7 Gbp) | 202 s | 44 s | 4.6x |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> | DNA, HG002 R9.4.1 chr20 (4.6 Gbp) | 412 s | 103 s | 4.0x |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> | cDNA, HG002 PCS114 (809k reads) | 1,223 s | 227 s | 5.4x |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> | direct RNA, HG002 RNA004 (902k reads) | 456 s | 177 s | 2.6x |
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> Most of the speed comes from doing less dynamic-programming (DP) alignment:
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> - **SIMD kernels:** hand-written AVX-512, AVX2 and NEON kernels for chaining, DP, seeding and sorting, chosen at run time.
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> - On low-accuracy reads (about 93% identity), minimap2's `map-ont` maps about 1% more reads.
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

> bonefish is a fork of [rammap](https://github.com/jwanglab/rammap), a pure-Rust reimplementation of [minimap2](https://github.com/lh3/minimap2) by Heng Li.
>
> — [github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c…](https://github.com/DylanCosto/bonefish/blob/e062df013983b841a5599c02879196c3602a64df/README.md)

</details>
