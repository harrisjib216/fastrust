# vek (generic 2D-4D game math)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Generic 2D-4D math for game engines; 1.2-4x faster than nalgebra on 4x4 determinant, inverse, multiply and transforms in mathbench, even elsewhere.

| | |
|---|---|
| **Beats** | nalgebra 0.35.0 small fixed-size f32 vectors, matrices and transforms |
| **Claimed result** | ns per op, vek vs nalgebra: matrix4 determinant 10.2196 vs 40.7346, transform point2 0.2261 vs 0.7113, transform vector2 0.2715 vs 0.8512, transform vector3 0.8165 vs 1.4770, matrix4 mul matrix4 4.9908 vs 6.3150, matrix4 inverse 22.2220 vs 26.7860 (3.99x, 3.15x, 3.14x, 1.81x, 1.27x, 1.21x) (ratios derived from page data). Even: ray-sphere intersection 17.4790 vs 17.5249 ns. Slower: matrix3 mul matrix3 3.3554 vs 3.1003 ns, rotation3 mul vector3 1.2763 vs 1.1947 ns. glam on matrix4 mul matrix4: 3.2445 ns |
| **Workload** | mathbench scalar benchmarks on f32: one operation applied over batches of 16 or 1,024 inputs (10,000 for ray-sphere and Euler), criterion time per element. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 3800X |
| **OS** | Linux |
| **Toolchain** | rustc 1.99.0 (b940084d7 2026-09-28), default bench profile plus RUSTFLAGS='-C target-cpu=native'; vek built with default-features = false (std, mint) |
| **Measured** | 2026-10-13 |
| **Last commit** | 2025-09-23 |
| **Platforms** | All Rust targets; no_std with the libm feature. The optional repr_simd representation needs nightly. |
| **Install** | cargo add vek |
| **Links** | [repository](https://github.com/yoanlcq/vek) · [documentation](https://docs.rs/vek) · [benchmark](https://github.com/bitshifter/mathbench-rs) |

## Verdict

In mathbench, vek beats nalgebra 3.1x to 4x on 4x4 determinant and 2D transforms and 1.2x to 1.8x on 4x4 inverse, 4x4 multiply and 3D vector transforms, but is even on vector ops and ray-sphere tests and slightly slower on 3x3 multiply and rotating a vector. The win is real but narrower than the README's "SIMD support" suggests: it was measured with vek's SIMD representation off, and glam is faster still on 4x4 multiply.

**Why tier A:** mathbench is public, and the README states the rustc version, RUSTFLAGS, CPU and every library version; it is written by the author of glam, a competing library, not by vek's authors.

## Use it when

- Game or graphics code that does many 4x4 determinants, inverses or 2D point and vector transforms and currently uses nalgebra.
- You want generic scalar types (f32, f64, integers) on small fixed-size vectors and matrices with no_std support.

## Skip it when

- Your hot path is 4x4 matrix multiply: glam measured 1.5x faster than vek in the same run.
- Your code is dominated by vector length, dot and normalize or rotating vectors, where nalgebra is the same speed or slightly faster.
- You need general N-dimensional or dynamically sized linear algebra.

## How it is fast

vek's types are plain fixed-size structs (Vec2-Vec4, Mat2-Mat4, Quaternion, Transform) with hand-written per-dimension formulas, so 4x4 determinant and inverse are straight-line code the optimizer can schedule, where nalgebra goes through generic dimension code. The README's SIMD support (repr_simd types) is nightly-only and was off in this benchmark, so none of the measured gain comes from explicit SIMD.

## What it costs

- Fixed set of types up to 4x4; no generic dimensions.
- The SIMD representation requires a nightly toolchain.

## Problems with the evidence

- mathbench is written by glam's author; vek's README makes no numeric claim, only 'with SIMD support and focus on convenience'.
- mathbench builds vek with default-features = false, so the nightly-only repr_simd types the README's 'SIMD support' refers to were not measured; repr_simd is not a default feature in any case.
- All published numbers use target-cpu=native on a Ryzen 7 3800X.
- Microbenchmarks of single operations over small batches; whole-program gains depend on the mix of operations.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> | benchmark                        |         glam   |       cgmath   |     nalgebra   |       euclid   |          vek   |   pathfinder   |   ultraviolet   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 determinant x1024        |    3.4266 ns   |  __2.3661 ns__ |   40.7346 ns   |    9.2307 ns   |   10.2196 ns   |      N/A       |   __2.3333 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | transform point2 x1024           |    0.4793 ns   |    1.2990 ns   |    0.7113 ns   |    0.2574 ns   |  __0.2261 ns__ |    0.4789 ns   |     0.4079 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | transform vector2 x1024          |    0.4203 ns   |      N/A       |    0.8512 ns   |  __0.2288 ns__ |    0.2715 ns   |      N/A       |     0.2513 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | transform vector3 x1024          |  __0.7452 ns__ |    2.5915 ns   |    1.4770 ns   |    0.8279 ns   |    0.8165 ns   |      N/A       |     0.8785 ns   |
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

> | matrix3 mul matrix3 x1024        |  __2.1312 ns__ |    5.4942 ns   |    3.1003 ns   |      N/A       |    3.3554 ns   |      N/A       |     3.3554 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | rotation3 mul vector3 x1024      |    1.6042 ns   |    1.2165 ns   |    1.1947 ns   |  __1.1409 ns__ |    1.2763 ns   |      N/A       |     1.1699 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> compiled with the `1.99.0 (b940084d7 2026-09-28)` Rust compiler with
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> These benchmarks were performed on an [AMD Ryzen 7 3800X] CPU on Linux.
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> * `vek` - `0.17.2`
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> * `nalgebra` - `0.35.0`
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> [dependencies.vek] version = "0.17.2" default-features = false features = ["std", "mint"]
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/Cargo.toml)

> `mathbench` is written by the author of [`glam`][glam]
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> Generic 2D-3D math swiss army knife for game engines, with SIMD support and focus on convenience.
>
> — [github.com/yoanlcq/vek/blob/b4c02f9d339e513fd22d756b0f37efb780c0be7…](https://github.com/yoanlcq/vek/blob/b4c02f9d339e513fd22d756b0f37efb780c0be73/README.md)

> `repr_simd` enables Nightly Rust's `repr_simd` and `simd_ffi` features
>
> — [github.com/yoanlcq/vek/blob/b4c02f9d339e513fd22d756b0f37efb780c0be7…](https://github.com/yoanlcq/vek/blob/b4c02f9d339e513fd22d756b0f37efb780c0be73/src/lib.rs)

</details>
