# libjpeg-turbo-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust port of libjpeg-turbo; decodes up to 23% faster than C at most x86-64 sizes and beats zune-jpeg in 31 of 34 cases, but portable encoding trails C by 0%-8%.

| | |
|---|---|
| **Beats** | zune-jpeg (the image crate's default JPEG decoder) for decoding, and C libjpeg-turbo 3.1.x/3.2.0 for decoding and encoding |
| **Claimed result** | Decode vs zune-jpeg: 31 wins / 3 losses of 34 cases, e.g. 4K progressive 0.65× and 4K 4:2:0 0.74× of zune's time; 1.31× faster at 1080p through the image crate. Decode vs C libjpeg-turbo 3.1.2 on i5-10400: 1920x1080 4:2:0 19,736 vs 22,031 µs (0.90x), 3840x2160 78,868 vs 89,325 (0.88x), 64x64 60 vs 49 (1.23x). Portable encode vs C 3.2.0 on EPYC 7763: 1920x1080 4:2:0 8,171 vs 7,643 µs (1.07x), 4:2:2 10,471 vs 9,685 (1.08x). Native encode on i5-10400: 1920x1080 4:2:0 10,273 vs 10,474 (0.98x). M1 Pro decode 1080p 4:2:0 12,159 vs 11,333 (1.07x) |
| **Workload** | Decode and encode quality-75 JPEGs from 64x64 to 3840x2160 at 4:2:0, 4:2:2 and 4:4:4 subsampling; a 34-case matrix up to 8K against zune-jpeg |
| **Metric** | time per image (ratio is Rust time over C or zune time; below 1 is faster) |
| **Hardware** | Intel Core i5-10400 (turbo off, performance governor); AMD EPYC 7763 GitHub runner for portable encode; Apple M1 Pro |
| **OS** | Linux (x86-64 runs); macOS (M1 Pro) |
| **Toolchain** | rustc 1.98.1, stock cargo build --release (portable encode table); native tables add -C target-cpu=native |
| **Measured** | 2026-09-08 |
| **Last commit** | 2026-12-05 |
| **Platforms** | x86-64 (AVX2/SSE2), AArch64 (NEON), WebAssembly SIMD128, and scalar on other targets; no_std-capable; C ABI for TurboJPEG 3 |
| **Install** | cargo add libjpeg-turbo-rs |
| **Links** | [repository](https://github.com/developer0hye/libjpeg-turbo-rs) · [documentation](https://docs.rs/libjpeg-turbo-rs) · [benchmark](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md) |

## Verdict

Decoding holds up: it won 31 of 34 cases against zune-jpeg and on x86-64 decoded at 0.77x to 0.97x of C libjpeg-turbo's time from 320x240 up (C was faster at 64x64 and 640x480 4:2:0). Encoding does not beat C in a portable build: a stock cargo build --release took 1.00x to 1.08x C 3.2.0's time on a Zen 3 runner, and only a target-cpu=native build on an i5-10400 beat C 3.1.2, by 2% to 7%.

**Why tier A:** Public C and Rust harnesses in the repository, CPU, C library version and build flags stated per table, and the portable-encode run records rustc 1.98.1; first-party, and the encode run was on a shared CI runner.

## Use it when

- You decode JPEGs in Rust and want C-level speed with no C toolchain
- You want a TurboJPEG-compatible C ABI implemented in Rust

## Skip it when

- Encode throughput on a portable build is critical; C libjpeg-turbo is still 5-10% faster at 1080p
- You need a memory-safety guarantee: the README says it makes none, and the SIMD kernels are unsafe

## How it is fast

It ports libjpeg-turbo's SIMD kernels (IDCT/FDCT, color conversion, upsampling, Huffman) to Rust intrinsics for AVX2, SSE2, NEON and SIMD128, chosen by runtime detection, including a BMI1/LZCNT/BMI2 Huffman bit-packing path and an FMA float DCT.

## What it costs

- Native-CPU builds are a little faster but only valid on the build host's CPU
- The classic libjpeg v6b/v7 ABIs are not supported

## Problems with the evidence

- First-party; the portable-encode numbers come from a shared GitHub runner whose governor could not be pinned
- The x86-64 decode and native-encode tables are from May 2026 against C 3.1.2, the portable-encode table from September 2026 against C 3.2.0
- At very small images (64x64) C decodes faster

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | **zune-jpeg** (the `image` crate's default) | **31 wins / 3 losses** of 34 scored cases (±2% threshold) across subsampling × progressive × 16×16→8K, quiet aarch64, 2026-07-28; e.g. 4K progressive **0.65×**, 4K 4:2:0 **0.74×** of zune's time. Through the `image`-crate bridge: **1.31× faster** at 1080p.
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> Intel Core i5-10400 @ 2.90GHz (turbo off, `performance` governor), C libjpeg-turbo 3.1.2, quality 75:
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> | 64x64 | 4:2:0 | 60 | 49 | 1.23x | | 320x240 | 4:2:0 | 769 | 996 | **0.77x** |
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> | 1920x1080 | 4:2:0 | 19,736 | 22,031 | **0.90x** |
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> | 3840x2160 | 4:2:0 | 78,868 | 89,325 | **0.88x** |
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> on a GitHub-hosted AMD EPYC 7763 (Zen 3) runner against upstream's official libjpeg-turbo 3.2.0 package, quality 75
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> | 1920x1080 | 4:2:0 | 8,171 | 7,643 | 1.07x | | 1920x1080 | 4:2:2 | 10,471 | 9,685 | 1.08x |
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> | 1920x1080 | 4:2:0 | 10,273 | 10,474 | **0.98x** |
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> | 4:2:0 | 12,159 | 11,333 | 1.07x |
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> The portable encoder trails C 3.2.0 by 0–14 % (5–10 % at 1080p) on Zen 3 and Zen 4 runners; the 2026-05 native i5-10400 build beat C 3.1.2 by 2–7 %.
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

> | Rust | rustc 1.98.1 (2026-09-01), default features (`simd`) |
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/experiments/portable_vs_native_x86_64_2026-09-08.md)

> this project makes **no memory-safety guarantee**
>
> — [github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea…](https://github.com/developer0hye/libjpeg-turbo-rs/blob/1f3320a486e0af8d0cea8e81e503ceedd406ce13/README.md)

</details>
