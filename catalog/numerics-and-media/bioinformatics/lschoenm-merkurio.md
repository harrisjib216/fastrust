# MerKurio (k-mer based read extraction and BAM tagging)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust tool that pulls FASTQ reads containing given k-mers; single-threaded, 24.5x faster than seqkit grep and 3.9-4.1x than grep -f, but only 1.23x ahead of back_to_sequences at 1M k-mers.

| | |
|---|---|
| **Beats** | seqkit grep, GNU grep -f, seqtool, back_to_sequences, cookiecutter and fetch_reads_with_kmers, all single-threaded |
| **Claimed result** | Single-end FASTQ, mean of 100 runs (10 for 1M k-mers), single-threaded: 100 31-mers: MerKurio 0.189 s, seqkit 4.647 s (24.53x), seqtool 2.341 s (12.35x), grep 0.745 s (3.93x), back_to_sequences 1.243 s (6.56x). 1,000,000 31-mers: MerKurio 2.499 s, grep 10.356 s (4.14x), back_to_sequences 3.066 s (1.23x), cookiecutter 18.203 s (7.28x). One 31-mer: MerKurio 0.045 s, seqtool 0.065 s (1.46x), grep 0.084 s (1.87x). Paired-end 100 31-mers: fetch_reads 0.510 s, MerKurio 0.541 s (1.06x slower) |
| **Workload** | Extract FASTQ records containing any of 1, 100 or 1,000,000 query 31-mers from S. aureus Illumina reads (GAGE data), single-end and paired-end; hyperfine with 20 warmups and 100 runs (2 and 10 for the million-k-mer set); outputs checked against MerKurio's. |
| **Metric** | time |
| **Toolchain** | MerKurio 1.0.2, seqkit v2.14.0, seqtool 0.4.0-beta.3, GNU grep 3.11, back_to_sequences 0.7.0, cookiecutter 1.0.0 |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Linux, macOS, Windows (cargo or prebuilt binaries) |
| **Install** | cargo install merkurio |
| **Links** | [repository](https://github.com/lschoenm/MerKurio) · [benchmark](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md) |

## Verdict

In the authors' hyperfine suite (S. aureus reads, 31-mer queries, everything single-threaded), MerKurio is fastest or tied in every single-end case. With 100 k-mers it takes 0.189 s against 4.647 s for seqkit grep (24.53x), 0.745 s for grep -f (3.93x) and 1.243 s for back_to_sequences (6.56x). With one million k-mers it takes 2.499 s against grep's 10.356 s (4.14x) and back_to_sequences' 3.066 s (1.23x). With one k-mer seqtool (0.065 s) and grep (0.084 s) come close to its 0.045 s. On paired-end reads with 100 k-mers, fetch_reads was slightly faster (0.510 vs 0.541 s). The paper's speed claim holds, with small margins at the extremes.

**Why tier C:** First-party benchmark with public scripts, hyperfine statistics, output cross-checks and tool versions, but no hardware stated; the arXiv abstract gives no numbers.

## Use it when

- You extract reads, or tag BAM records, by any number of k-mers and want matching statistics
- seqkit grep -s with many patterns is your current bottleneck

## Skip it when

- Paired-end extraction with a few hundred k-mers where fetch_reads was as fast

## How it is fast

Picks the matcher per query set by empirically tuned rules on k and pattern count, choosing between BNDMq, rolling-hash k-mer lookup and Aho-Corasick, and reads FASTA/FASTQ through needletail.

## What it costs

- Exact k-mer matching only (no mismatches)

## Problems with the evidence

- First-party benchmark; hardware not stated
- One small bacterial read set
- Multithreaded comparisons are kept separate and not summarised

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> Benchmark comparisons demonstrate that MerKurio outperforms existing tools in terms of speed while providing additional utility including detailed matching statistics and comprehensive file format support.
>
> — [arxiv.org/abs/2609.39830v1](https://arxiv.org/abs/2609.39830v1)

> | seqkit | 4.647 | 0.075 | 4.535 | 4.919 | 24.53x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | seqtool | 2.341 | 0.070 | 2.222 | 2.455 | 12.35x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | grep | 0.745 | 0.029 | 0.707 | 0.800 | 3.93x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | back_to_sequences | 1.243 | 0.081 | 1.102 | 1.512 | 6.56x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | merkurio | 0.189 | 0.004 | 0.183 | 0.201 | 1.00x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | grep | 10.356 | 0.579 | 9.862 | 11.676 | 4.14x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | cookiecutter | 18.203 | 0.318 | 17.712 | 18.507 | 7.28x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | back_to_sequences | 3.066 | 0.034 | 3.026 | 3.130 | 1.23x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | merkurio | 2.499 | 0.860 | 0.955 | 3.177 | 1.00x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | seqtool | 0.065 | 0.003 | 0.061 | 0.074 | 1.46x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | grep | 0.084 | 0.006 | 0.077 | 0.105 | 1.87x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | merkurio | 0.045 | 0.004 | 0.040 | 0.059 | 1.00x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | fetch_reads | 0.510 | 0.007 | 0.498 | 0.526 | 1.00x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | merkurio | 0.541 | 0.007 | 0.532 | 0.563 | 1.06x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> Single-end and paired-end FASTQ benchmarks use 1, 100, and 1,000,000 query 31-mers.
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/README.md)

> The smaller cases use 20 warmups and 100 timed runs; the million-query cases use 2 warmups and 10 timed runs.
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/README.md)

> * seqkit: seqkit v2.14.0
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/versions.txt)

</details>
