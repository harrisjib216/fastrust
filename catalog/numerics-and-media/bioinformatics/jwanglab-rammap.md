# rammap (pure-Rust minimap2-compatible sequence aligner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust aligner with minimap2-identical output; 1.1-1.3x faster than minimap2 on long reads and assemblies but 1.15-1.3x slower on short reads.

| | |
|---|---|
| **Beats** | minimap2 v2.31 (C), same presets and 8 threads |
| **Claimed result** | Wall time vs minimap2: ONT R10 8:16:02 vs 10:23:27, PacBio HiFi 9:53:33 vs 11:08:45, GRCh38/GRCm38 asm20 0:08:13 vs 0:10:15 (1.26x, 1.13x, 1.25x faster); Illumina Hi-C 83:41:55 vs 64:32:11, AVITI 1 kbp 21:45:35 vs 17:12:46, BGI 15:16:59 vs 12:33:02 (1.30x, 1.26x, 1.22x slower) (derived from page data) |
| **Workload** | Aligning whole public HG002 read sets (ONT R10 and ultra-long, PacBio HiFi and Onso, Illumina, BGISEQ, AVITI, Hi-C, ONT direct RNA) to GRCh38, plus genome-to-genome asm5/asm20 alignment |
| **Metric** | wall time, CPU time and peak RSS |
| **Hardware** | Intel Xeon Gold 6140 (2.3 GHz, AVX512), 32 GB allocated, 8 threads |
| **Measured** | 2026 |
| **Last commit** | 2026-11-19 |
| **Platforms** | x86_64 (SSE2 to AVX512 with runtime dispatch), ARM NEON, WebAssembly |
| **Install** | git clone https://github.com/jwanglab/rammap && cd rammap && cargo build --release |
| **Links** | [repository](https://github.com/jwanglab/rammap) · [documentation](https://github.com/jwanglab/rammap#readme) · [benchmark](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md) |

## Verdict

On full public HG002 datasets with 8 threads, rammap 1.0.0 produced alignments identical to minimap2 and was faster on long reads and assemblies: ONT R10 8:16:02 vs 10:23:27 wall (1.26x), PacBio HiFi 9:53:33 vs 11:08:45 (1.13x), asm20 0:08:13 vs 0:10:15 (1.25x), but only 1.02x on ONT ultra-long. On every short-read preset it was slower: Illumina Hi-C 83:41:55 vs 64:32:11 (1.30x slower), AVITI 1 kbp 1.26x slower, BGI 1.22x slower, and it used about 2 GB more memory there. A drop-in alternative with mixed speed, not a general speedup.

**Why tier C:** First-party, but the CPU, thread count, minimap2 version, exact presets and public datasets are all stated; each dataset appears to be one run and the Rust toolchain and build flags are not given in the results.

## Use it when

- You align long reads (ONT R10, HiFi) or assemblies and want minimap2-identical output with a modest speed and memory gain
- You want a minimap2-compatible aligner as a Rust library or in WebAssembly

## Skip it when

- Your workload is short reads (Illumina, BGI, AVITI, Hi-C), where it was 1.15-1.3x slower and used more memory
- You need ultra-long-read mapping speed: it was only 2% faster there and used more memory

## How it is fast

Runtime-dispatched SIMD dynamic-programming kernels (SSE2 through AVX512BW, NEON, WASM v128) and a reworked chaining loop; its gains are on long-read and assembly presets where DP extension and chaining dominate.

## What it costs

- A newer codebase than minimap2, though output is reported identical apart from SAM header tool names

## Problems with the evidence

- Results are for rammap 1.0.0; the current release is 1.2.0
- First-party; one run per dataset as far as the page shows
- Peak memory was lower on most long-read sets but higher on all short-read sets and on ava-ont

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> rammap 1.0.0 vs minimap2 v2.31
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> | **CPU** | Intel Xeon Gold 6140 (2.3 GHz, AVX512) | | **RAM** | 32 GB allocated | | **Threads** | 8 |
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> In all cases, rammap produces identical alignment output to minimap2 (with the exception of SAM headers including the tool name itself).
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> | ONT R10 | `-cx lr:hq` | **230538** | 260983 | **8:16:02** | 10:23:27 | **13.0 GB** | 16.4 GB | | ONT UL | `-cx map-ont` | **664349** | 684362 | **25:30:04** | 26:00:17 | 16.6 GB | **14.1 GB** |
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> | PacBio HiFi | `-cx map-hifi` | **274260** | 318231 | **9:53:33** | 11:08:45 | **12.9 GB** | 16.1 GB |
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> | BGI PCR-free | `-ax sr` | 432217 | **307897** | 15:16:59 | **12:33:02** | 14.9 GB | **12.6 GB** | | Illumina PCR-free | `-ax sr` | 355364 | **306620** | 12:44:05 | **11:02:44** | 15.0 GB | **12.9 GB** |
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> | AVITI (1 kbp insert) | `-ax sr` | 620332 | **430574** | 21:45:35 | **17:12:46** | 14.9 GB | **12.6 GB** |
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> | Illumina Hi-C | `-ax sr --frag=no` | 2410520 | **1727916** | 83:41:55 | **64:32:11** | 15.6 GB | **13.0 GB** |
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> | GRCh38 / GRCm38 | `-x asm20` | **1522** | 2004 | **0:08:13** | 0:10:15 | 23.5 GB | **21.0 GB** |
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/docs/performance.md)

> SIMD-optimized DP kernels (NEON, SSE2, SSE4.1, AVX2, AVX512BW, WASM v128) with scalar memory safe fallback.
>
> — [github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2…](https://github.com/jwanglab/rammap/blob/6e1ab1c8bb8068007ab5a488dfa428b39b2574b2/README.md)

</details>
