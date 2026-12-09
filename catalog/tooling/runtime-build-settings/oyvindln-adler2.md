# adler2 built with x86-64-v2/v3 target features

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build settings for faster binaries](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `0BSD OR MIT OR Apache-2.0` · 🟡 stale

> The Adler-32 crate behind miniz_oxide says building for x86-64-v2 speeds it up ~50-150% and x86-64-v3 a further ~50%, from approximate first-party numbers.

| | |
|---|---|
| **Beats** | adler2 compiled for the default x86_64 target (baseline SSE2), as Cargo builds it without RUSTFLAGS |
| **Claimed result** | On a Ryzen 5600, SSE 4.1 (x86-64-v2) can give a ~50-150% speedup and LZCNT (x86-64-v3) a further ~50%, against a default build that the README puts at 3-4 GB/s |
| **Workload** | adler2's own Criterion benchmarks (Adler-32 over in-memory buffers), sizes not stated |
| **Metric** | throughput (relative) |
| **Hardware** | AMD Ryzen 5600 (as stated) |
| **Toolchain** | RUSTFLAGS -C target-feature=+sse4.1, -C target-cpu=x86-64-v2 or x86-64-v3 (rustc version not stated) |
| **Measured** | 2024-08 |
| **Last commit** | 2025-06-10 |
| **Platforms** | Any Rust target; no_std; the speedup applies to x86_64 builds |
| **Install** | RUSTFLAGS="-C target-cpu=x86-64-v2" (or x86-64-v3) when building; adler2 itself comes in through miniz_oxide/flate2 |
| **Links** | [repository](https://github.com/oyvindln/adler2) · [documentation](https://docs.rs/adler2) · [benchmark](https://github.com/oyvindln/adler2/blob/89a031a0f42eeff31c70dc598b398cbf31f1680f/README.md) |

## Verdict

The README says building with SSE 4.1 (x86-64-v2) gives a ~50-150% speedup and LZCNT (x86-64-v3) a further ~50%, which is plausible for a safe-Rust checksum that relies on auto-vectorization, but it publishes only these approximate ranges from one Ryzen 5600, with no table, rustc version or input sizes, and the sentence trails off unfinished.

**Why tier D:** First-party and directional: approximate ranges "judging by the crate benchmarks" on a stated CPU, with the Criterion bench in the repository but no published results or toolchain.

## Use it when

- You build for machines you control (servers, CI images) and can set target-cpu to x86-64-v2 or v3
- zlib decompression or compression through flate2's default miniz_oxide backend shows Adler-32 in profiles

## Skip it when

- You ship one binary to arbitrary x86_64 machines: a v2/v3 build will not run on CPUs without those features
- Adler-32 is your bottleneck: a SIMD implementation with runtime detection such as simd-adler32 is several times faster without changing build flags

## How it is fast

adler2 is safe Rust with no explicit SIMD: it sums bytes in four-lane u32 blocks and leaves vectorization to LLVM, which can only use SSE2 under the default x86_64 target; enabling SSE4.1 (and the x86-64-v3 instructions) lets LLVM emit tighter vector code for the same loop.

## What it costs

- Binaries built for x86-64-v2/v3 fail with an illegal-instruction error on older CPUs
- Needs RUSTFLAGS or a .cargo/config.toml setting rather than a Cargo feature

## Problems with the evidence

- Approximate ranges only, from one CPU, with no rustc version or buffer sizes
- The README sentence ends with a trailing comma, so the description of the results may be incomplete
- A target-cpu change affects the whole binary, so the overall gain depends on everything else in it

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> Judging by the crate benchmarks, on a Ryzen 5600, compiling with SSE 4.1 (enabled in x86-64-v2 feature level) enabled can give a ~50-150% speedup, enabling the LZCNT instruction (enabled in x86-64-v3 feature level) can give a further ~50% speedup,
>
> — [github.com/oyvindln/adler2/blob/89a031a0f42eeff31c70dc598b398cbf31f…](https://github.com/oyvindln/adler2/blob/89a031a0f42eeff31c70dc598b398cbf31f1680f/README.md)

> Due to the way the algorithm works this crate and the fact that it's not possible to use explicit simd in safe rust currently, this crate benefits drastically from being compiled with newer cpu instructions enabled
>
> — [github.com/oyvindln/adler2/blob/89a031a0f42eeff31c70dc598b398cbf31f…](https://github.com/oyvindln/adler2/blob/89a031a0f42eeff31c70dc598b398cbf31f1680f/README.md)

> Decent performance (3-4 GB/s) (see note).
>
> — [github.com/oyvindln/adler2/blob/89a031a0f42eeff31c70dc598b398cbf31f…](https://github.com/oyvindln/adler2/blob/89a031a0f42eeff31c70dc598b398cbf31f1680f/README.md)

</details>
