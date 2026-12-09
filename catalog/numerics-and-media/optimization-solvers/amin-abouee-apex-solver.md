# apex-solver (nonlinear least squares for pose graphs, SLAM and bundle adjustment)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust nonlinear least-squares solver for SLAM and bundle adjustment; beat Ceres on two of four BAL problems but was slower on the rest and on most pose graphs.

| | |
|---|---|
| **Beats** | Ceres Solver 2.2.0 (C++), also GTSAM 4.3.0 and g2o, plus the Rust factrs and tiny-solver |
| **Claimed result** | Bundle adjustment vs Ceres iterative_schur: Trafalgar 4.6 vs 9.1 s, Dubrovnik 39.1 vs 51.1 s (apex faster); Ladybug 29.5 vs 6.6 s, Venice 336.6 vs 84.1 s (Ceres faster). Pose graphs vs Ceres: cubicle 2804.2 vs 1195.0 ms, torus3D 1019.4 vs 421.6 ms (Ceres faster); vs GTSAM on cubicle 2.80 s vs 5.92 s (2.1x faster) |
| **Workload** | Levenberg-Marquardt on 8 standard pose-graph datasets (SE2 and SE3, up to 10,000 poses) and 4 BAL bundle-adjustment problems with self-calibration (up to 1,778 cameras and 5M observations), 20-iteration cap for BA; only the optimize() call is timed |
| **Metric** | solve time (mean ± std over 5 or 3 runs) and final chi-squared / Huber RMSE |
| **Hardware** | Apple Mac mini M4 (10 cores), 32 GB RAM |
| **OS** | macOS |
| **Toolchain** | Rust 1.100.1 (opt-level=3, LTO); C++ -O3 -DNDEBUG -march=native with Eigen 5.0.1 |
| **Measured** | 2026-12-03 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target (faer and nalgebra backends) |
| **Install** | cargo add apex-solver |
| **Links** | [repository](https://github.com/amin-abouee/apex-solver) · [documentation](https://docs.rs/apex-solver) · [benchmark](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md) |

## Verdict

The project's own multi-solver benchmark is thorough and shows a mixed picture against Ceres, the usual default. On pose graphs Ceres was faster on 5 of 8 datasets (for example cubicle 1195.0 ms vs 2804.2 ms, torus3D 421.6 vs 1019.4 ms) and GTSAM on several more; apex-solver was the fastest Rust solver on every 3D dataset and 2.1x faster than GTSAM on cubicle. On bundle adjustment apex's explicit Schur path beat Ceres on Trafalgar (4.6 s vs 9.1 s) and Dubrovnik (39.1 s vs 51.1 s) with lower Huber RMSE, but Ceres was 4.5x faster on Ladybug (6.6 s vs 29.5 s) and 4x faster on Venice (84.1 s vs 336.6 s). Competitive and accurate, not generally faster than Ceres.

**Why tier A:** First-party, but hardware, rustc and C++ flags, every solver's version, run counts, timing scope and a reproduction script are all published, and accuracy is checked on a shared objective.

## Use it when

- You want a pure-Rust factor-graph or bundle-adjustment solver with accuracy on par with Ceres and GTSAM
- Your BA problems have few cameras and dense observations, where the explicit Schur path beat Ceres

## Skip it when

- You need the fastest solve on large-camera bundle adjustment or most pose graphs: Ceres was 2x to 4.5x faster there

## How it is fast

Analytic Lie-group Jacobians instead of autodiff, slot-map problem storage viewed by faer without copying, cached symbolic sparse Cholesky, and both explicit (sparse Cholesky on the reduced camera system) and implicit (matrix-free PCG) Schur complement solvers.

## What it costs

- API changed substantially in 1.7.0 (renamed Schur solvers, new damping)

## Problems with the evidence

- First-party benchmark on one Apple M4 machine
- Some apex pose-graph means are inflated by single outlier runs (median 35.4 ms on M3500 vs 53.6 ms mean)

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> **Hardware**: Apple Mac mini M4 (10 cores), 32 GB RAM, macOS **Build**: Rust 1.100.1 (`opt-level=3`, LTO); C++ `-O3 -DNDEBUG -march=native`
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | apex-solver (Explicit) | 257 | 65,132 | 225,911 | **0.7720 ± 0.0000** | 1.0171 | **4.6 ± 0.0** | 21 | | | Ceres (`iterative_schur`) | 257 | 65,132 | 225,911 | 0.8411 ± 0.0013 | 1.3150 | 9.1 ± 1.1 | 21 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | apex-solver (Explicit) | 356 | 226,730 | 1,255,268 | 0.7441 ± 0.0000 | 0.9285 | 39.1 ± 0.2 | 21 | | | Ceres (`iterative_schur`) | 356 | 226,730 | 1,255,268 | 0.7755 ± 0.0000 | 1.0013 | 51.1 ± 6.3 | 21 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | apex-solver (Implicit) | 1,723 | 156,502 | 678,718 | 0.8830 ± 0.0000 | 6.5584 | 29.5 ± 0.9 | 21 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | Ceres (`iterative_schur`) | 1,723 | 156,502 | 678,718 | **0.8752 ± 0.0002** | **1.1721** | **6.6 ± 0.4** | 21 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | apex-solver (Implicit) | 1,778 | 993,923 | 5,001,946 | **0.6840 ± 0.0000** | 0.8499 | 336.6 ± 0.4 | 21 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | Ceres (`iterative_schur`) | 1,778 | 993,923 | 5,001,946 | 0.6925 ± 0.0000 | 0.8580 | **84.1 ± 2.0** | 21 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | apex-solver | 2.7456e+03 | **4.115e-02** | 2804.2 ± 142.2 | 41 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | Ceres | 2.7469e+03 | 4.117e-02 | **1195.0 ± 13.8** | 32 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | apex-solver | 6.0405e+04 | 2.486e+00 | 1019.4 ± 52.5 | 15 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | Ceres | 6.0270e+04 | 2.481e+00 | **421.6 ± 16.1** | 14 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | apex-solver | 1.3514e+03 | **9.193e-02** | 238.7 ± 5.0 | 6 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> | | Ceres | 1.3529e+03 | 9.204e-02 | 157.0 ± 2.4 | 11 |
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> outperforms GTSAM by **2.1× on `cubicle`** (`2.80 s` vs `5.92 s`)
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

> median runtimes remain competitive (`35.4 ms` on `M3500`, `17.1 ms` on `mit`)
>
> — [github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab0739…](https://github.com/amin-abouee/apex-solver/blob/a990da6fd7444989dc03fab073979999942deaad/doc/performance.md)

</details>
