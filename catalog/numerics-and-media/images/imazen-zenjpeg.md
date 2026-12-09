# zenjpeg (JPEG decoder and jpegli-style encoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0-only OR LicenseRef-Imazen-Commercial` · 🟢 active

> Pure-Rust JPEG codec descended from jpegli; decodes within 6% of libjpeg-turbo on baseline files and 1.35x faster on progressive ones.

| | |
|---|---|
| **Beats** | libjpeg-turbo (C + NASM SIMD, via mozjpeg-sys 2.2) for decoding; mozjpeg for encode quality |
| **Claimed result** | Baseline 4:2:0 decode, 10 CID22 photos: libjpeg-turbo 78.1 MiB/s, zenjpeg default 73.8 MiB/s (0.94x), nearest-neighbor 80.4 MiB/s (1.03x); progressive 46 vs 34 MiB/s (1.35x faster). Parallel decode with restart markers vs libjpeg-turbo: 4096 px 8.74ms vs 65.3ms. |
| **Workload** | Decoding baseline 4:2:0 and progressive JPEGs from the CID22 photo corpus; parallel decode of baseline files with restart intervals at 1024-4096 px |
| **Metric** | decode throughput (MiB/s) and time per image |
| **Hardware** | AMD Ryzen 9 7950X |
| **OS** | Linux (WSL2) |
| **Toolchain** | --release, default target (no -C target-cpu=native), runtime SIMD dispatch; rustc not recorded |
| **Last commit** | 2026-12-04 |
| **Platforms** | x86_64 (AVX2/FMA/AVX-512) and aarch64 (NEON) with runtime dispatch and a scalar fallback; wasm; MSRV 1.93 |
| **Install** | cargo add zenjpeg |
| **Links** | [repository](https://github.com/imazen/zenjpeg) · [documentation](https://docs.rs/zenjpeg) · [benchmark](https://github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b6186f0/README.md) |

## Verdict

Single-threaded baseline decoding is 6% slower than libjpeg-turbo with the default upsampling and 3% faster with nearest-neighbor, and progressive decoding is 1.35x faster. The eye-catching 0.13x-0.40x parallel table sets zenjpeg's threaded decode against single-threaded libjpeg-turbo, which the project's own methodology says never to do.

**Why tier C:** First-party criterion and zenbench harnesses in the repository with a named CPU and pinned competitor versions; rustc version is not recorded and the decode corpus is 10 photos.

## Use it when

- You decode many progressive JPEGs, where the fused pipeline wins
- You want jpegli-quality encoding and a memory-safe decoder in one crate, and AGPL or a commercial license is acceptable

## Skip it when

- Baseline decode throughput is all that matters and libjpeg-turbo bindings are acceptable
- You cannot accept AGPL-3.0 or buy a commercial license

## How it is fast

Runtime-dispatched AVX2/AVX-512/NEON kernels for IDCT and color conversion, a fused single-pass progressive decoder instead of libjpeg's coefficient buffering, and optional decoding of restart-marker segments on several threads.

## What it costs

- AGPL-3.0 or commercial license
- Default triangle upsampling costs about 6% decode speed against nearest-neighbor

## Problems with the evidence

- Parallel-decode ratios compare a multi-threaded decoder with single-threaded libjpeg-turbo
- zune-jpeg is in the benchmark harness but not in the README tables
- Decode corpus is 10 photos; rustc version not recorded

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Decode is competitive with libjpeg-turbo (C+NASM) on baseline and faster on progressive; encode lands within ~15–20% of C++ jpegli at matched quality, and parallel decode scales near-linearly when restart markers are present. All numbers below were measured on a Ryzen 9 7950X (WSL2) with the default compiler target (**no** `-C target-cpu=native`). Full methodology, competitor versions, and pinned-…
>
> — [github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b61…](https://github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b6186f0/README.md)

> ### Decode  Baseline 4:2:0 throughput (zenbench, 10 CID22 photos, Ryzen 9 7950X):  | Decoder | Throughput | vs libjpeg-turbo | |---------|-----------|-----------------| | libjpeg-turbo/mozjpeg (C+NASM) | 78.1 MiB/s | -- | | zenjpeg default (Triangle) | 73.8 MiB/s | 0.94x | | zenjpeg NearestNeighbor | 80.4 MiB/s | 1.03x |  6% slower than C+NASM on baseline with the default Triangle upsampling (libj…
>
> — [github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b61…](https://github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b6186f0/README.md)

> Parallel decode (baseline with DRI, `--features parallel`):  | Size | libjpeg-turbo | zenjpeg parallel | ratio | |------|--------------|-----------------|-------| | 1024 | 3.86ms | 1.56ms | **0.40x** | | 2048 | 15.8ms | 3.05ms | **0.19x** | | 4096 | 65.3ms | 8.74ms | **0.13x** |
>
> — [github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b61…](https://github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b6186f0/README.md)

> - **Threading stated explicitly.** zenjpeg encode and the default decode path are   single-threaded per call; parallel decode/encode is opt-in behind   `--features parallel` and is reported as a separate series. Never compare a   single-threaded contender against a thread-pooled one — run both in the same   mode.
>
> — [github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b61…](https://github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b6186f0/benchmarks/README.md)

> | Competitor | Version | Notes | |-----------|---------|-------| | [`zune-jpeg`](https://crates.io/crates/zune-jpeg) | 0.5 | Fastest pure-Rust reference decoder | | [`mozjpeg-sys`](https://crates.io/crates/mozjpeg-sys) | 2.2 (`nasm_simd`) | libjpeg-turbo (C + NASM SIMD), the "mozjpeg/libjpeg-turbo" rows |
>
> — [github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b61…](https://github.com/imazen/zenjpeg/blob/dcbfbac78ad5bf4827d11151b7ea82734b6186f0/benchmarks/README.md)

</details>
