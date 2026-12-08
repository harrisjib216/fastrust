# cgmath (computer graphics math)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Graphics math library with 2D-4D types; 17x faster than nalgebra on 4x4 determinant but 1.8-3.2x slower on 3x3 and transform ops in mathbench.

| | |
|---|---|
| **Beats** | nalgebra 0.35.0 small fixed-size f32 vectors, matrices and transforms |
| **Claimed result** | ns per op, cgmath vs nalgebra: matrix4 determinant 2.3661 vs 40.7346 (17.2x faster) (derived from page data). Even: matrix4 mul matrix4 6.2365 vs 6.3150, matrix4 inverse 25.2419 vs 26.7860, ray-sphere intersection 16.3118 vs 17.5249 ns. Slower: matrix3 inverse 8.5685 vs 4.8496, matrix3 mul matrix3 5.4942 vs 3.1003, matrix3 mul vector3 2.6675 vs 0.8289, transform point3 3.0887 vs 1.0391, transform vector3 2.5915 vs 1.4770 ns (1.77x, 1.77x, 3.22x, 2.97x, 1.75x slower) (ratios derived from page data) |
| **Workload** | mathbench scalar benchmarks on f32: one operation applied over batches of 16 or 1,024 inputs (10,000 for ray-sphere and Euler), criterion time per element. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 3800X |
| **OS** | Linux |
| **Toolchain** | rustc 1.99.0 (b940084d7 2026-09-28), default bench profile plus RUSTFLAGS='-C target-cpu=native' |
| **Measured** | 2026-10-13 |
| **Last commit** | 2024-12-07 |
| **Platforms** | All Rust targets; the SIMD feature needs a pre-1.33 nightly and does not build on current toolchains |
| **Install** | cargo add cgmath |
| **Links** | [repository](https://github.com/rustgd/cgmath) · [documentation](https://docs.rs/cgmath) · [benchmark](https://github.com/bitshifter/mathbench-rs) |

## Verdict

cgmath's speed story is dimension-specific types and a SIMD path that only builds on a pre-1.33 nightly. In mathbench it is 17x faster than nalgebra on 4x4 determinant and about even on 4x4 multiply, 4x4 inverse and ray-sphere tests, but 1.8x to 3.2x slower on 3x3 inverse, 3x3 multiply, matrix-vector products and point and vector transforms. It is not a faster choice than the default.

**Why tier A:** mathbench is public, and the README states the rustc version, RUSTFLAGS, CPU and every library version; it is written by the author of glam, a competing library, not by cgmath's authors.

## Skip it when

- You are choosing a math library for speed: glam or ultraviolet beat it on most rows of the same benchmark, and nalgebra beats it on 3x3 and transform work.
- You need SIMD: cgmath's SIMD support does not build on any current toolchain.

## How it is fast

cgmath has separate, non-generic types for each dimension (Vector2-4, Matrix2-4, Quaternion) with per-dimension implementations, which is where its 4x4 determinant lead over nalgebra's generic code comes from. Its explicit SIMD implementation depends on the removed simd crate and specialization, so current builds are plain scalar code.

## What it costs

- Fixed set of types up to 4x4; no general linear algebra.
- Matrix inverse returns an Option, which adds a branch that glam and euclid skip.

## Problems with the evidence

- cgmath publishes no benchmark numbers of its own; the README only says the dimension-specific design is meant to make optimisations easier in the future.
- mathbench is written by glam's author.
- All published numbers use target-cpu=native on a Ryzen 7 3800X.
- cgmath 0.18.0 is from 2021, and the repository's last commit is from December 2024.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> | benchmark                        |         glam   |       cgmath   |     nalgebra   |       euclid   |          vek   |   pathfinder   |   ultraviolet   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 determinant x1024        |    3.4266 ns   |  __2.3661 ns__ |   40.7346 ns   |    9.2307 ns   |   10.2196 ns   |      N/A       |   __2.3333 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 mul matrix4 x1024        |  __3.2445 ns__ |    6.2365 ns   |    6.3150 ns   |    6.1518 ns   |    4.9908 ns   |      N/A       |     6.6484 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 inverse x1024            |   10.9287 ns   |   25.2419 ns   |   26.7860 ns   |   31.8244 ns   |   22.2220 ns   |      N/A       |   __6.1286 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | ray-sphere intersection x10000   |    8.0682 ns   |   16.3118 ns   |   17.5249 ns   |   16.3678 ns   |   17.4790 ns   |      N/A       |   __5.7654 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix3 inverse x1024            |    4.1165 ns   |    8.5685 ns   |    4.8496 ns   |      N/A       |      N/A       |      N/A       |   __3.1408 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix3 mul matrix3 x1024        |  __2.1312 ns__ |    5.4942 ns   |    3.1003 ns   |      N/A       |    3.3554 ns   |      N/A       |     3.3554 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix3 mul vector3 x1024        |  __0.7485 ns__ |    2.6675 ns   |    0.8289 ns   |      N/A       |    0.7689 ns   |      N/A       |     0.8302 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | transform point3 x1024           |  __0.8019 ns__ |    3.0887 ns   |    1.0391 ns   |    2.3868 ns   |  __0.8077 ns__ |  __0.8171 ns__ |     1.0302 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | transform vector3 x1024          |  __0.7452 ns__ |    2.5915 ns   |    1.4770 ns   |    0.8279 ns   |    0.8165 ns   |      N/A       |     0.8785 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> compiled with the `1.99.0 (b940084d7 2026-09-28)` Rust compiler with
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> These benchmarks were performed on an [AMD Ryzen 7 3800X] CPU on Linux.
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> * `cgmath` - `0.18.0`
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> * `nalgebra` - `0.35.0`
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> Note that `cgmath` and `nalgebra` matrix inverse methods return an `Option`
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> `mathbench` is written by the author of [`glam`][glam]
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> This design decision was made in order to simplify the implementation (Rust cannot parameterize over constants at compile time), and to make dimension-specific optimisations easier in the future.
>
> — [github.com/rustgd/cgmath/blob/ff840cbf48d79441eaac3e78155df4723511d…](https://github.com/rustgd/cgmath/blob/ff840cbf48d79441eaac3e78155df4723511d247/README.md)

> The current SIMD support depends on the deprecated "simd" package as well as the unstable "specialization" feature. To build this code, a pre-1.33 nightly build of Rust is required
>
> — [github.com/rustgd/cgmath/blob/ff840cbf48d79441eaac3e78155df4723511d…](https://github.com/rustgd/cgmath/blob/ff840cbf48d79441eaac3e78155df4723511d247/README.md)

</details>
