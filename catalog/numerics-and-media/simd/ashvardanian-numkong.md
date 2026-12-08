# NumKong, formerly SimSIMD (SIMD distance kernels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `C (SIMD kernels) with Rust bindings` · `Apache-2.0` · 🟢 active

> SIMD distance kernels in C with Rust bindings; up to 118x faster than GCC's f16 loops, but 1.15-2.1x faster than GCC's auto-vectorized f32 loops, and never measured against Rust.

| | |
|---|---|
| **Beats** | Plain distance loops in C auto-vectorized by GCC 12, over f32 and over _Float16 inputs; not rustc/LLVM, and not the Rust loops a Rust user would otherwise write |
| **Claimed result** | Sapphire Rapids, throughput in K/s, GCC 12 f32 vs GCC 12 f16 vs NumKong f16: inner product 3,810 vs 192 vs 5,990 (31x); cosine distance 3,280 vs 336 vs 6,880 (20x); Euclidean distance 4,620 vs 147 vs 5,320 (36x); Jensen-Shannon divergence 1,180 vs 18 vs 2,140 (118x). Against GCC's f32 loops, NumKong's f16 kernels are 1.57x, 2.10x, 1.15x and 1.81x faster (derived from page data). |
| **Workload** | Pairwise distance kernels (dot product, cosine, Euclidean, Jensen-Shannon) over two vectors, repeated, compared with plain C loops over the same types compiled by GCC 12 with auto-vectorization; the vector length is not stated (the library's benchmarks default to 1,536 dimensions). |
| **Metric** | throughput (distance computations per second) |
| **Hardware** | Intel Sapphire Rapids (4th-gen Xeon) |
| **Toolchain** | GCC 12 for the baseline; flags not stated |
| **Last commit** | 2026-12-01 |
| **Platforms** | x86 (Haswell AVX2 through Sapphire Rapids AVX-512 and AMX), Arm (NEON, SVE, SME), RISC-V RVV, LoongArch, Power and WebAssembly, selected at runtime; the Rust crate compiles the C sources in its build script, and main (8.0.0-rc.1) needs Rust 1.100 |
| **Install** | cargo add numkong (7.8.7; the simsimd crate stopped at 6.5.16 in March 2026) |
| **Links** | [repository](https://github.com/ashvardanian/NumKong) · [documentation](https://docs.rs/numkong) · [benchmark](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md) |

## Verdict

The headline 20x-118x gains are NumKong's f16 kernels against GCC 12's f16 code, which GCC barely vectorizes. Against GCC's auto-vectorized f32 loops, the faster baseline, NumKong's f16 kernels are 1.15x to 2.1x faster while reading half as many bytes. The measurement compares C with C, not Rust. Neither vector length nor compiler flags are given, and the numbers have not changed since at least mid-2024. The Rust crates ship a Criterion benchmark against native Rust loops, but no results are published.

**Why tier C:** First-party table with the CPU (Sapphire Rapids) and compiler (GCC 12) named, but no vector size, flags, OS, date or baseline source; the Rust benchmark suite exists in the old SimSIMD repository without published results.

## Use it when

- Distances over f16, bf16, i8 or binary vectors, where compilers fall back to scalar code and the gap is largest
- You want one dependency that picks AVX2, AVX-512, NEON or SVE at runtime instead of compiling per target
- Mixed-precision math where accumulation accuracy matters as much as speed

## Skip it when

- Your vectors are f32 and a simple loop already auto-vectorizes: the published gain over GCC's f32 code was 1.15x to 2.1x, and nobody has published a comparison with rustc's
- You need a pure-Rust build without a C compiler, or a toolchain older than the crate's MSRV
- You compute a handful of distances per call, where FFI and dispatch overhead outweigh kernel speed

## How it is fast

Hand-written kernels per instruction set, chosen at runtime by CPU detection. For half-precision and other narrow types they use F16C or AVX-512 FP16 conversions, widening FMAs (Arm FMLAL, x86 VDPBF16PS, VNNI for 8-bit) and masked loads that process the tail without a scalar loop. Accumulation is in wider precision with compensation where needed. Compilers rarely produce these from a plain loop over _Float16, f16 or bf16, which is where most of the gap comes from.

## What it costs

- Builds C sources through build.rs, so cross-compiling needs a C toolchain for the target
- Lower-precision inputs (f16, bf16, i8) trade accuracy for speed; the kernels' wider accumulation limits but doesn't remove that
- Frequent major versions and a rename: simsimd 6.x to numkong 7.x, with 8.0 in release candidates

## Problems with the evidence

- The baseline is C compiled with GCC 12, not Rust compiled with LLVM; rustc's auto-vectorization of f32 loops differs, and stable Rust has no native f16 arithmetic to compare against.
- The f16 improvement column compares NumKong's f16 kernels with GCC's f16 output, the weakest baseline; against GCC's f32 output the gains are 1.15x to 2.1x, and f16 inputs also halve the memory traffic.
- The table has been in the README unchanged since at least SimSIMD 4.4.0 (June 2024); the vector length, flags and date of the measurement are not given.
- The old SimSIMD repository has a Criterion benchmark comparing the Rust bindings with native Rust loops, but its results aren't published.
- The project renamed SimSIMD to NumKong; the simsimd crate is no longer updated.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> On Intel Sapphire Rapids, NumKong was benchmarked against auto-vectorized code compiled with GCC 12.
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md)

> GCC handles single-precision `float` well, but struggles with `_Float16` and other mixed-precision paths:
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md)

