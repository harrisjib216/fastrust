# rustar-aligner (Rust reimplementation of the STAR RNA-seq aligner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT AND BSD-2-Clause` · 🟢 active

> STAR-compatible RNA-seq aligner in Rust; 1.5-1.8x faster than STAR 2.7.11b with 4-8x less memory on yeast and chr21, outputs matching STAR in the parity suite.

| | |
|---|---|
| **Beats** | STAR 2.7.11b (C++) release binary, same flags |
| **Claimed result** | Alignment wall time, STAR vs rustar-aligner: yeast 1M pairs 131.9 s vs 85.4 s (8 threads) and 128.2 s vs 81.6 s (16 threads); human chr21 2M pairs 1,073 s vs 594 s (16 threads); about 1.5x to 1.8x (derived from page data). Peak RSS 1.26 GB vs 0.23 GB and 2.05 GB vs 0.52 GB. Index build slower: chr21 12.4 s vs 10.5 s |
| **Workload** | Paired-end RNA-seq alignment of 1M yeast pairs (150 bp, ERR12389696 subsample) and 2M human chr21 pairs (75 bp) to small-genome indices, unsorted BAM output, warm page cache |
| **Metric** | wall time and peak RSS |
| **Hardware** | Intel i7-11800H, 8 cores |
| **OS** | Linux |
| **Toolchain** | cargo build --release at commit e598b5d (rustc version not stated) |
| **Measured** | 2026-10-28 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and macOS (build from source) |
| **Install** | git clone https://github.com/scverse/rustar-aligner && cd rustar-aligner && cargo build --release |
| **Links** | [repository](https://github.com/scverse/rustar-aligner) · [documentation](https://github.com/scverse/rustar-aligner#readme) · [benchmark](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md) |

## Verdict

On an 8-core i7-11800H with BAM output, rustar-aligner mapped 1M yeast pairs in 85.4 s against STAR's 131.9 s at 8 threads (about 1.5x) and 2M human chr21 pairs in 594 s against 1,073 s at 16 threads (about 1.8x), with 4x to 8x less peak memory, while its parity suite reports byte-identical indices and alignments matching STAR record for record apart from listed residual differences. Index builds were about 1.2x slower. These are small genomes on a laptop CPU, the chr21 figure is a single run, and whole-genome server numbers are not yet published.

**Why tier C:** First-party; CPU, thread counts, commit, STAR version, exact command and a reproducing script with public data are given, but there are few repetitions (median of 3 for yeast, one run for chr21) and no rustc version.

## Use it when

- You run STAR-style RNA-seq or STARsolo alignment and want lower memory and deterministic, input-order output at any thread count
- You need STAR-compatible indices and command-line flags in a Rust codebase

## Skip it when

- You align to whole human or mouse genomes in production: published timings are for yeast and single chromosomes only
- You rely on STAR's --genomeLoad shared-memory modes, which are accepted but have no effect

## How it is fast

Reimplements STAR's seed search and stitching with the same index format; the index is memory-mapped, so only touched pages count toward RSS, and output is written in input order. The README does not attribute the alignment speedup to any single change.

## What it costs

- Some residual single-read differences from STAR (CB_UMI_Complex matching, EndToEnd edge cases) remain

## Problems with the evidence

- First-party benchmark on a laptop CPU; chr21 is a single run
- Small genomes only; the README says whole-genome numbers on server hardware are still to come
- Index generation is slower than STAR's
- Much of the code was written with an AI coding assistant, per the README

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Measured on 2026-10-28 with `main` at e598b5d and the STAR 2.7.11b release binary, 8 threads, on an 8-core Intel i7-11800H.
>
> — [github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c…](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md)

> Same machine, inputs read from a warm page cache, `--outSAMtype BAM Unsorted`. Yeast is the median of 3 alternating runs; chr21 is a single run.
>
> — [github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c…](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md)

> | Yeast, 1M pairs (150 bp) | 8 | 131.9 s | 85.4 s | 1.26 GB | 0.23 GB | | Yeast, 1M pairs (150 bp) | 16 | 128.2 s | 81.6 s | 2.18 GB | 0.28 GB | | Human chr21, 2M pairs (75 bp) | 16 | 1,073 s | 594 s | 2.05 GB | 0.52 GB |
>
> — [github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c…](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md)

> Index builds at 8 threads are slower than STAR's (yeast 3.0 s vs 2.5 s, chr21 12.4 s vs 10.5 s, mouse chr19 20.2 s vs 16.0 s)
>
> — [github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c…](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md)

> rustar-aligner memory-maps the index, so its peak RSS counts only the index pages a run touches. These are small genomes; whole-genome numbers on server hardware are still to come.
>
> — [github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c…](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md)

> with more than one thread STAR writes reads in a thread-dependent order, while rustar-aligner always writes them in input order.
>
> — [github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c…](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md)

> **`--genomeLoad`** is accepted but has no effect
>
> — [github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c…](https://github.com/scverse/rustar-aligner/blob/4d1a36d8c961f0c48f12116f3e5c2ddc49d54a2b/README.md)

</details>
