# ziso (multithreaded ZSO/CSO disc-image compressor, Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Multithreaded LZ4 ZSO/CSO disc-image converter; 4.8x-6.1x faster compression than the author's single-threaded C++ predecessor on a 12-thread laptop, decompression 0.8x-1.7x.

| | |
|---|---|
| **Beats** | The author's earlier single-threaded C++ ziso_compressor; maxcso, the usual multithreaded CSO/ZSO tool, is not compared |
| **Claimed result** | Compression, C++ ZISO vs Rust ZISO: 24 - The Game (5.8GB) 59.40s vs 10.90s (5.4x); Silent Line (1.8GB) 25.42s vs 4.19s (6.1x); Arcade Classics (188MB) 2.41s vs 0.50s (4.8x). Decompression: 24 - The Game 4.77s vs 3.46s (1.4x); Armored Core - Last Raven 3.39s vs 2.00s (1.7x); Arcade Action (358MB) 0.26s vs 0.33s (0.8x). |
| **Workload** | Compressing and decompressing six PS2 disc images (188MB to 5.8GB) to and from ZSO (LZ4, default HC level 12) |
| **Metric** | wall time, best of 3 (s) |
| **Hardware** | Slimbook Elemental 15, Intel i7-1355U, 32GB RAM, NVMe |
| **OS** | Kubuntu 26.04 |
| **Toolchain** | glibc build |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux (glibc and static MUSL), Windows x64, macOS ARM64 and x64; MSRV 1.100.1 |
| **Install** | Release binaries from GitHub, or cargo build --release |
| **Links** | [repository](https://github.com/Danixu/ziso_compressor_rust) · [documentation](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md) · [benchmark](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md) |

## Verdict

Compressing six PS2 images with LZ4HC was 4.8x-6.1x faster than the author's own single-threaded C++ tool (59.40 s vs 10.90 s on a 5.8 GB image), which is mostly multithreading on a 12-thread laptop CPU rather than a faster codec; decompression was 1.4x-1.7x faster on large images and 0.8x (slower) on the two small ones. The comparison is against a single-threaded predecessor, not maxcso, so it does not show ziso beating the tool most people use for this job.

**Why tier C:** First-party; stated laptop (Intel i7-1355U, 32GB, Kubuntu 26.04), best of 3 runs, glibc build, but the game images are not shareable and the C++ baseline is single-threaded.

## Use it when

- You convert PS2 ISOs to ZSO for OPL/PCSX2 and want multicore compression with LZ4HC

## Skip it when

- You already use maxcso, which is also multithreaded and was not measured here
- You mostly decompress small images, where ziso was slower than the single-threaded C++ tool

## How it is fast

Blocks are compressed in parallel by worker threads (automatic core detection) with separate reader and writer threads and bounded queues; the C++ predecessor compresses on one thread. MUSL builds link mimalloc with override because liblz4's HC optimal parser mallocs a work buffer per 2 KiB block.

## What it costs

- Uses all cores by default
- Only power-of-two block sizes from 2048 to 131072 are accepted, for PCSX2 compatibility

## Problems with the evidence

- Baseline is the author's own single-threaded C++ tool, not maxcso
- Best of 3 on one laptop; decompression is disk-bound per the README
- Static MUSL builds before 1.0.2 were up to about 7x slower at HC level 12 (53.7 s vs 7.65 s on 4 GiB) until mimalloc was added

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> These benchmarks compare the original single-threaded C++ implementation with this multithreaded Rust version compiled with glibc. Testing was performed on a Slimbook Elemental 15 with an Intel i7-1355U processor and 32GB RAM running Kubuntu 26.04. Each benchmark was run 3 times and the best result is reported.
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

> | 24 - The Game | 5.8GB | 5.2GB | 59.40s | 10.90s | 5.4x |
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

> | Arcade Classics Volume 1 | 188MB | 165MB | 2.41s | 0.50s | 4.8x |
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

> | Silent Line - Armored Core | 1.8GB | 1.4GB | 25.42s | 4.19s | 6.1x |
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

> | 24 - The Game | 5.8GB | 4.77s | 3.46s | 1.4x | | Arcade Action - 30 Games | 358MB | 0.26s | 0.33s | 0.8x |
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

> | Armored Core - Last Raven | 3.8GB | 3.39s | 2.00s | 1.7x |
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

> In this case the bottleneck is the NVME disk, so with small files the threads overhead is bigger than the performance improvement.
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

> 4 GiB level-12 compression now takes 7.65 s instead of 53.7 s
>
> — [github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060e…](https://github.com/Danixu/ziso_compressor_rust/blob/400eea9c98b6042d2b5060eb7d73a8cd7be72bfd/README.md)

</details>
