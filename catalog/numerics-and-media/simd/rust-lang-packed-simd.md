# packed_simd (portable SIMD vector types, the std::simd prototype)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> The 2018 prototype of std::simd; its example ports ran 4x to 6x faster single-threaded than scalar Rust built for the native CPU, but the crate is nightly-only and superseded by std::simd.

| | |
|---|---|
| **Beats** | The same kernels written as scalar Rust in each example, built with --release and -C target-cpu=native so LLVM could auto-vectorize them (ISPC also compared) |
| **Claimed result** | Time in ms, single-threaded explicit SIMD vs scalar Rust. aobench 800 x 600: dual-core AVX1 i5 @1.8 GHz vector 1458 vs scalar 5884 (4.0x), tiled 1328 (4.4x), ISPC 1158 (5.1x); Xeon E5-2690 v4 vector 692 vs 2981 (4.3x), tiled 640 (4.7x), ISPC 576 (5.2x); Xeon Gold 6148 vector 802 vs 3215 (4.0x), ISPC 491 (6.5x). stencil: i5 vector 630 vs 2842 (4.5x), ISPC 558 (5.0x); Xeon E5 276 vs 1499 (5.4x), ISPC 287 (5.2x); Xeon Gold 278 vs 1654 (6.0x), ISPC 185 (9.0x). Black-Scholes on the i5: simd 367 vs 998 (2.7x), ISPC 360 (2.8x); binomial put: simd 651 vs 2057 (3.2x), ISPC 805. With rayon threads added, mandelbrot simd vs single-threaded scalar was 4.1x on the i5 but only 2x on the 28- and 40-core Xeons. README summary against ISPC: aobench [-1.02x, +1.53x], stencil [+1.06x, +1.72x], mandelbrot [-1.74x, +1.2x]. |
| **Workload** | ISPC and Benchmarks Game kernels ported to packed_simd: aobench (ambient-occlusion ray caster, 800 x 600), a 3D stencil, Black-Scholes and binomial option pricing, and mandelbrot (800 x 800), each in scalar, explicit-SIMD and (with rayon) parallel variants, timed end to end with hyperfine. |
| **Metric** | time (ms per run) |
| **Hardware** | Dual-core AVX1 Intel Core i5 @ 1.8 GHz; 28-core Xeon E5-2690 v4 @ 2.60 GHz; 40-core Xeon Gold 6148 @ 2.40 GHz |
| **Toolchain** | Nightly Rust of mid-2018 (date not given); cargo build --release with RUSTFLAGS="-C target-cpu=native" (256-bit and 128-bit vector builds) |
| **Measured** | 2018-09 |
| **Last commit** | 2026-09-15 |
| **Platforms** | x86, x86_64, ARM, AArch64, PowerPC, MIPS and wasm targets; nightly Rust only |
| **Install** | cargo add packed_simd (0.3.9, nightly only); new code should use std::simd under #![feature(portable_simd)] |
| **Links** | [repository](https://github.com/rust-lang/packed_simd) · [documentation](https://docs.rs/packed_simd) · [benchmark](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/aobench/readme.md) |

## Verdict

The 2018 example results are real and sizeable: single-threaded explicit-SIMD versions ran 4.0x to 6.0x faster than the scalar code on aobench and stencil, and 2.7x to 3.2x on option pricing, roughly level with ISPC. But the numbers come from 2018 nightlies on the authors' examples, and the crate itself is now formally superseded by std::simd (the portable_simd feature) and supports only the latest nightly, so the speedup is a reason to use explicit SIMD, not this crate.

**Why tier A:** The examples and their benchmark.sh scripts (hyperfine, --release, -C target-cpu=native) are in the repository and each table names its CPU; first-party, and the nightly toolchain date is not recorded.

## Use it when

- Maintaining older nightly code that already depends on packed_simd
- Reading the examples as a guide to restructuring kernels (structure-of-arrays, masks, tiling) for explicit SIMD

## Skip it when

- Writing new code: use std::simd on nightly, or a stable crate such as wide or pulp
- You need stable Rust: the crate only supports the most recent nightly
- Simple loops LLVM already auto-vectorizes; the wins here come from kernels with branches and gathers, such as ray tracing and option pricing

## How it is fast

Fixed-width vector types (f32x8, u32x4 and so on) compile to the platform's vector registers through LLVM's portable vector intrinsics, so a kernel written lane-wise processes 4 to 16 values per instruction with masks for branches, instead of hoping the auto-vectorizer recognizes a scalar loop; the examples add data-layout changes (structure-of-arrays, tiling) and rayon for threads.

## What it costs

- Nightly-only, with an API that differs from today's std::simd
- Explicit lane-width code needs builds per target feature level (the examples build 128-bit and 256-bit variants with target-cpu=native)

## Problems with the evidence

- Measured in August and September 2018 on unspecified nightlies; neither the crate nor today's compilers were re-measured, and current LLVM may auto-vectorize some scalar kernels better
- The scalar baselines are the authors' own ports, and the explicit-SIMD versions also change data layout, so part of the gain is restructuring rather than the library
- The mandelbrot simd variant is also parallel, so its comparison with single-threaded scalar mixes threads and SIMD, and it scaled poorly on the many-core Xeons
- In the binomial-put table the ISPC row's 7.4x speedup does not match its 805 ms time against the 2057 ms scalar run (about 2.6x, derived from page data)
- Whether 0.3.9 still builds on today's nightly was not checked

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> On a dual core AVX1 i5 @1.8 GHz:  | 800 x 600    | time [ms] <br> Rust | speedup vs `scalar` [-] | |--------------|---------------------|-------------------------| | `scalar`     | 5884                | 1.0x                    | | `scalar_par` | 2206                | 2.7x                    | | `vector`     | 1458                | 4.0x                    | | `vector_par` | 622                 | 9.…
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/aobench/readme.md)

