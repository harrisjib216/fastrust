# utf8-to-utf32 (SIMD UTF-8 to UTF-32 conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Validating UTF-8 to UTF-32 conversion at 4.6-7.3x std's from_utf8 + chars() with AVX-512, and ahead of simdutf C++ on x86.

| | |
|---|---|
| **Beats** | std's from_utf8 followed by chars(); simdutf 0.7 (C++) and simdutf8 + chars() as the strongest alternatives |
| **Claimed result** | x86 AVX-512, GB/s: this crate 6.80 / 5.74 / 5.88 / 5.66 / 3.67 (ASCII/Latin/CJK/box/emoji) vs std from_utf8 + chars() 1.49 / 0.79 / 1.18 / 0.88 / 1.01 and simdutf 5.02 / 3.80 / 4.03 / 3.78 / 3.79; best SIMD vs best other on x86: 1.36, 1.51, 1.46, 1.50, 0.97 |
| **Workload** | Strict conversion of about 1 MB of ASCII, Latin, CJK, box-drawing and emoji text; lossy conversion of input with an error every ~12 bytes |
| **Metric** | throughput (GB/s of UTF-8 input, median of 7 runs) |
| **Hardware** | Intel Xeon with AVX-512 VBMI2 (KVM guest, 8 vCPUs); also an aarch64 machine, a POWER9 and a Spacemit X60 (RVV) |
| **OS** | Linux |
| **Toolchain** | Rust 1.99.1, LTO release build, default RUSTFLAGS with runtime dispatch (nightly 1.102 for VSX and RVV) |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-11-22 |
| **Platforms** | x86/x86-64 (SSE4.1, AVX2, AVX-512), aarch64 NEON, POWER9 VSX and RISC-V RVV on nightly; scalar elsewhere; no_std |
| **Install** | cargo add utf8-to-utf32 |
| **Links** | [repository](https://github.com/lu-zero/utf8-to-utf32) · [documentation](https://docs.rs/utf8-to-utf32) · [benchmark](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/docs/performance.md) |

## Verdict

On an AVX-512 Xeon (KVM guest) the AVX-512 kernel converts 1 MB inputs at 5.66-6.80 GB/s against 0.79-1.49 GB/s for std from_utf8 + chars() (4.6x on ASCII to 7.3x on 2-byte Latin, derived from page data), and is 1.36-1.51x simdutf C++ on every class but emoji (0.97). The README publishes its losses: NEON trails simdutf on ASCII and CJK, and the RVV kernel trails simdutf's RVV backend on 2- to 4-byte text.

**Why tier A:** First-party, but the result files and scripts are in the repository with rustc versions, build mode, CPU and dates for each architecture.

## Use it when

- Converting large UTF-8 buffers to code points, such as terminal emulators and text layout
- You need std-identical error positions or lossy output from a SIMD converter

## Skip it when

- Short strings, where chars() is fine
- RISC-V RVV or emoji-heavy text, where simdutf is faster

## How it is fast

Per-architecture SIMD kernels (SSE4.1, AVX2, AVX-512, NEON, VSX, RVV) chosen at runtime that classify and widen 1- to 4-byte sequences in blocks, with a fast scalar path and std-compatible error reporting.

## What it costs

- VSX and RVV kernels need nightly Rust
- Destination buffer must be at least as long as the input

## Problems with the evidence

- x86 figures from one Xeon in a KVM guest; code layout moved identical scalar code by up to 30%
- Not checked on AMD or other Intel generations
- First-party; published November 2026

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> One Intel Xeon with AVX-512 VBMI2 (the CPU model string only says "Intel(R) Xeon(R) Processor"), Rust 1.99.1, default `RUSTFLAGS` and runtime dispatch, measured on 2026-11-21/22 in a KVM guest with 8 vCPUs.
>
> — [github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a366…](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/docs/performance.md)

> | simdutf 0.7 (C++) | 5.02 | 3.80 | 4.03 | 3.78 | 3.79 | – |
>
> — [github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a366…](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/docs/performance.md)

> | std `from_utf8` + `chars()` | 1.49 | 0.79 | 1.18 | 0.88 | 1.01 | – |
>
> — [github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a366…](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/docs/performance.md)

> | this crate, avx512 | 6.80 | 5.74 | 5.88 | 5.66 | 3.67 | – |
>
> — [github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a366…](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/docs/performance.md)

> | x86 | 1.36 (sse4.1 vs simdutf) | 1.51 (avx512 vs simdutf) | 1.46 (avx512 vs simdutf) | 1.50 (avx512 vs simdutf) | 0.97 (avx512 vs simdutf) | 1.18 (avx2 vs utf8_chunks) |
>
> — [github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a366…](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/docs/performance.md)

> All figures are GB/s of UTF-8 input, median of 7 runs over inputs of about 1 MB, LTO release builds.
>
> — [github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a366…](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/docs/performance.md)

> NEON loses ASCII and CJK to simdutf C++ (the ASCII ordering is not stable across builds), and RVV matches simdutf's RVV backend on ASCII but loses the 2- to 4-byte classes.
>
> — [github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a366…](https://github.com/lu-zero/utf8-to-utf32/blob/a6988263909d9c30424f82307a3660063159fb4c/README.md)

</details>
