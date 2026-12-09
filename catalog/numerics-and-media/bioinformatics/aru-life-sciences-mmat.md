# mmat (FastGA-compatible genome aligner and blastn dc-megablast port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT AND BSD-3-Clause` · 🟢 active

> New Rust port of FastGA and blastn dc-megablast reporting 2.5-4.3x FastGA's speed with identical alignments, from a days-old development log.

| | |
|---|---|
| **Beats** | FastGA 1.2 at the same 8 threads for whole-genome alignment; blastn 2.16.0 -task dc-megablast (with makeblastdb) for placing sequence pieces |
| **Claimed result** | align at 8 threads: 3.5x on napi (33 s against 116), 3.9 to 4.3x on pieris, 2.5 to 2.8x on napiself, 2.8x on the bats (179 s against 509); search: byte-identical to blastn in about a third of the time (3:04 to 3:18 against 8:42 for an earlier build; 4:04 and 3:52 for the latest); place: 28.9 s wall, 18 times faster than blastn |
| **Workload** | Aligning butterfly and bat genome pairs (and a genome against itself) to PAF; searching 2,000 1-kb pieces against a 319 Mb butterfly genome |
| **Metric** | wall time |
| **Hardware** | Shared LSF cluster nodes (AMD EPYC 7713 requested in the harness), 8 threads |
| **OS** | Linux |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux x86-64, macOS (Intel and Apple Silicon); AVX2 paths on x86-64 |
| **Install** | cargo install mmat |
| **Links** | [repository](https://github.com/ARU-life-sciences/mmat) · [documentation](https://docs.rs/mmat) · [benchmark](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/PLAN.md) |

## Verdict

The project log reports the same sorted PAF as FastGA on four genome pairs, 2.5x to 4.3x faster at 8 threads (33 s against 116 on one pair, 179 s against 509 on two bat genomes), byte-identical dc-megablast output, and an approximate placement mode 18 times faster than blastn. But the crate was written in four days (published 2026-12-08), the times are single runs on shared cluster nodes whose speed the authors say varies by up to 40%, and the README's 'about a third of the time' for search comes from an earlier build: the latest runs took 3:52-4:04 against blastn's 8:42 measured on another node.

**Why tier C:** First-party, with scripts in the repository; times come from a development log on shared cluster nodes, with no compiler or CPU details in the README.

## Use it when

- You run FastGA-style whole-genome alignments or dc-megablast placements repeatedly and can validate output against the originals

## Skip it when

- You need CIGARs in PAF, PSL output or blastn tasks other than dc-megablast (not written yet)
- You need a tool with a track record

## How it is fast

No on-disk index or BLAST database step; in-memory syncmer seed tables split into 4,096 parts, encoded temp blocks spread over 16 files, AVX2 wave alignment eight diagonals at a time, and multithreaded search over 1 Mb genome pieces.

## What it costs

- Uses more peak memory than FastGA on some pairs (1.37 GB against 1.00 GB on napi)

## Problems with the evidence

- Version 0.1, built in a few days; timings from a development log, not a release benchmark
- Single runs on shared cluster nodes with large node-to-node variance
- The README's 'about a third of the time' for search predates the latest, slower build
- Peak memory above FastGA's on the napi pair

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> At 8 threads it is 2.5 to 4.3 times faster than FastGA, a genome against itself included.
>
> — [github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93…](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/README.md)

> On 2,000 1-kb pieces against a 319 Mb butterfly genome its output is byte-identical to blastn 2.16.0's (4.26 million lines), in about a third of the time.
>
> — [github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93…](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/README.md)

> mmat is faster than FastGA by 3.5x on napi (33 s against 116), 3.9 to 4.3x on pieris (24 to 27 s against 105), 2.5 to 2.8x on napiself (54 to 60 s against 152) and 2.8x on the bats (179 s against 509)
>
> — [github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93…](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/PLAN.md)

> 4:04 and 3:52 wall (1,767 and 1,721 CPU seconds, 1.28 GB)
>
> — [github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93…](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/PLAN.md)

> an earlier one 3:04 to 3:18 against blastn's 8:42
>
> — [github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93…](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/PLAN.md)

> 28.9 s wall, 208 CPU seconds, so 18 times faster than blastn
>
> — [github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93…](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/PLAN.md)

> 4.42 to 4.46 GB on the bats (4d74da3 4.21 to 4.25, FastGA 4.79) and 1.37 GB on napi (1.29 to 1.32; FastGA 1.00, which mmat was already over)
>
> — [github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93…](https://github.com/ARU-life-sciences/mmat/blob/1ed66c6aee6fd0675f1cec955f93108bd5918ab7/PLAN.md)

</details>
