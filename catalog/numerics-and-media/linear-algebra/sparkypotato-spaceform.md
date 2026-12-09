# spaceform (SIMD 3D math, against cgmath)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> SIMD 3D math library whose 'blows cgmath out of the water' table times loop-invariant work at about one cycle per op.

| | |
|---|---|
| **Beats** | cgmath (scalar 3D graphics math) |
| **Claimed result** | Matrix * Matrix 24 ns (cgmath) vs 0.95 ns; Matrix inverse 12 ns vs 0.95 ns; Vector + Vector 0.45 ns vs 0.23 ns. 'Worst case' table: Matrix * Matrix 30 ns vs 4.7 ns; Matrix inverse 22 ns vs 11.8 ns |
| **Workload** | Single vector, matrix and quaternion operations on f32 data, repeated 1000 times per iteration |
| **Metric** | time per operation |
| **Hardware** | Intel Core i7-4790K @ 4.6 GHz |
| **Toolchain** | nightly (rust-toolchain.toml) |
| **Measured** | 2021-12 |
| **Last commit** | 2025-07-14 |
| **Platforms** | x86_64 and others via scalar fallback |
| **Install** | cargo add spaceform |
| **Links** | [repository](https://github.com/SparkyPotato/spaceform) · [documentation](https://docs.rs/spaceform) · [benchmark](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/README.md) |

## Verdict

The headline table times a 4x4 matrix inverse at 0.95 ns and matrix-matrix multiply at 0.95 ns on a 4.6 GHz CPU, about four cycles, which a real inverse cannot do. The benchmarks compute the same black_box'd value 1000 times inside the timed loop, so the work is loop-invariant and can be hoisted; no cgmath benchmark is in the repository at all. The 'worst case' table (matrix multiply 30 vs 4.7 ns) is plausible for SIMD vs scalar, but unverifiable. The crate had one 0.1.0 release in 2021, and glam has long been the maintained SIMD default.

**Why tier D:** First-party table with implausible sub-nanosecond results; the cgmath side has no code in the repo.

## Use it when

- Never as a measured choice: use glam for SIMD 3D math

## Skip it when

- Any new project: glam or nalgebra are maintained and benchmarked

## How it is fast

Stores vectors and matrices in 128-bit SIMD registers (SSE on x86) so vector and matrix ops are single or few instructions, as glam does.

## Problems with the evidence

- Sub-nanosecond results for matrix inverse and multiply are not physically plausible
- No cgmath benchmark code in the repository

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Matrix * Matrix         | 24 ns     | 0.95 ns          | 2 ns Matrix transpose        | 2 ns      | 0.9 ns           | 2 ns Matrix inverse          | 12 ns     | 0.95 ns          | 2 ns
>
> — [github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e…](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/README.md)

> Vector + Vector         | 0.45 ns   | 0.23 ns          | 0.45 ns
>
> — [github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e…](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/README.md)

> Matrix * Matrix         | 30 ns     | 4.7 ns           | 19 ns
>
> — [github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e…](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/README.md)

> Matrix inverse          | 22 ns     | 11.8 ns          | 30 ns
>
> — [github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e…](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/README.md)

> Benchmarked on an i7-4790K @ 4.6 Ghz.
>
> — [github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e…](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/README.md)

> For matrix operations, `spaceform` blows `cgmath` out of the water.
>
> — [github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e…](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/README.md)

> let vec = black_box(Vector::new(1f32, 2f32, 3f32, 4f32));  	c.bench_function("1000 adds", |b| { 		b.iter(|| { 			for _ in 0..1000 { 				black_box(vec + vec);
>
> — [github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e…](https://github.com/SparkyPotato/spaceform/blob/0f80fe866bb1f2ab97d91d35c44e1258c5e5adf2/benches/benchmarks.rs)

</details>
