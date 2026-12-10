# la-stack (fixed-dimension stack-allocated linear algebra)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Small fixed-dimension f64 linear algebra on stack arrays, with LU, LDLT and certified determinants; 1.3x to 3.2x faster than nalgebra's SMatrix for LU solves up to D=8.

| | |
|---|---|
| **Beats** | nalgebra 0.35.0 with fixed-size SMatrix/SVector, and faer 0.24.4 |
| **Claimed result** | LU factor + one solve, median ns (la-stack v0.5.4 vs nalgebra 0.35.0 / faer 0.24.4): D=2 2.03568 vs 4.45772 / 127.938 (2.18979× / 62.8477×); D=3 9.80694 vs 31.3746 (3.19923× vs nalgebra); D=4 2.16608×; D=5 1.51832×; D=8 1.27001×; D=16 0.871093× (nalgebra faster); D=64 17915.3 vs 14234.3 / 12540.4 (0.794533× / 0.69998×, both faster). |
| **Workload** | lu_solve Criterion benchmark: factor a D×D f64 matrix with partial pivoting and solve one right-hand side, D = 2, 3, 4, 5, 8, 16, 32, 64; the bench checks that la-stack, nalgebra and faer agree. |
| **Metric** | median time per call (Criterion), with 95% confidence intervals |
| **Hardware** | Apple M4 Max (arm64) |
| **OS** | macOS 27.2.1 (arm64) |
| **Toolchain** | Rust 1.100.0 (RUSTUP_TOOLCHAIN in the run payload; repository pins 1.100.1); release profile lto = "fat", codegen-units = 1 |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; no runtime dependencies by default |
| **Install** | cargo add la-stack |
| **Links** | [repository](https://github.com/acgetchell/la-stack) · [documentation](https://docs.rs/la-stack) · [benchmark](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md) |

## Verdict

For LU factor-plus-solve on small fixed sizes the published Criterion run shows la-stack 2.2x to 3.2x faster than nalgebra's fixed-size SMatrix for D=2 to 4, 1.5x at D=5 and 1.27x at D=8. From D=16 up nalgebra is as fast or faster (0.87x at 16, 0.79x at 64), and faer wins at 64, so the speedup holds only for the small dimensions the crate targets.

**Why tier A:** First-party, but the Criterion suite is public, the README table names the exact crate versions and measured source digest, the toolchain is pinned (rust-toolchain.toml 1.100.1, run under 1.100.0) with fat LTO and one codegen unit, and the run payload records the CPU (Apple M4 Max).

## Use it when

- You solve or take determinants of many small fixed-size systems (2x2 to 8x8), as in computational geometry predicates or Delaunay triangulation
- You need certified determinant signs or exact rational solves for near-singular inputs

## Skip it when

- Your matrices are 16x16 or larger: nalgebra was as fast or faster from D=16, and faer from D=64
- You need f32, complex or generic scalars, or broad linear algebra (eigenvalues, SVD): the crate deliberately supports finite f64 and optional BigRational only

## How it is fast

Matrices are const-generic [[f64; D]; D] arrays held inline, so a factorization never allocates and the compiler knows the full size; for D ≤ 4 determinants have closed forms (det_direct) behind an adaptive floating-point error filter. faer, built for large dynamic matrices, pays a per-call setup cost that dominates at these sizes, which is why the faer ratios are so large for tiny D.

## What it costs

- Dimension must be known at compile time
- A deliberately small API: f64 and exact rationals only

## Problems with the evidence

- First-party numbers from a single trial on one Apple M4 Max machine; the README itself makes no significance claim
- The faer ratios (up to 62.8x) mostly measure faer's per-call overhead on tiny dynamic matrices, not a better LU algorithm
- Only the LU-solve table is in the README; other kernels are in the linked run evidence

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> Fast, stack-allocated linear algebra for fixed dimensions in Rust.
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | Dimension | la-stack v0.5.4 | nalgebra 0.35.0 | faer 0.24.4 | Speedup vs nalgebra | Speedup vs faer |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | 2 | 2.03568<br>[2.03521, 2.03768] | 4.45772<br>[4.45145, 4.46162] | 127.938<br>[127.501, 128.618] | 2.18979× | 62.8477× |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | 3 | 9.80694<br>[9.78888, 9.82592] | 31.3746<br>[31.2597, 32.2559] | 155.795<br>[155.273, 156.394] | 3.19923× | 15.8862× |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | 2.16608× | 7.8233× |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | 1.51832× | 5.31264× |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | 1.27001× | 2.56887× |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | 0.871093× | 1.3384× |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> | 64 | 17915.3<br>[17788.1, 17947.7] | 14234.3<br>[14216, 14273.7] | 12540.4<br>[12526.9, 12563.7] | 0.794533× | 0.69998× |
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> Representative benchmark: `lu_solve` factors the matrix and solves one right-hand side.
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> Intervals are recorded marginal timing intervals; ratios are point estimates, with no ratio intervals or significance claims.
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> Trial 1 of this complete run (separate trial; no pooled significance claim).
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> - Large matrices/dimensions with parallelism: use [`faer`](https://crates.io/crates/faer)
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> `Matrix<const D: usize>` for fixed-size square `f64` matrices backed by `[[f64; D]; D]`
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/README.md)

> use nalgebra::{Const, DimMin, SMatrix, SVector};
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/benches/vs_linalg.rs)

> "cpu": "Apple M4 Max (arm64)"
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/docs/performance-runs/runs/c71813e122e5fde26d26511b6a57ca21e5a24ed1b03bce2905029cf518ffd29e/run.json)

> "RUSTUP_TOOLCHAIN": "1.100.0"
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/docs/performance-runs/runs/c71813e122e5fde26d26511b6a57ca21e5a24ed1b03bce2905029cf518ffd29e/run.json)

> Collection segment `081b4a0390324a1794091ed46711f042` started: 1794894043471548000 (Unix ns).
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/docs/performance-runs/runs/c71813e122e5fde26d26511b6a57ca21e5a24ed1b03bce2905029cf518ffd29e/report.md)

> channel = "1.100.1"
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/rust-toolchain.toml)

> [profile.release] lto = "fat" codegen-units = 1
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/Cargo.toml)

> "os": "macOS-27.2.1-arm64-arm-64bit-Mach-O"
>
> — [github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863…](https://github.com/acgetchell/la-stack/blob/36a7120678c2c93da528fdd44f87863a0ddbe02f/docs/performance-runs/runs/c71813e122e5fde26d26511b6a57ca21e5a24ed1b03bce2905029cf518ffd29e/run.json)

</details>