> | Inner Product | 3,810 K/s | 192 K/s | 5,990 K/s | __31 x__ |
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md)

> | Cosine Distance | 3,280 K/s | 336 K/s | 6,880 K/s | __20 x__ |
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md)

> | Euclidean Distance ² | 4,620 K/s | 147 K/s | 5,320 K/s | __36 x__ |
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md)

> | Jensen-Shannon Divergence | 1,180 K/s | 18 K/s | 2,140 K/s | __118 x__ |
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md)

> NumKong's `f16` kernels are faster than GCC's `f32` output — not because of unrolling, but because they use [F16C](https://en.wikipedia.org/wiki/F16C) conversion instructions, widening FMA pipelines, and compensated accumulation that compilers do not synthesize from a plain `for` loop.
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/README.md)

> The main value over naive loops is the combination of SIMD and safer accumulation policy.
>
> — [github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa4…](https://github.com/ashvardanian/NumKong/blob/6f58f78de9431047c51544c765cfa412a1aeaf68/rust/README.md)

> On the Intel Sapphire Rapids platform, SimSIMD was benchmarked against auto-vectorized code using GCC 12.
>
> — [github.com/ashvardanian/SimSIMD/blob/fb7cbdda3d187e4875cef71f2d16c1…](https://github.com/ashvardanian/SimSIMD/blob/fb7cbdda3d187e4875cef71f2d16c1b739bff38f/README.md)

> | Inner Product | 3,810 K/s | 192 K/s | 5,990 K/s | __31 x__ |
>
> — [github.com/ashvardanian/SimSIMD/blob/3e21934fbe33cbfbd175ab82a83d3c…](https://github.com/ashvardanian/SimSIMD/blob/3e21934fbe33cbfbd175ab82a83d3cc937b21e2a/README.md)

> //! Compares SimSIMD vs native Rust implementations using Criterion.
>
> — [github.com/ashvardanian/SimSIMD/blob/fb7cbdda3d187e4875cef71f2d16c1…](https://github.com/ashvardanian/SimSIMD/blob/fb7cbdda3d187e4875cef71f2d16c1b739bff38f/scripts/bench.rs)

> .unwrap_or(1536)
>
> — [github.com/ashvardanian/SimSIMD/blob/fb7cbdda3d187e4875cef71f2d16c1…](https://github.com/ashvardanian/SimSIMD/blob/fb7cbdda3d187e4875cef71f2d16c1b739bff38f/scripts/bench.rs)

</details>
