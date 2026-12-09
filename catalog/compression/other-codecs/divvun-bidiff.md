# bidiff 2.0 (parallel bsdiff-style binary diff and patch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Parallel bsdiff-style binary differ: sub-second to 2 s diffs where bsdiff 4.3 takes 3-15 minutes, at the cost of patches up to about 2.3x larger.

| | |
|---|---|
| **Beats** | bsdiff 4.3 (C, suffix arrays, single-threaded) and xdelta3 3.0.11 |
| **Claimed result** | Diff time, bidiff 2.0 vs bsdiff vs xdelta3: Wine 4.18 to 4.19 0.42s vs 3m 8s vs 1.0s; Linux 5.3 to 5.4 2.1s vs 15m 6s vs 8.5s; Firefox 0.76s vs 4m 47s vs 18.8s; Chrome 0.79s vs 3m 7s vs 18.6s. Patch time: 0.13s vs 1.29s (Wine), 0.50s vs 8.8s (Linux). Patch size: 249 KiB vs 110 KiB for bsdiff (Wine), 6.8 MiB vs 5.0 MiB (Linux); xdelta3 2-25x slower than bidiff |
| **Workload** | Diffing and patching pairs of release archives: Wine 4.18 to 4.19 (201 MiB), Linux 5.3 to 5.4 (895 MiB), Firefox 71.0b11 to b12 (198 MiB), Chrome 78.0.3904.97 to 108 (145 MiB). |
| **Metric** | time (diff and patch), patch size |
| **Hardware** | AMD Ryzen Threadripper 2950X (32 cores), 60 GiB RAM; also Apple M5 Pro (18 cores) for bidiff alone |
| **OS** | Linux 6.12 |
| **Measured** | 2026-02 |
| **Last commit** | 2026-11-11 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | Build from the repository (version 2.0 is unreleased; crates.io has 1.0.0 from 2020) |
| **Links** | [repository](https://github.com/divvun/bidiff) · [documentation](https://docs.rs/bidiff) · [benchmark](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md) |

## Verdict

On a 32-core Threadripper 2950X, bidiff 2.0 diffed four real release pairs in 0.42-2.1 s where bsdiff 4.3 took 3-15 minutes (about 240-450x) and xdelta3 1.0-18.8 s (2.4-25x), and applied patches about 10-18x faster than bsdiff (derived from page data). The README is upfront that the speed comes from parallel hash-table scanning and parallel zstd chunks, with patches larger than bsdiff's (249 KiB vs 110 KiB for Wine, 6.8 vs 5.0 MiB for Linux). The bsdiff side is single-threaded, so per core the gap is far smaller.

**Why tier C:** First-party; the benchmark script and the test inputs are public and the hardware is stated, but no rustc version or flags, and runs are not repeated.

## Use it when

- Generating many binary update patches for large artifacts where bsdiff's minutes per diff are the bottleneck
- Applying patches quickly on multi-core clients

## Skip it when

- Patch size matters more than diff time: bsdiff produced smaller patches on all four test pairs
- You need a released crate today: 2.0 is only in the repository

## How it is fast

Replaces bsdiff's suffix-array construction with a hash-table index built in parallel with lock-free inserts, scans chunks ahead in parallel, and writes independently zstd-compressed chunks so patches can be applied in parallel too.

## What it costs

- Larger patches than bsdiff (and than bidiff 1.1)
- Uses up to several hundred MiB of RAM without a memory limit

## Problems with the evidence

- bidiff uses all cores while bsdiff 4.3 is single-threaded
- The Threadripper numbers were measured before the memory-limit rewrite; on the M5 Pro run the Chrome patch is 57.0 MiB rather than 8.3 MiB
- No rustc version or repeat counts given

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> ### System: AMD Ryzen Threadripper 2950X (32 cores), 60 GiB RAM, Linux 6.12.
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> bidiff 1.1 (suffix arrays, single-threaded scan), bsdiff 4.3, xdelta3 3.0.11. Same test system.
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> | Wine 4.18 &rarr; 4.19 | **0.42s** | 29.8s | 3m 8s | 1.0s | | Linux 5.3 &rarr; 5.4 | **2.1s** | 4m 17s | 15m 6s | 8.5s | | Firefox 71.0b11 &rarr; b12 | **0.76s** | 1m 37s | 4m 47s | 18.8s | | Chrome 78.0.3904.97 &rarr; 108 | **0.79s** | 1m 23s | 3m 7s | 18.6s |
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> | Wine 4.18 &rarr; 4.19 | **0.13s** | 0.69s | 1.29s | 0.42s | | Linux 5.3 &rarr; 5.4 | **0.50s** | 3.97s | 8.8s | 2.1s |
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> | Wine 4.18 &rarr; 4.19 | 201 MiB | 249 KiB (0.12%) | 180 KiB (0.09%) | **110 KiB (0.05%)** | 256 KiB (0.12%) | | Linux 5.3 &rarr; 5.4 | 895 MiB | 6.8 MiB (0.76%) | 6.2 MiB (0.69%) | **5.0 MiB (0.56%)** | 5.4 MiB (0.60%) |
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> xdelta3 is faster than bsdiff but still 2&ndash;25x slower than bidiff and produces the largest patches. bidiff 2.0 trades slightly larger patches for dramatically faster diffing and patching thanks to parallel hash-table scanning and parallel zstd decompression.
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> Measured before the memory limit, when the hash table was in a file by default and in RAM with `--ram`.
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> | Chrome 78.0.3904.97 → 108 | 145.4 MiB | 57.0 MiB | 39.213% | 0.044s | 0.512s | 13.1 MiB | 0.510s | 13.0 MiB |
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/README.md)

> version = "2.0.0-dev"
>
> — [github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74…](https://github.com/divvun/bidiff/blob/1447c610101c53b48e56d5414fdf69d90bc74e91/Cargo.toml)

</details>
