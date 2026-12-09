# FlashRaw (camera RAW decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust camera RAW decoder that is 12-19x faster than LibRaw with all cores and 2-3.4x on one thread.

| | |
|---|---|
| **Beats** | LibRaw 0.22.0 (C++, OpenMP build with -O3, -march=native on x86-64), and LibRaw + Little CMS for colour-managed sRGB |
| **Claimed result** | Median over 62 popular cameras, FlashRaw vs LibRaw: decode, all cores 12.6× (Ryzen 7 9700X) and 19.2× (M1 Ultra), one thread 3.43× and 2.08×; RAW to RGB, all cores 11.8× and 22.1×, one thread 2.41× and 2.06×; RAW to sRGB vs LibRaw + Little CMS, all cores 20.8× and 29.4× |
| **Workload** | Opening and fully decoding RAW files from 62 popular camera bodies, phones and drones (benches/popular-cameras.tsv), to 16-bit sensor data and to an 8-bit sRGB image with bilinear demosaic and camera white balance, each library on the same files, with all cores and with one thread. |
| **Metric** | time (median speedup per file) |
| **Hardware** | AMD Ryzen 7 9700X (8 cores / 16 threads, 64 GB DDR5); Apple M1 Ultra (64 GB) |
| **OS** | Linux 6.12 (Debian 13); macOS 27.0 |
| **Toolchain** | rustc 1.99.1 and GCC 14.2 (Linux); rustc 1.95.0 and Apple clang 21.0.0 (macOS); cargo build --release; FlashRaw 0.3.1 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS, Windows, WASM; Metal GPU path on macOS; C API |
| **Install** | cargo add flashraw |
| **Links** | [repository](https://github.com/ybouane/flashraw) · [documentation](https://docs.rs/flashraw) · [benchmark](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md) |

## Verdict

The headline 12.6x (Ryzen) and 19.2x (M1 Ultra) decode medians are with all cores, where FlashRaw parallelises codecs that LibRaw decodes on one thread. On one thread the medians fall to 3.43x and 2.08x for decoding and 2.41x and 2.06x for RAW to RGB. That is still faster on nearly every file, but the 12-19x is mostly parallelism.

**Why tier A:** First-party, with the comparison script, camera list, raw per-machine results, build commands and flags, rustc and GCC versions and both machines published, and an explicit list of files where FlashRaw loses.

## Use it when

- You batch-decode or thumbnail RAW files on multi-core machines
- You want RAW decoding without a C++ dependency, or in WASM

## Skip it when

- You need LibRaw's coverage of unusual or legacy formats exactly
- Memory per decode is tight: on all cores FlashRaw's plain decode uses more memory than LibRaw

## How it is fast

Splits even sequential entropy-coded streams (lossless JPEG, Nikon, Sony and others) into independently decoded parts so all cores work, uses SIMD kernels, and develops to sRGB in one fused multi-threaded pass instead of LibRaw's several full-image passes.

## What it costs

- Higher peak memory on parallel decodes
- A newer and less widely used decoder than LibRaw

## Problems with the evidence

- The headline numbers use all cores; the one-thread speedups are 2-3.4x
- Measured on FlashRaw 0.3.1; the current release is 0.7.0
- The macOS runs had background load (median load average 7.2)
- Medians over the files both libraries decode; formats LibRaw can't read are left out

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Median speedup of FlashRaw over the 62 files of
>
> — [github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c…](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md)

> | decode vs LibRaw | all | **12.6×** | 7.78× | 58/59 | **19.2×** | 11.4× | 59/59 | | decode vs LibRaw | 1 | **3.43×** | 2.87× | 59/59 | **2.08×** | 2.50× | 59/59 |
>
> — [github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c…](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md)

> | RAW→RGB vs LibRaw | all | **11.8×** | 9.61× | 59/59 | **22.1×** | 17.0× | 59/59 | | RAW→RGB vs LibRaw | 1 | **2.41×** | 2.23× | 59/59 | **2.06×** | 2.04× | 59/59 | | RAW→sRGB vs LibRaw + Little CMS | all | **20.8×** | 18.4× | 59/59 | **29.4×** | 23.6× | 59/59 |
>
> — [github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c…](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md)

> | **LibRaw** | 0.22.0, its `Makefile.dist`, `-O3` (+ `-march=native` on x86-64), zlib; all cores = OpenMP build, 1 thread = default build |
>
> — [github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c…](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md)

> | CPU | AMD Ryzen 7 9700X, 8 cores / 16 threads, 32 MB L3 | Apple M1 Ultra, 16 performance + 4 efficiency cores | | Memory, OS | 64 GB DDR5, Linux 6.12 (Debian 13) | 64 GB, macOS 27.0 | | Compilers | rustc 1.99.1, GCC 14.2 | rustc 1.95.0, Apple clang 21.0.0 |
>
> — [github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c…](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md)

> version 0.3.1 (commit `61c32fb`), `cargo build --release -p flashraw-cli --features jpegxl`
>
> — [github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c…](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md)

> FlashRaw's lead with all cores comes from parallelising the codecs the   others run on one thread.
>
> — [github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c…](https://github.com/ybouane/flashraw/blob/b589404090c992b051dc314d5cbe638a2c177187/docs/benchmarks.md)

</details>