> On a 28 core Xeon CPU E5-2690 v4 @ 2.60GHz:  | 800 x 600    | time [ms] <br> Rust | speedup vs `scalar` [-] | |--------------|---------------------|-------------------------| | `scalar`     | 2981                | 1.0x                    | | `scalar_par` | 163                 | 18.2x                   | | `vector`     | 692                 | 4.3x                    | | `vector_par` | 98           …
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/aobench/readme.md)

> On a 40 core Xeon Gold 6148 CPU @ 2.40GHz:  | 800 x 600    | time [ms] <br> Rust | speedup vs `scalar` [-] | |--------------|---------------------|-------------------------| | `scalar`     | 3215                | 1.0x                    | | `scalar_par` | 186                 | 17.0x                   | | `vector`     | 802                 | 4.0x                    | | `vector_par` | 106           …
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/aobench/readme.md)

> RUSTFLAGS="-C target-cpu=native ${RUSTFLAGS}" \          cargo build --release --no-default-features \          --features="${FEATURES},256bit"
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/aobench/benchmark.sh)

> hyperfine "../target/release/aobench ${WIDTH} ${HEIGHT} --algo ${alg}"
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/aobench/benchmark.sh)

> | `scalar`     |                2842 |                    1.0x | | `vector`     |                 630 |                    4.5x | | `vector_par` |                 444 |                    6.4x | | `ispc`       |                 558 |                     5.0x |
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/stencil/readme.md)

> | `scalar`     |                1499 | 1.0x                    | | `vector`     |                 276 | 5.4x                    | | `vector_par` |                 167 | 9.0x                    | | `ispc`       |                 287 | 5.2x                    |
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/stencil/readme.md)

> On a 40 core Xeon Gold 6148 CPU @ 2.40GHz:  | 800 x 600    | time [ms] <br> Rust | speedup vs `scalar` [-] | |--------------|---------------------|-------------------------| | `scalar`     |                1654 |                    1.0x | | `vector`     |                 278 |                    6.0x | | `vector_par` |                 148 |                    11.2x | | `ispc`       |              …
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/stencil/readme.md)

> | `scalar`     |                998 | 1.0x                       | | `simd`       |                367 | 2.7x                       | | `par_simd`   |               246 | 4.1x                       | | `ispc`       |                360 | 2.8x                       |
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/options_pricing/readme.md)

> | `scalar`     |               2057 | 1.0x                       | | `simd`       |               651 | 3.2x                       | | `par_simd`   |               279 | 4.3x                       | | `ispc`       |                805 | 7.4x                       |
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/options_pricing/readme.md)

> * `simd`: parallelized SIMD algorithm
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/mandelbrot/readme.md)

> | `scalar`   | 86.6                | 1.0x        | | `simd`     | 21.0                | 4.1x        |
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/mandelbrot/readme.md)

> | `scalar`   | 50.8                | 1.0x                    | | `simd`     | 25.1                | 2x                      | | `ispc`     | 14.4                | 3.52x                   |
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/mandelbrot/readme.md)

> On a 40 core Xeon Gold 6148 CPU @ 2.40GHz:  | 800 x 800  | time [ms] <br> Rust | speedup vs `scalar` [-] | |------------|---------------------|-------------| | `scalar`   | 59.9                | 1.0x        | | `simd`     | 29.9                | 2.0x        |
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/examples/mandelbrot/readme.md)

> * `aobench`: `[-1.02x, +1.53x]`, * `stencil`: `[+1.06x, +1.72x]`, * `mandelbrot`: `[-1.74x, +1.2x]`,
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/README.md)

> **NOTE**: This crate has been superceded by the [`rust-lang/portable-simd`] repo, which is the implementation for [`std::simd`].
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/README.md)

> **WARNING**: this crate only supports the most recent nightly Rust toolchain and will be superseded by [`#![feature(portable_simd)]`](https://github.com/rust-lang/portable-simd).
>
> — [github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44…](https://github.com/rust-lang/packed_simd/blob/944205df1498a3e66b21af85a2c44836da9f911c/README.md)

</details>
