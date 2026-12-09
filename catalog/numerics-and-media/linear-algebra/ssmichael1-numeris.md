# numeris

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> no_std numerics library whose small-matrix QR, SVD and eigendecompositions beat nalgebra by 1.5-2.5x, while nalgebra keeps the edge on matmul, LU and Cholesky.

| | |
|---|---|
| **Beats** | nalgebra (and faer) for small fixed-size matrices |
| **Claimed result** | QR 4x4 46.0 ns vs nalgebra 90.6 ns, QR 6x6 83.4 vs 208 ns; SVD 6x6 607 vs 915 ns; symmetric eigen 6x6 303 vs 535 ns. Slower: matmul 4x4 6.7 vs 4.9 ns, Cholesky 4x4 25.1 vs 11.5 ns; matmul 200x200 306 us vs faer 179 us |
| **Workload** | Small fixed-size (4x4, 6x6) and dynamic (50x50, 200x200) matrix multiply and LU, QR, SVD, Cholesky and symmetric eigendecompositions in f64 |
| **Metric** | time per operation |
| **Hardware** | Apple Silicon (aarch64, NEON); model not stated |
| **OS** | macOS (implied) |
| **Toolchain** | Criterion |
| **Last commit** | 2026-12-05 |
| **Platforms** | portable; no_std, WASM; SIMD on NEON and x86 |
| **Install** | cargo add numeris |
| **Links** | [repository](https://github.com/ssmichael1/numeris) · [documentation](https://docs.rs/numeris) · [benchmark](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md) |

## Verdict

The README table backs the headline decompositions: QR 6x6 83.4 ns vs nalgebra's 208 ns, symmetric eigen 6x6 303 vs 535 ns, SVD 6x6 607 vs 915 ns. But nalgebra wins 4x4 and 6x6 matmul, LU, and Cholesky 4x4 (11.5 vs 25.1 ns), and faer is faster at 200x200 matmul, so it is not a general speedup.

**Why tier C:** First-party Criterion comparison with the bench in the repository, but the hardware is only 'Apple Silicon', with no rustc version, flags or date.

## Use it when

- You do many small QR, SVD or symmetric eigen decompositions (robotics, filters, orbit determination)
- You need no_std or WASM and an optimisation/ODE toolkit in the same crate

## Skip it when

- Your hot path is small matmul, LU or Cholesky, where nalgebra was faster in the README
- Your matrices are 200x200 or larger: faer was 1.7x faster at matmul

## How it is fast

Const-generic stack matrices with column-major [[T; M]; N] storage and hand-written SIMD kernels, so small decompositions run without heap allocation or dynamic dispatch.

## What it costs

- Smaller ecosystem and fewer decompositions for large dynamic matrices than nalgebra or faer

## Problems with the evidence

- First-party; machine only given as 'Apple Silicon', no rustc version or flags
- No x86 numbers are published

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Measured on Apple Silicon (aarch64, NEON) with Criterion. Compared against [nalgebra](https://crates.io/crates/nalgebra) and [faer](https://crates.io/crates/faer).
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

> | matmul 4x4 | 6.7 ns | **4.9 ns** | 56 ns |
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

> | matmul 200x200 (dyn) | 306 us | 293 us | **179 us** |
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

> | QR 4x4 | **46.0 ns** | 90.6 ns | 299 ns |
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

> | QR 6x6 | **83.4 ns** | 208 ns | 439 ns |
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

> | SVD 6x6 | **607 ns** | 915 ns | 1.85 us |
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

> | Cholesky 4x4 | 25.1 ns | **11.5 ns** | 130 ns |
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

> | Eigen sym 6x6 | **303 ns** | 535 ns | 1.08 us |
>
> — [github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b6…](https://github.com/ssmichael1/numeris/blob/de29c2c542e2941a6936e9f9f785b6b69b251e2d/README.md)

</details>
