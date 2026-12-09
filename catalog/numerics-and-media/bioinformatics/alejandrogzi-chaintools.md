# chaintools (UCSC chain file utilities)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust toolkit for UCSC chain files that beats the Kent utilities by 1.5-1.7x on chain processing and 3.8x on liftover with identical output.

| | |
|---|---|
| **Beats** | UCSC Kent utilities chainFilter, chainSort, chainMergeSort, chainSwap and liftOver |
| **Claimed result** | filter 7.205 s vs 11.778 s (1.63); sort 12.434 vs 18.279 s (1.47); liftover 4.380 vs 16.540 s (3.78) |
| **Workload** | Filtering, sorting, merging and swapping a 262-344 MB chain.gz, and lifting 244,296 BED3 intervals over a 6.5 MB .over.chain.gz |
| **Metric** | Mean wall time (hyperfine) |
| **Hardware** | AMD Ryzen 7 5700X, 128 GB RAM, 16 cores |
| **Toolchain** | hyperfine 1.18.0 |
| **Last commit** | 2026-11-08 |
| **Platforms** | Linux, macOS |
| **Install** | cargo install chaintools |
| **Links** | [repository](https://github.com/alejandrogzi/chaintools) · [documentation](https://docs.rs/chaintools) · [benchmark](https://github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e6313709415a25008ffcd0/README.md) |

## Verdict

hyperfine runs on one machine give 1.47x-1.69x for filter, sort, merge and swap and 3.78x for liftover, with output reported byte-identical to the UCSC tools. The gains for the chain-processing commands are modest and each comparison uses one input file.

**Why tier C:** First-party hyperfine tables with hardware and hyperfine version; a bench directory exists but no rustc version or build flags are stated.

## Use it when

- You batch-process whole-genome chain files or lift large BED sets

## Skip it when

- You depend on liftOver options chaintools does not implement

## How it is fast

memchr-based parsing of memory-mapped (optionally gzipped) chain files and rayon parallelism, with an interval index for liftover.

## Problems with the evidence

- One input per command; no repeat across files or machines
- Version 0.0.x

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | `chaintools filter` | 7.205 ± 0.102 | 7.087 | 7.266 | 1.00 | | `UCSC chainFilter` | 11.778 ± 0.043 | 11.729 | 11.812 | 1.63 ± 0.02 |
>
> — [github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e63137094…](https://github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e6313709415a25008ffcd0/README.md)

> | `chaintools sort` | 12.434 ± 0.165 | 12.298 | 12.617 | 1.00 | | `UCSC chainSort` | 18.279 ± 0.025 | 18.254 | 18.303 | 1.47 ± 0.02 |
>
> — [github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e63137094…](https://github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e6313709415a25008ffcd0/README.md)

> | `chaintools liftover` | 4.380 ± 0.009 | 4.372 | 4.390 | 1.00 | | `UCSC liftOver` | 16.540 ± 0.121 | 16.424 | 16.666 | 3.78 ± 0.03 |
>
> — [github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e63137094…](https://github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e6313709415a25008ffcd0/README.md)

> *ran using hyperfine 1.18.0 on an AMD Ryzen 7 5700X with 128 GB of RAM and 16 cores with a 262 MB chain.gz file as input
>
> — [github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e63137094…](https://github.com/alejandrogzi/chaintools/blob/a79441fa45735e7d67e6313709415a25008ffcd0/README.md)

</details>
