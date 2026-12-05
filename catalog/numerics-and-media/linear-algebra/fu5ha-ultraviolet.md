# ultraviolet (scalar and SoA "wide" graphics math)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0 OR Zlib` · 🟢 active

> Non-generic graphics math with scalar and SoA "wide" types; 1.5-17x faster than nalgebra on matrix inverse and determinant, about even elsewhere.

| | |
|---|---|
| **Beats** | nalgebra 0.35.0 small fixed-size f32 types, scalar and simba WideF32x4/WideF32x8 |
| **Claimed result** | Scalar, ns per op, ultraviolet vs nalgebra: matrix4 determinant 2.3333 vs 40.7346, matrix4 inverse 6.1286 vs 26.7860, matrix3 inverse 3.1408 vs 4.8496, ray-sphere intersection 5.7654 vs 17.5249 (17.5x, 4.37x, 1.54x, 3.04x) (derived from page data). Slower: matrix2 inverse 1.9215 vs 1.2120 ns, matrix4 mul matrix4 6.6484 vs 6.3150 ns. Wide, ultraviolet_f32x8 vs nalgebra_f32x8: matrix4 mul matrix4 2.5313 vs 4.5643 ns (1.80x) (derived from page data). Ray-sphere 0.7473 vs 0.7690 ns; nalgebra faster on matrix4 mul vector4 (0.3084 vs 0.3762 ns) and rotation3 mul vector3 (0.3611 vs 0.4429 ns) |
| **Workload** | mathbench scalar and wide benchmarks on f32: one operation applied over batches of 16 or 1,024 inputs (10,000 scalar and 80,000 wide for ray-sphere), criterion time per element; wide benchmarks use AoSoA types holding 4 or 8 values per struct. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 7 3800X |
| **OS** | Linux |
| **Toolchain** | rustc 1.99.0 (b940084d7 2026-09-28), default bench profile plus RUSTFLAGS='-C target-cpu=native' |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-10-04 |
| **Platforms** | All Rust targets; wide types use the wide crate (SSE/AVX on x86, NEON on aarch64, simd128 on wasm32, chosen at compile time) with a scalar fallback |
| **Install** | cargo add ultraviolet |
| **Links** | [repository](https://github.com/fu5ha/ultraviolet) · [documentation](https://docs.rs/ultraviolet) · [benchmark](https://github.com/bitshifter/mathbench-rs) |

## Verdict

In mathbench, scalar ultraviolet beats nalgebra 1.5x to 17x on 3x3 and 4x4 inverse, 4x4 determinant and ray-sphere tests, but is even on most vector and rotation ops and slower on 2x2 inverse and 4x4 multiply. Its wide types beat nalgebra's wide types 1.8x on 4x4 multiply but tie on ray-sphere and lose on matrix-vector and rotation-vector products: the large SoA gain comes from the layout, which nalgebra now also offers.

**Why tier A:** mathbench is public, and the README states the rustc version, RUSTFLAGS, CPU and every library version; it is written by the author of glam, a competing library, not by ultraviolet's authors.

## Use it when

- Graphics, physics or ray-tracing code that inverts or takes determinants of many 3x3 or 4x4 matrices.
- You can restructure hot loops to process 4 or 8 vectors at once with the wide types and want 4x4 multiply faster than nalgebra's simba types.

## Skip it when

- Your hot path is 4x4 matrix multiply on scalar types: glam was 2x faster and nalgebra slightly faster in the same run.
- Wide code dominated by matrix-vector or rotation-vector products, where nalgebra's wide types measured 1.2x faster.
- You need generic dimensions, generic scalars or general linear algebra beyond 4x4.

## How it is fast

Scalar types are plain, non-generic f32 structs with hand-written inverse and determinant formulas, where nalgebra goes through generic code (its 4x4 determinant is 17x slower here). The wide types (Vec3x8, Mat4x8 and so on) store 4 or 8 values per struct, one per SIMD lane, so each instruction works on 4 or 8 independent vectors; that layout, not ultraviolet specifically, accounts for the 10x-class gains over one-at-a-time code.

## What it costs

- Wide types require restructuring data into AoSoA form and replacing branches with lane masks.
- Uses rotors rather than quaternions, and a fixed set of non-generic types up to 4x4.

## Problems with the evidence

- mathbench is written by glam's author; ultraviolet's own README makes no numeric claim beyond a 'factor of 10' for SoA over AoS layouts and points to mathbench.
- All published numbers use target-cpu=native on a Ryzen 7 3800X; the f32x8 columns need AVX2, and default x86_64 builds get only SSE2.
- Measured ultraviolet 0.10.0 (wide 0.7); the repository has since moved to wide 1.7 for an unreleased 0.11.
- Microbenchmarks of single operations over small batches; whole-program gains depend on the mix of operations.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-05</summary>

> | matrix4 determinant x1024        |    3.4266 ns   |  __2.3661 ns__ |   40.7346 ns   |    9.2307 ns   |   10.2196 ns   |      N/A       |   __2.3333 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 inverse x1024            |   10.9287 ns   |   25.2419 ns   |   26.7860 ns   |   31.8244 ns   |   22.2220 ns   |      N/A       |   __6.1286 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix3 inverse x1024            |    4.1165 ns   |    8.5685 ns   |    4.8496 ns   |      N/A       |      N/A       |      N/A       |   __3.1408 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | ray-sphere intersection x10000   |    8.0682 ns   |   16.3118 ns   |   17.5249 ns   |   16.3678 ns   |   17.4790 ns   |      N/A       |   __5.7654 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix2 inverse x1024            |  __0.9549 ns__ |    1.2330 ns   |    1.2120 ns   |      N/A       |      N/A       |    1.0188 ns   |     1.9215 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 mul matrix4 x1024        |  __3.2445 ns__ |    6.2365 ns   |    6.3150 ns   |    6.1518 ns   |    4.9908 ns   |      N/A       |     6.6484 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | benchmark                      |   glam_f32x1   |   ultraviolet_f32x4   |   nalgebra_f32x4   |   ultraviolet_f32x8   |   nalgebra_f32x8   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 mul matrix4 x1024      |    3.1637 ns   |           3.4517 ns   |        7.4823 ns   |         __2.5313 ns__ |        4.5643 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | ray-sphere intersection x80000 |    9.2936 ns   |           1.2298 ns   |        1.2658 ns   |         __0.7473 ns__ |        0.7690 ns   |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | matrix4 mul vector4 x1024      |    0.7989 ns   |           0.7317 ns   |        0.5645 ns   |           0.3762 ns   |      __0.3084 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> | rotation3 mul vector3 x1024    |    1.5995 ns   |           0.8711 ns   |        0.7122 ns   |           0.4429 ns   |      __0.3611 ns__ |
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> compiled with the `1.99.0 (b940084d7 2026-09-28)` Rust compiler with
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> These benchmarks were performed on an [AMD Ryzen 7 3800X] CPU on Linux.
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> * `nalgebra` - `0.35.0`
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> * `ultraviolet` - `0.10.0`
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> `mathbench` is written by the author of [`glam`][glam]
>
> — [github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acb…](https://github.com/bitshifter/mathbench-rs/blob/5d2fb0650538f3668837a059acbd3a10d4cf6069/README.md)

> (factor of 10) faster than an standard "AoS" (Array of Structs) layout,
>
> — [github.com/fu5ha/ultraviolet/blob/950927038e3d4e3f7857b811aeac0b2b7…](https://github.com/fu5ha/ultraviolet/blob/950927038e3d4e3f7857b811aeac0b2b7289ec1b/README.md)

> See [`mathbench-rs`](https://github.com/bitshifter/mathbench-rs) for latest benchmarks.
>
> — [github.com/fu5ha/ultraviolet/blob/950927038e3d4e3f7857b811aeac0b2b7…](https://github.com/fu5ha/ultraviolet/blob/950927038e3d4e3f7857b811aeac0b2b7289ec1b/README.md)

</details>
