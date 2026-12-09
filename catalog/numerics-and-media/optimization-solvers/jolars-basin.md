# Basin (numerical optimization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust optimization library modelled on argmin; 1.3-5x faster on scalar solves and 3.5x on dense BFGS in its author's benchmarks, level on L-BFGS.

| | |
|---|---|
| **Beats** | argmin 0.11.0, the established pure-Rust optimization framework that Basin's design follows |
| **Claimed result** | Scalar solves, Basin vs argmin: Brent minimization 0.194 and 0.367 us vs 0.249 and 0.513 us; golden-section 0.629 and 0.642 us vs 1.255 and 1.278 us; Brent root finding 0.063 and 0.111 us vs 0.315 and 0.330 us. 100-variable Rosenbrock, elapsed time when the objective gap first fell below 1e-8 (read from the recorded traces): BFGS 8984892 ns (Basin, ndarray) vs 31804414 ns (argmin, ndarray) and 346052955 ns (argmin, Vec), 2823595 ns with Basin's nalgebra backend; L-BFGS 1179594 ns vs 1209395 ns (both nalgebra). That is 1.3x to 5x on the scalar solves, 3.5x for like-for-like BFGS and 1.03x for L-BFGS (derived from page data). |
| **Workload** | Scalar: minimize (x-2)^2 on [0,5] and a quartic on [-1,4], and find roots of x^2-2 and cos(x)-x, with matched tolerances, 25 paired batches of 4,096 fresh solves per library. Multivariate: chained Rosenbrock with n = 100 from (-1.2, 1, ...), identity initial inverse Hessian for BFGS and ten curvature pairs for L-BFGS, 11 repetitions with median timestamps; timings include setup and teardown. |
| **Metric** | median time per complete solve (scalar); elapsed time to reach a given objective gap (multivariate traces) |
| **Hardware** | AMD Ryzen 7 8700G (convergence traces); scalar machine not stated |
| **OS** | Linux |
| **Toolchain** | rustc 1.89.0, release build; Basin 4.0.0, argmin 0.11.0 |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Any Rust target including WASM; Vec, nalgebra, ndarray and faer backends; Python bindings |
| **Install** | cargo add basin |
| **Links** | [repository](https://github.com/jolars/basin) · [documentation](https://docs.rs/basin) · [benchmark](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/guide/benchmarks/scalar/index.md) |

## Verdict

On the author's scalar benchmarks Basin's Brent minimizer, golden-section search and Brent root finder took 0.063 to 0.642 us per solve against 0.249 to 1.278 us for argmin, with the same evaluation counts and accuracy. In the recorded 100-variable Rosenbrock traces Basin's BFGS reached an objective gap below 1e-8 in about 9.0 ms with ndarray against 31.8 ms for argmin with ndarray (and 346 ms with argmin's Vec backend); L-BFGS was level (1.18 ms vs 1.21 ms with nalgebra).

**Why tier C:** First-party. The competitor harness is in the repository and the convergence data record rustc 1.89.0 and the CPU, but they were produced from a working tree with uncommitted changes, and the scalar prose gives no machine.

## Use it when

- Many small scalar minimizations or root finds, where per-solve overhead dominates
- Dense quasi-Newton solves (BFGS) on problems of around a hundred variables
- You want a choice of nalgebra, ndarray or faer storage, or solvers argmin lacks (L-BFGS-B, BOBYQA, SLSQP, COBYLA)

## Skip it when

- L-BFGS on smooth problems: argmin was within a few percent in the same traces
- You depend on argmin's observer, checkpointing and executor ecosystem

## How it is fast

Solvers are driven by plain loops and direct callbacks rather than argmin's executor and observer machinery, which matters most when a whole solve takes well under a microsecond. For dense methods Basin keeps the inverse Hessian in the chosen backend's matrix type and applies rank-one updates in place, where argmin's BFGS builds vector outer products, and with the Vec backend does so with general-purpose vector math.

## What it costs

- A young library (first release April 2026, 4.0.0 by December 2026) with frequent major versions
- Basin's root finder uses a direct callback API rather than an executor, so per-iteration observation hooks differ from argmin's

## Problems with the evidence

- Benchmarks are the Basin author's; line searches and stopping rules differ between libraries, so the traces compare solver effectiveness rather than identical numerical work, as the benchmark README says
- Scalar results are sub-microsecond solves that mostly measure framework overhead
- The convergence data record a dirty working tree, so the exact code measured is not a public revision
- The time-to-gap figures here are read off the recorded traces; the guide presents them only as charts, and its benchmark pages are not yet on the live basin.rs site

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Basin and argmin 0.11.0 solve two scalar minimization and two root-finding problems in `f64` with supplied intervals and a limit of 200 iterations.
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/guide/benchmarks/scalar/index.md)

> On the quadratic and quartic, Basin's Brent minimizer took median times of 0.194 and 0.367 µs. Argmin took 0.249 and 0.513 µs. Basin's golden-section search took 0.629 and 0.642 µs, compared with 1.255 and 1.278 µs for argmin.
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/guide/benchmarks/scalar/index.md)

> For the square root and cosine equations, Basin's Brent root finder took 0.063 and 0.111 µs, compared with 0.315 and 0.330 µs for argmin.
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/guide/benchmarks/scalar/index.md)

> Each pair used the same number of evaluations and reached the same accuracy to the precision shown.
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/guide/benchmarks/scalar/index.md)

> After warm-up, it alternates solver order across 25 paired batches of 4,096 fresh solves per library.
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/README.md)

> These are comparisons of solver effectiveness, including implementation costs, rather than measurements of identical numerical work.
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/README.md)

> We compare the dense BFGS implementations in Basin and argmin on chained Rosenbrock.
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/guide/solvers/quasi-newton/bfgs/index.md)

> "compiler": "rustc 1.89.0 (29483883e 2025-08-04)"
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "dirty": true
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "cpu": "AMD Ryzen 7 8700G w/ Radeon 780M Graphics"
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "repetitions": 11
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "solver": "bfgs",       "problem": "rosenbrock",       "n": 100,       "library": "argmin",       "backend": "ndarray",
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "tNs": 8984892,           "subopt": 7.496325214095258e-9
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "tNs": 31804414,           "subopt": 1.2825406797751944e-9
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "tNs": 346052955,           "subopt": 8.566743846366769e-10
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "tNs": 2823595,           "subopt": 1.2046770140962076e-9
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "tNs": 1179594,           "subopt": 1.1202786446872135e-9
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

> "tNs": 1209395,           "subopt": 1.0989946133630248e-9
>
> — [github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c4…](https://github.com/jolars/basin/blob/eef0833c16d407fd10ceb51ee969c8f186d6c45b/web/src/lib/data/competitor-benchmarks.json)

</details>
