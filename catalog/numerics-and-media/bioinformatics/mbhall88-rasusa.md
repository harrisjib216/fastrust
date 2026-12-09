# rasusa (random read subsampling)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Random subsampling of FASTQ/FASTA reads (by coverage, bases, count or fraction) and of alignments; as fast as seqtk sample on paired short reads, with coverage-based targets seqtk lacks.

| | |
|---|---|
| **Beats** | seqtk sample (C, one-pass and two-pass modes) for paired-end short reads; filtlong --target_bases (C++) for a long-read file |
| **Claimed result** | Long reads (2.9G FASTQ, 50x coverage target): rasusa 0.740 s vs filtlong 25.840 s, 34.91x. Paired-end short reads (two 179M files, 140000 reads kept): rasusa 0.950 s vs seqtk one-pass 1.132 s (1.19x) and seqtk two-pass 0.963 s (1.01x). |
| **Workload** | Subsampling a 2.9 GB Nanopore FASTQ of M. tuberculosis (379,547 reads) to 50x coverage, and subsampling paired 179 MB Illumina FASTQ files (283,590 reads each) to 140,000 pairs; hyperfine, 10 runs (long reads) and 100 runs (paired) with warmups; output to /dev/null or a temp directory. |
| **Metric** | time |
| **Hardware** | GitHub Actions ubuntu-24.04 hosted runner (CPU not stated) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Stable Rust via dtolnay/rust-toolchain, cargo build --release; rasusa 5.1.0; seqtk and filtlong from bioconda (versions not recorded) |
| **Measured** | 2026-10-01 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux and macOS; parses FASTX with needletail and SAM/BAM/CRAM with noodles, and builds libdeflate (C) for BGZF |
| **Install** | cargo install rasusa (or conda install rasusa from bioconda) |
| **Links** | [repository](https://github.com/mbhall88/rasusa) · [documentation](https://docs.rs/rasusa) · [benchmark](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md) |

## Verdict

Against the tool that does the same job, seqtk sample, the README's own monthly CI run shows parity: 1.19x faster than one-pass seqtk and 1.01x faster than two-pass seqtk. The headline 34.91x is against filtlong, which scores reads by quality and length before keeping the best ones, so it is not a like-for-like default for random subsampling.

**Why tier C:** First-party, but scripted and public: benches/update_readme.sh and a scheduled GitHub Actions workflow regenerate the tables with hyperfine on public SRA data. The machine is a shared GitHub ubuntu-24.04 runner with no CPU stated, and rustc, seqtk and filtlong versions are not recorded.

## Use it when

- You want a subsample to a target coverage or base count rather than a read count
- You subsample paired-end or interleaved reads and need mates kept together
- You need to downsample aligned reads to a maximum depth (rasusa aln), which no compared tool does

## Skip it when

- You already use seqtk sample with a fixed read count: the README's own numbers show no meaningful speed difference
- You want the best reads rather than a random sample: that is what filtlong does, and it is slower because it does more work

## How it is fast

It streams reads with needletail: a first pass measures the input, the set of reads to keep is chosen in memory (O(k) for k reads kept since v5.0.0), and a second pass writes the chosen records. Against seqtk it is about even; the large gap to filtlong comes from doing less work, since it does not score read quality at all.

## What it costs

- Coverage, base-count and exact-fraction targets read the input twice; the --one-pass mode reads it once but keeps only approximately the requested fraction

## Problems with the evidence

- The 34.91x is against filtlong, a quality-based read filter, not a random subsampler; the README links a 'Motivation' section for the comparison that no longer exists
- Absolute times come from a shared CI runner and change from refresh to refresh; the README says to read only the relative figures
- seqtk one-pass had a 2.137 s maximum run against a 1.044 s minimum, so the 1.19x partly reflects noise
- First-party; no independent comparison found

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> | `filtlong --target_bases 220576600 tb.fq` | 25.840 ± 0.041 | 25.762 | 25.898 | 34.91 ± 0.93 |
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> | `/home/runner/work/rasusa/rasusa/target/release/rasusa reads tb.fq -c 50 -g 4411532 -s 1 -o /dev/null` | 0.740 ± 0.020 | 0.728 | 0.794 | 1.00 |
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> seqtk sample -s 1 r2.fq 140000 > /tmp/tmp.ufWCEKfIfa/o2.fq;` | 1.132 ± 0.133 | 1.044 | 2.137 | 1.19 ± 0.14 |
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> seqtk sample -2 -s 1 r2.fq 140000 > /tmp/tmp.ufWCEKfIfa/o2.fq;` | 0.963 ± 0.032 | 0.869 | 1.010 | 1.01 ± 0.04 |
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> -o /tmp/tmp.ufWCEKfIfa/o1.fq -o /tmp/tmp.ufWCEKfIfa/o2.fq` | 0.950 ± 0.015 | 0.812 | 0.974 | 1.00 |
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> **Summary**: `rasusa reads` ran 1.19 times faster than `seqtk` (1-pass) and 1.01 times faster than `seqtk` (2-pass)
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> The file size is 2.9G, and it has 379,547 reads.
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> Each file's size is 179M and has 283,590 reads.
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> COVG=50
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> NUM_READS=140000
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> We benchmark against `filtlong` using the same strategy outlined in
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> Absolute numbers are therefore specific to that runner and will
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> So, `rasusa reads` is faster than `seqtk` but doesn't require a fixed number of reads -
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

> These benchmarks are for `reads` only as there is no other tool that replicates the functionality of `aln`.
>
> — [github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c42…](https://github.com/mbhall88/rasusa/blob/db224a1a5e081e5582ea0987a23087e5c4271e77/README.md)

</details>
