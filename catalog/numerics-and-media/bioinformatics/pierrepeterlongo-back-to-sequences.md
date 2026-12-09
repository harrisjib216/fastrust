# back_to_sequences (extract reads containing indexed k-mers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> Rust tool that extracts reads containing indexed k-mers; the paper's '500 days for grep' is a linear extrapolation, and an independent run found grep -f only about 3.4x slower at a million k-mers.

| | |
|---|---|
| **Beats** | GNU grep (and The Platinum Searcher, The Silver Searcher) searching for the k-mers as patterns |
| **Claimed result** | Paper: grep took 44 seconds for one k-mer over 100 million reads, extrapolated to approximately 500 days for one million k-mers vs less than a minute for back_to_sequences; README: one million 31-mers over 100,000,000 reads in 32s (32 threads), 58s (M2 Pro), 48s (Ryzen 5800X). MerKurio benchmark, 1,000,000 31-mers: grep 10.356 s, back_to_sequences 3.066 s, about 3.4x (derived from page data); 100 31-mers: grep 0.745 s, back_to_sequences 1.243 s |
| **Workload** | Find the reads containing any of a set of 31-mers: the paper queries 100 million 100-bp reads; the README indexes one million 31-mers and streams 10,000 to 200 million reads; MerKurio's benchmark queries 1, 100 and 1,000,000 31-mers against S. aureus FASTQ reads, single-threaded (--stranded -t 1). |
| **Metric** | time |
| **Hardware** | Paper/README: GenOuest node (32 threads Xeon 2.2 GHz), Apple M2 Pro (10 threads), AMD Ryzen 7 5800X (16 threads); MerKurio run: not stated |
| **Toolchain** | MerKurio run: back_to_sequences 0.7.0, GNU grep 3.11, hyperfine |
| **Measured** | 2024-09 |
| **Last commit** | 2026-10-28 |
| **Platforms** | Linux, macOS (cargo or bioconda) |
| **Install** | cargo install back_to_sequences |
| **Links** | [repository](https://github.com/pierrepeterlongo/back_to_sequences) · [documentation](https://b2s-doc.readthedocs.io/) · [benchmark](https://github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf3386ab8e57cbde5757ed53873bb/paper/paper.md) |

## Verdict

The JOSS paper's comparison times grep on one k-mer (44 s over 100 million reads) and extrapolates linearly to one million k-mers (about 500 days), against under a minute for back_to_sequences. That extrapolation is unfair: grep -f builds one multi-pattern matcher, so its cost does not scale with the pattern count. In MerKurio's independent hyperfine benchmark, grep -f with one million 31-mers took 10.356 s against 3.066 s for back_to_sequences, about 3.4x (derived from page data), not 500 days versus a minute. At 100 and 1 k-mers back_to_sequences was slower than grep. It is genuinely fast with large k-mer sets (README: one million k-mers over 100 million reads in 32-58 s), but the headline gap is an artifact.

**Why tier C:** The paper's grep figure is a single run extrapolated by a factor of a million; the counter-evidence is a third-party (MerKurio authors) hyperfine run with tool versions stated but no hardware, on a smaller S. aureus read set and single-threaded settings.

## Use it when

- You need per-k-mer counts or positions, or reverse-complement-aware matching, for large k-mer sets
- Hundreds of thousands to millions of query k-mers against large read sets

## Skip it when

- A handful of k-mers: grep -F, seqkit grep or MerKurio were faster in MerKurio's benchmark (back_to_sequences 1.072 s vs grep 0.084 s for one k-mer)

## How it is fast

Indexes the query k-mers in a hash set and streams the reads in parallel, checking each read's k-mers (optionally canonical) once, so the per-read cost is independent of the number of query k-mers.

## What it costs

- Index must fit in RAM (0.13 GB for one million 31-mers per the README)

## Problems with the evidence

- The paper's grep comparison extrapolates one pattern to a million instead of running grep -f
- The independent benchmark uses an older version (0.7.0) and a small genome's reads, with no hardware stated

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> `grep` required 44 seconds. Thus, by simple extrapolation, searching for one million $k$-mers on a single computer would require approximately 500 days, to be compared to less than a minute using `back_to_sequences`.
>
> — [github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf338…](https://github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf3386ab8e57cbde5757ed53873bb/paper/paper.md)

> As for testing, we queried one $k$-mer (with $k=31$) in a dataset composed of 100 million sequences, each of length 100 nucleotides
>
> — [github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf338…](https://github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf3386ab8e57cbde5757ed53873bb/paper/paper.md)

> Indexed: one million kmers eacho of length 31.
>
> — [github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf338…](https://github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf3386ab8e57cbde5757ed53873bb/README.md)

> | 100,000,000 | 32s | 58s | 48s | 0.13 GB |
>
> — [github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf338…](https://github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf3386ab8e57cbde5757ed53873bb/README.md)

> * AMD Ryzen 7 4.2 GHz 5800X 64 GB RAM, with 16 threads, denoted by "AMD" in the table below.
>
> — [github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf338…](https://github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf3386ab8e57cbde5757ed53873bb/README.md)

> * the GenOuest platform on a node with 32 threads Xeon 2.2 GHz, denoted by "genouest" in the table below.
>
> — [github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf338…](https://github.com/pierrepeterlongo/back_to_sequences/blob/2358e051629bf3386ab8e57cbde5757ed53873bb/README.md)

> | grep | 10.356 | 0.579 | 9.862 | 11.676 | 4.14x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | back_to_sequences | 3.066 | 0.034 | 3.026 | 3.130 | 1.23x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | grep | 0.745 | 0.029 | 0.707 | 0.800 | 3.93x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | back_to_sequences | 1.243 | 0.081 | 1.102 | 1.512 | 6.56x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | grep | 0.084 | 0.006 | 0.077 | 0.105 | 1.87x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

> | back_to_sequences | 1.072 | 0.027 | 1.043 | 1.156 | 23.95x |
>
> — [github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e9…](https://github.com/lschoenm/MerKurio/blob/29b036d579edac63124edb483c09642e90c19463/benchmarks/results/summary.md)

</details>
