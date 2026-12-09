# bqc (read QC and trimming on CBQ files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> All-in-one read QC tool that works on the binary CBQ format; about 2.4x faster than cutadapt and 4x faster than fastp in its own table, not the 4-8x its README headlines.

| | |
|---|---|
| **Beats** | cutadapt 5.2, fastp 1.0.1, atropos 1.1.32 and Trimmomatic 0.41 reading FASTQ |
| **Claimed result** | README: ~ 4-8x faster than the field with ~90% less memory. Table, 2M pairs, 8 threads, typical synthetic: bqc 1.59 s / 176 MB vs cutadapt 3.86 s / 50 MB, fastp 6.46 s / 1235 MB, trimmomatic 12.95 s, atropos 16.65 s. Real SRR8997011 subset: 1.23 s vs cutadapt 3.08 s and fastp 5.00 s. Against cutadapt that is about 2.4-2.5x (derived from page data). |
| **Workload** | Paired-end adapter, quality and length trimming of 2M synthetic 150 bp pairs and 2M real ~100 bp pairs, one matched configuration per tool; bqc reads CBQ (bqtools-encoded) and the others read FASTQ. |
| **Metric** | time and memory |
| **Hardware** | AMD Ryzen 7 5700X, 8 cores / 16 threads, 125 GB RAM |
| **OS** | Linux |
| **Toolchain** | cargo build --release, edition 2024, Rust 1.91+ |
| **Last commit** | 2026-09-10 |
| **Platforms** | Linux (single static binary) |
| **Install** | bioconda bqc, or cargo build --release |
| **Links** | [repository](https://github.com/hillerlab/bqc) · [benchmark](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md) |

## Verdict

The headline says about 4-8x faster than the field with about 90% less memory. In its own table bqc trimmed 2M pairs in 1.59 s against 3.86 s for cutadapt (2.4x) and 6.46 s for fastp (4.1x), and it used more memory than cutadapt (176 MB vs 50 MB). bqc also reads a pre-encoded, memory-mapped binary format (CBQ) while the other tools parse FASTQ, and the encoding step is excluded from timing.

**Why tier C:** First-party, with a benchmark script, matched per-tool configurations, the CPU, tool versions and build (cargo build --release, Rust 1.91+) stated. The input formats differ between tools and the conversion cost is left out.

## Use it when

- Your data is already stored as CBQ/BINSEQ, so no conversion step is needed
- You want exact deduplication with less memory than fastp's 4.2 GB

## Skip it when

- Your reads arrive as FASTQ and must be converted first: the conversion is not in the timings
- Memory is the constraint and you use cutadapt: cutadapt used less

## How it is fast

It reads and writes CBQ, a compact binary sequence format, through mmap and zstd instead of parsing gzip FASTQ text, and does trimming, filtering, UMI extraction and deduplication in one multithreaded pass.

## What it costs

- Requires the CBQ format (bqtools) on input and output

## Problems with the evidence

- CBQ encoding and decoding are excluded from timing, while the FASTQ tools pay their own parsing
- The ~90% memory saving holds against fastp and Trimmomatic, not cutadapt or atropos
- About 1.6 s versus 3.9 s per run: short runs where fixed costs matter
- No date stated; first-party

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> <mark>~ 4-8x faster</mark> than the field on typical data (fastp, cutadapt, atropos, trimmomatic), with 📉 <mark>~90% less memory</mark>.
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | typical | <mark>**bqc**</mark> | <mark>**1.59**</mark> | 176 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | typical | fastp | 6.46 | 1235 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | typical | cutadapt | 3.86 | 50 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | typical | atropos | 16.65 | 60 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | typical | trimmomatic | 12.95 | 1154 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | real | <mark>**bqc**</mark> | <mark>**1.23**</mark> | 103 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | real | fastp | 5.00 | 1240 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | real | cutadapt | 3.08 | 51 |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> the first 2M pairs `(head -$((P_REAL*4)) lines)` of real sequencing data `SRR8997011`
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/README.md)

> | CPU | AMD Ryzen 7 5700X, 8 cores / 16 threads |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

> | RAM | 125 GB |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

> | bqc | this tree, `cargo build --release` (edition 2024, rust 1.91+) |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

> | fastp | 1.0.1 (env `fastp`) |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

> | cutadapt | 5.2 (env `cutadapt`) |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

> | multi-threaded | `-T 8` | `-w 8` | `-j 8` | `--threads 8` | `-threads 8` |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

> - bqc reads CBQ and writes CBQ; FASTQ tools read plain FASTQ (the real subsample is plain text). Times include each platform's I/O (CBQ mmap + zstd vs streaming text) but not conversion (encode/decode excluded; only bqc's own decode is not timed, the harness decodes post-run).
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

> | `typical` | 2M pairs | 150 bp; 30% read-through (insert 10–149); 10% Q2 tails |
>
> — [github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e55…](https://github.com/hillerlab/bqc/blob/4fb48d677c60c3608e3b57f722fde67a81e5525f/assets/bench/bench.md)

</details>
