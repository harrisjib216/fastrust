# botorch-rust (BoTorch-compatible Bayesian optimization with a native Rust backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust reimplementation of BoTorch's API that runs small Bayesian-optimization loops tens of times faster, converging to BoTorch's speed as the GP grows.

| | |
|---|---|
| **Beats** | BoTorch (main at da00e0401) on PyTorch 2.13.0 CPU |
| **Claimed result** | 1 thread: BO loop (30 iterations, Hartmann-6) 350.6 ms vs 16.59 s (47×); optimize_acqf LogEI 2.4 ms vs 98.3 ms (40×), with sum(x) <= 2 constraint 39.3 ms vs 3.52 s (90×); qLogNEI 24.1 vs 229.0 ms (9.5×); fit n = 20 1.7 ms vs 299.5 ms (172×), n = 100 11×, n = 300 257.2 vs 352.2 ms (1.4×); MOBO loop 8.34 s vs 116.98 s (14×) |
| **Workload** | Hartmann-6 and BraninCurrin/DTLZ2 Bayesian optimization: GP fitting, acquisition optimization with 10 restarts and 512 raw samples, and full BO loops through the Python API |
| **Metric** | median wall time over seeded runs (5 runs, 3 for BO loops) after warm-up |
| **Hardware** | Intel Core Ultra 7 155H laptop (22 logical CPUs) |
| **OS** | Windows 11 |
| **Toolchain** | Python 3.13.12, PyTorch 2.13.0 (CPU), BoTorch main at da00e0401 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Python 3.11+; native float64 CPU backend, optional Torch backend |
| **Install** | pip install botorch-rust |
| **Links** | [repository](https://github.com/m-colley/botorch-rust) · [documentation](https://pypi.org/project/botorch-rust/) · [benchmark](https://github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097a778c617e97/README.md#benchmarks) |

## Verdict

The comparison is careful: same tasks, same raw samples, restarts and explicit base samples, both libraries pinned to one thread for the headline column, and results shown to match. The large gains (47x for a 30-iteration BO loop, 40x for LogEI optimization, 172x for fitting a 20-point GP) are on the small problems BO usually runs, where BoTorch's PyTorch dispatch and autograd overhead dominate; the gain shrinks as linear algebra takes over (11x at 100 points, 1.4x at 300).

**Why tier A:** First-party, but scripts/benchmark.py is public, with CPU, OS, Python, PyTorch and the BoTorch commit stated, seeds varied, and single-thread and default-thread columns both reported.

## Use it when

- BO with cheap objectives, many repetitions for benchmarking, or interactive loops
- Small to medium datasets (up to ~100 points) where BoTorch's overhead dominates

## Skip it when

- Large GPs (hundreds of points or more), where Cholesky time dominates and the gain falls to ~1.4x
- You need BoTorch features listed as gaps in its API coverage inventory, or GPU training

## How it is fast

GP fitting, posteriors, acquisition values and analytic gradients are computed natively in float64 Rust without building PyTorch autograd graphs, removing per-operation dispatch overhead that dominates BoTorch on models of tens to a few hundred points.

## What it costs

- Separate implementation that must track BoTorch's semantics; parity is tested numerically against pinned BoTorch

## Problems with the evidence

- Single machine; Windows laptop
- Gains depend strongly on problem size

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> on an Intel Core Ultra 7 155H laptop (22 logical CPUs, Windows 11) with Python 3.13.12, PyTorch 2.13.0 on the CPU and BoTorch main at da00e0401. "1 thread" sets `torch.set_num_threads(1)` and `botorch_rs.set_num_threads(1)`
>
> — [github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097…](https://github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097a778c617e97/README.md)

> | BO loop, 30 iterations | 350.6 ms | 16.59 s | 47× | 165.8 ms | 19.12 s | 115× | | optimize_acqf, LogEI, q = 1 | 2.4 ms | 98.3 ms | 40× | 736 µs | 131.3 ms | 178× | | optimize_acqf, LogEI, q = 1, sum(x) <= 2 | 39.3 ms | 3.52 s | 90× | 46.6 ms | 3.50 s | 75× |
>
> — [github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097…](https://github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097a778c617e97/README.md)

> | optimize_acqf, qLogNEI, q = 1 | 24.1 ms | 229.0 ms | 9.5× | 10.2 ms | 208.4 ms | 20× | | fit, n = 20 | 1.7 ms | 299.5 ms | 172× | 1.8 ms | 350.2 ms | 199× | | fit, n = 100 | 17.2 ms | 192.8 ms | 11× | 17.7 ms | 232.3 ms | 13× | | fit, n = 300 | 257.2 ms | 352.2 ms | 1.4× | 260.2 ms | 305.6 ms | 1.2× | | MOBO loop, qLogNEHVI, 20 iterations | 8.34 s | 116.98 s | 14× |
>
> — [github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097…](https://github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097a778c617e97/README.md)

> - **`optimize_acqf`:** 10 restarts and 512 raw samples on a 50-point model with fixed hyperparameters.   - qLogEI uses the same 512 explicit base samples in both libraries.
>
> — [github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097…](https://github.com/m-colley/botorch-rust/blob/5d28fab1e65c67ce15c65c3b18097a778c617e97/README.md)

</details>
