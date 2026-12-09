# nanoq (nanopore read QC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Nanopore read filter and summary tool; 12-13x faster than the Python NanoStat/NanoFilt, but level with seqtk and slower than seqkit on small files.

| | |
|---|---|
| **Beats** | NanoStat 1.5.0 and NanoFilt 2.8.0 (Python), with seqtk fqchk, seqkit stats 2.0.0, rust-bio-tools 0.28.0 and Filtlong 0.2.1 as further references |
| **Claimed result** | stats on 3,491,078 reads: NanoStat 1260 s, seqtk fqchk 125.9 s, seqkit stats 125.3 s, nanoq 94.51 s (13.34 x vs NanoStat), rust-bio 6.54 s, nanoq --fast 2.85 s (442.1 x). filter: NanoFilt 1160 s, Filtlong 420.6 s, nanoq 94.93 s (12.22 x), nanoq --fast 3.90 s (297.5 x). On 100,000 reads: nanoq 2.69 s vs seqtk fqchk 2.28 s and seqkit stats 0.13 s. |
| **Workload** | Summary statistics and a 5,000 bp minimum-length filter on the Zymo mock community GridION reads (3.49 million reads, ~14 Gbp, and a 100,000-read subset, plain and gzipped) |
| **Metric** | wall time and peak RSS (/usr/bin/time), mean of 10 replicates |
| **OS** | Linux (Docker container) |
| **Toolchain** | nanoq 0.8.2 release binary; rustc not stated |
| **Measured** | 2021-10 |
| **Last commit** | 2024-05-14 |
| **Platforms** | Linux and macOS binaries; any Rust target via cargo |
| **Install** | cargo install nanoq (or conda install -c bioconda nanoq) |
| **Links** | [repository](https://github.com/esteinig/nanoq) · [documentation](https://docs.rs/nanoq) · [benchmark](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md) |

## Verdict

Against the Python NanoStat and NanoFilt it holds at 12-13x with quality scores and 297-442x in --fast mode, which skips them. Against compiled tools the edge is small or absent: on the 100,000-read file seqtk fqchk (2.28 s) beat nanoq (2.69 s) and seqkit stats took 0.13 s, and the numbers are from nanoq 0.8.2 in October 2021.

**Why tier C:** First-party, with exact commands, tool versions, a Docker container and 10 replicates, but no CPU or disk named; the paper is a JOSS software paper, not an independent benchmark.

## Use it when

- You still run NanoStat or NanoFilt on large ONT read sets
- You want length filtering and summaries in one small static binary

## Skip it when

- seqkit stats or seqtk fqchk already cover your needs; they were as fast or faster on the small file
- You need quality scores and --fast's skipping of them would hide problems

## How it is fast

Streams reads with needletail instead of Python/Biopython parsing, keeps only running counts and the length/quality vectors needed for summaries, and in --fast mode skips decoding the quality string altogether.

## What it costs

- --fast trades quality-score statistics and filters for speed

## Problems with the evidence

- Benchmarks from nanoq 0.8.2 (October 2021) against tool versions of that time; seqkit and others have released many versions since
- No CPU, disk or core count given
- --fast mode does not compute read qualities, so its 297-442x rows are not like for like with NanoStat
- rust-bio and seqkit stats compute no quality scores either

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> See data in the [benchmarks](#benchmarks) section:  * `nanoq` is as fast as `seqtk-fqchk` for summary statistics of small datasets and slightly faster on large datasets (~1.3x-1.5x).  * `nanoq` is faster than `rust-bio-tools` and `seqkit stats` for summary statistics (~2-3x) and other tools (~297x-442x) * memory consumption is consistent and tends to be lower than other tools (~5-10x)
>
> — [github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec…](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md)

> Benchmarks evaluate processing speed and memory consumption of a basic read length filter and summary statistics on the even [Zymo mock community](https://github.com/LomanLab/mockcommunity) (`GridION`) with comparisons to [`rust-bio-tools`](https://github.com/rust-bio/rust-bio-tools), [`seqtk fqchk`](https://github.com/lh3/seqtk), [`seqkit stats`](https://github.com/shenwei356/seqkit), [`NanoFilt`…
>
> — [github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec…](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md)

> * `stats`: basic read set summaries   * `filter`: minimum read length filter (into `/dev/null`)  Tools:  * `rust-bio-tools 0.28.0` * `nanostat 1.5.0`  * `nanofilt 2.8.0` * `filtlong 0.2.1` * `seqtk 1.3-r126`
>
> — [github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec…](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md)

> * `zymo.fq`: uncompressed (100,000 reads, ~400 Mbp)   * `zymo.fq.gz`: compressed (100,000 reads, ~400 Mbp)   * `zymo.full.fq`: uncompressed (3,491,078 reads, ~14 Gbp)
>
> — [github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec…](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md)

> ### `stats` + `zymo.full.fq`  | command         | mb (sd)         | sec (sd)           |  reads / sec    | speedup  | quality scores | | ----------------|------------------|--------------------|-----------------|----------|----------------| | nanostat        | 741.4 (0.09)     | 1260. (13.9)       | 2,770           | 01.00 x  | true           | | seqtk-fqchk     | 103.8 (0.04)     | 125.9 (0.15)  …
>
> — [github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec…](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md)

> ### `filter` + `zymo.full.fq`  | command         | mb (sd)           | sec (sd)           |  reads / sec    | speedup  | | ----------------|-------------------|--------------------|-----------------|----------| | nanofilt        | 67.47 (0.13)      | 1160. (20.2)       | 3,009           | 01.00 x  | | filtlong        | 1516. (5.98)      | 420.6 (4.53)       | 8,360           | 02.78 x  | | nanoq  …
>
> — [github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec…](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md)

> ### `stats` + `zymo.fq`  | command         | mb (sd)         | sec (sd)           |  reads / sec    | speedup  | quality scores | | ----------------|------------------|--------------------|-----------------|----------|----------------| | nanostat        | 79.64 (0.14)     | 36.22 (0.27)       | 2,760           | 01.00 x  | true           | | nanoq           | 04.26 (0.09)     | 02.69 (0.02)       …
>
> — [github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec…](https://github.com/esteinig/nanoq/blob/729d1f2ce3ee409ccc6b6d010b6e8d7fe1ec2883/README.md)

</details>
