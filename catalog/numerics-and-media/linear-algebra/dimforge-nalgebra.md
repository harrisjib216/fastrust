# nalgebra with SIMD AoSoA types (f32x4/f32x8/f32x16)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> nalgebra's generic SIMD AoSoA types (Vector3<f32x4> and friends) ran 2x to 4x faster than plain f32 nalgebra on batched math in a 2020 benchmark, on par with ultraviolet.

| | |
|---|---|
| **Beats** | nalgebra with plain f32 components (array-of-structures), plus glam, ultraviolet, vek, cgmath and euclid in the same mathbench-rs run |
| **Claimed result** | Without target-cpu=native, per 16 elements, nalgebra_f32x4 vs nalgebra (f32) vs glam: vector3 dot 6.6820 vs 25.5593 vs 13.6831 ns; euler 3d x10000 4.546 vs 17.84 vs 6.311 us; quaternion mul quaternion 14.6380 vs 39.3908 vs 27.3533 ns; matrix4 mul matrix4 0.06897 vs 0.1285 vs 0.07653 us, with nalgebra_f32x16 at 0.4467 us. With target-cpu=native, vector3 dot nalgebra_f32x16 4.4944 ns vs nalgebra 25.3941 ns |
| **Workload** | A modified mathbench-rs: unary and binary vector, matrix, quaternion and isometry operations timed for 16 elements at a time (so AoSoA and plain types do the same work), plus euler integration over 10,000 entities; nalgebra 0.21 pre-release with f32 and packed_simd f32x4/f32x8/f32x16 components against ultraviolet, glam, vek, cgmath and euclid. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 3900X 12-Core Processor |
| **Toolchain** | nightly Rust (packed_simd); cargo bench with codegen-units = 1, with and without RUSTFLAGS='-C target-cpu=native' |
| **Measured** | 2020-03-23 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Anywhere Rust builds; the SIMD types come from the simba crate |
| **Install** | cargo add nalgebra simba, then use e.g. Vector3<simba::simd::WideF32x4> |
| **Links** | [repository](https://github.com/dimforge/nalgebra) · [documentation](https://docs.rs/nalgebra) · [benchmark](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/) |

## Verdict

In the author's mathbench-rs fork, timing 16 elements per operation, nalgebra with f32x4 components beat plain nalgebra by about 2x to 4x (vector3 dot 6.68 vs 25.56 ns, euler 3d 4.546 vs 17.84 us, derived from page data) and matched ultraviolet's wide types; f32x8/f32x16 help further only with AVX enabled and regress some 4x4 matrix rows. The gain is the expected one from processing 4 to 16 entities per instruction and requires restructuring data into wide types.

**Why tier A:** Public benchmark fork, command lines and Cargo profile (codegen-units = 1) and CPU stated; the exact nightly used for packed_simd is not given.

## Use it when

- Running the same linear algebra over many entities (particles, rigid bodies, rays), where data can be grouped 4 to 16 at a time
- You already use nalgebra and want SIMD without switching to ultraviolet or glam

## Skip it when

- One-off operations on single vectors or matrices: the wide types need batches to pay off
- Algorithms with data-dependent branches, which have to be rewritten with lane masks
- 4x4 matrix work with f32x16, which regressed in the benchmark

## How it is fast

Because nalgebra is generic over its scalar, a Vector3 can hold SIMD lanes in each component (array-of-structures-of-arrays): one Vector3<f32x4> is four vectors, and every operation runs on four (or 8/16) entities per instruction with no shuffles, instead of hoping LLVM vectorizes one vector's three components.

## What it costs

- Data must be repacked into wide types, and individual entities are accessed through lane extraction
- Generic, more verbose types and slower debug builds than ultraviolet or glam

## Problems with the evidence

- 2020 measurements on nalgebra 0.21 with packed_simd on nightly; simba now wraps the wide crate on stable and the numbers have not been republished
- Each timing covers 16 elements, a change the author made to the benchmark so AoSoA types are not penalized
- Plain f32 nalgebra was slower than glam on several rows (matrix4 determinant 690.7027 vs 85.5778 ns), so part of the gap is nalgebra's scalar path

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Here is the same benchmark with: command line: cargo bench options in Cargo.toml : codegen-units = 1 . CPU: AMD Ryzen 9 3900X 12-Core Processor benchmark nalgebra_f32x16 nalgebra_f32x8 nalgebra_f32x4 ultraviolet_f32x4 nalgebra ultraviolet glam vek cgmath euclid
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> euler 3d x10000 4.585 us 4.587 us 4.546 us 4.587 us 17.84 us 18.34 us 6.311 us 17.57 us 18.04 us 17.97 us
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> vector3 dot 5.7524 ns 5.8113 ns 6.6820 ns 6.3391 ns 25.5593 ns 26.1824 ns 13.6831 ns 25.4740 ns 25.9099 ns 26.1271 ns
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> quaternion mul quaternion 20.0365 ns 16.6831 ns 14.6380 ns 16.6299 ns 39.3908 ns 274.4676 ns 27.3533 ns 62.0697 ns 35.0299 ns 59.5286 ns
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> matrix4 mul matrix4 0.4467 us 0.08671 us 0.06897 us 0.07068 us 0.1285 us 0.1493 us 0.07653 us 2.024 us 0.1185 us 0.1152 us
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> matrix4 determinant n/a n/a n/a n/a 690.7027 ns n/a 85.5778 ns 176.1770 ns 110.6990 ns 174.6754 ns
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> command line: RUSTFLAGS='-C target-cpu=native' cargo bench
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> vector3 dot 4.4944 ns 4.5232 ns 6.4285 ns 6.2531 ns 25.3941 ns 24.9869 ns 13.6267 ns 24.5923 ns 25.9651 ns 25.8382 ns
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> I modified the benchmark of unary and binary operations so they measure the time to process 16 elements.
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> Because SIMD AoSoA is based on packed_simd, the use of SIMD types will only work with the nightly compiler.
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> As we can see, both ultraviolet_f32x4 and nalgebra_f32x4 yield roughly the same computation times.
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

> this will be possible in nalgebra in its next version 0.21.0
>
> — [dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/](https://dimforge.com/blog/2020/03/23/simd-aosoa-in-nalgebra/)

</details>
