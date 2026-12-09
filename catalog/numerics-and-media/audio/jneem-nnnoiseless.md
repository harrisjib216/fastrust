# nnnoiseless (RNNoise port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Safe-Rust port of Xiph's RNNoise denoiser, reported 15% faster than the C original in 2020; upstream has since added AVX2/SSE4.1 builds.

| | |
|---|---|
| **Beats** | RNNoise, Xiph's C noise-suppression library, as of 2020 (before the 0.2 release's AVX2/SSE4.1 builds) |
| **Claimed result** | Rust port about 15% faster than the original C RNNoise (July 2020), after being about 50% slower before optimization |
| **Workload** | Denoising audio with the RNNoise model (input not stated) |
| **Metric** | time |
| **Measured** | 2020-07 |
| **Last commit** | 2026-09-28 |
| **Platforms** | Portable pure Rust; optional C API with an RNNoise-compatible header via cargo-c |
| **Install** | cargo add nnnoiseless |
| **Links** | [repository](https://github.com/jneem/nnnoiseless) · [documentation](https://docs.rs/nnnoiseless) · [benchmark](https://jneem.github.io/nnnoiseless/) |

## Verdict

In July 2020 the author reported the safe-Rust port about 15% faster than the C code it came from, after starting about 50% slower, but gave no machine, input, compiler flags or timings. Upstream has moved since: RNNoise 0.2 recommends building with AVX2 or enabling x86 runtime CPU detection for AVX2/SSE4.1, so the 2020 comparison says nothing about the current C library.

**Why tier D:** A single percentage in the author's porting write-up; no hardware, flags, input or raw timings.

## Use it when

- You want RNNoise-style noise suppression from Rust without a C toolchain
- You want a drop-in for the RNNoise C API built from safe Rust

## Skip it when

- You need the newest RNNoise models or speed: RNNoise 0.2 has retrained models and AVX2/SSE4.1 paths that nnnoiseless's 2020 comparison predates

## How it is fast

The port rewrote the C code's indexed loops as iterator code (zips, chunks_exact) so LLVM drops bounds checks, stored network weights row-major, and unrolled the inner products four ways with separate accumulators so the auto-vectorizer can use SIMD.

## What it costs

- Relies on the auto-vectorizer rather than hand-written SIMD, so speed varies with compiler and target-cpu

## Problems with the evidence

- No published benchmark: one percentage, no method
- Compared against the 2020 C code, not RNNoise 0.2

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> July 12, 2020
>
> — [jneem.github.io/nnnoiseless/](https://jneem.github.io/nnnoiseless/)

> Yes, apparently, by about 50%.
>
> — [jneem.github.io/nnnoiseless/](https://jneem.github.io/nnnoiseless/)

> Current score: the rust version (still 100% safe) is about 15% faster, and there’s probably plenty more still on the table.
>
> — [jneem.github.io/nnnoiseless/](https://jneem.github.io/nnnoiseless/)

> `nnnoiseless` is a rust crate for suppressing audio noise. It is a rust port of the [`RNNoise`][1] C library
>
> — [github.com/jneem/nnnoiseless/blob/49fa1945e997f0fee4814a5038703fb40…](https://github.com/jneem/nnnoiseless/blob/49fa1945e997f0fee4814a5038703fb40aaf756c/README.md)

> It is recommended to either set -march= in the CFLAGS to an architecture with AVX2 support or to add --enable-x86-rtcd to the configure script so that AVX2 (or SSE4.1) can at least be used as an option.
>
> — [github.com/xiph/rnnoise/blob/70f1d256acd4b34a572f999a05c87bf00b6773…](https://github.com/xiph/rnnoise/blob/70f1d256acd4b34a572f999a05c87bf00b67730d/README)

</details>
