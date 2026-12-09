# diffsol (ODE and DAE solvers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Differential equations](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust ODE/DAE solver library with BDF and SDIRK methods; roughly SUNDIALS-speed on small stiff problems, faster on large heat2d grids, up to 2 times slower on others.

| | |
|---|---|
| **Beats** | SUNDIALS 7.7.0 (the LLNL C suite: CVODE and IDA BDF solvers with dense, KLU sparse or banded linear solvers), running its own example problems; also Diffrax (JAX) and CasADi from Python |
| **Claimed result** | diffsol BDF time relative to SUNDIALS (lower is faster): robertson about 0.9; heat2d about 1.5 for small grids improving to about 0.6 for large ones; foodweb roughly 2 times slower (1.6 with the DiffSl JIT); robertson_ode 1.5 - 1.9 times slower. Against Python libraries at ngroups = 1, CasADi and Diffrax were between approximately 4 and 38 times slower than diffsol; at ngroups = 5000 and 10,000 with tight tolerance diffsol took approximately 1.1 times as long as CasADi. |
| **Workload** | SUNDIALS example problems ported to diffsol: robertson (3-equation stiff DAE), robertson_ode (the Robertson system duplicated n^2 times), heat2d (2-D heat DAE on an n x n grid) and foodweb (predator-prey diffusion, 2n^2 equations); full setup plus solve, serial. Python comparison: robertson_ode with ngroups 1 to 10,000 at rtol = atol = 1e-4 and 1e-8 |
| **Metric** | solve time relative to SUNDIALS (or to diffsol for the Python comparison) |
| **Hardware** | Dell PowerEdge R7525, dual AMD EPYC 7343 (16 cores each, 3.2 GHz), 128 GB RAM |
| **Toolchain** | diffsol v0.13.0 for the SUNDIALS results; rustc version not stated; RAYON_NUM_THREADS=1 and OMP_NUM_THREADS=1 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; the DiffSL JIT needs LLVM 15-21 or Cranelift; Python bindings (pydiffsol) |
| **Install** | cargo add diffsol |
| **Links** | [repository](https://github.com/martinjrobins/diffsol) · [documentation](https://docs.rs/diffsol) · [benchmark](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md) |

## Verdict

Against SUNDIALS, diffsol's BDF solver was about level on the small Robertson DAE (0.9 of SUNDIALS' time) and faster only on large heat2d grids (about 0.6), but about 2 times slower on foodweb and 1.5 to 1.9 times slower on the Robertson ODE; its SDIRK solvers were slower on every problem. It beat Diffrax everywhere and CasADi up to medium sizes in a 2024 Python comparison. A capable pure-Rust solver, not a faster replacement for SUNDIALS.

**Why tier C:** First-party. The benchmark code is in the repository and the server is named, but the rustc version is not stated and the per-size results are published only as relative-time charts, with prose giving approximate ratios.

## Use it when

- You want a stiff ODE/DAE solver in Rust without linking the SUNDIALS C library, and are content with SUNDIALS-like speed
- You call an ODE solver from Python on small or medium stiff systems, where diffsol beat Diffrax and CasADi

## Skip it when

- You need the fastest solve on banded or large sparse problems like foodweb or robertson_ode, where SUNDIALS was faster
- Your problem suits SUNDIALS' banded solver; diffsol has none and falls back to sparse LU

## How it is fast

Implements the same variable-order BDF method as SUNDIALS on nalgebra or faer matrices and LU solvers, and can JIT-compile right-hand sides written in its DiffSL language with LLVM, removing per-call overhead when driven from Python; on small problems dense matrices avoid sparse-solver overhead.

## What it costs

- No banded linear solver
- The DiffSL JIT needs a matching LLVM install, or the slower Cranelift backend

## Problems with the evidence

- The SUNDIALS results were generated with diffsol v0.13.0; the library is now at 0.20 and the current benchmark code solves robertson_ode differently
- The SUNDIALS foodweb example uses finite-difference Jacobians and banded matrices while diffsol uses the user Jacobian and sparse LU, so implementations differ
- The Python comparison dates from December 2024, used a different method for Diffrax (Kvaerno5) and let CasADi and Diffrax use multiple threads by default
- Per-size numbers are only in log-scale charts; the prose ratios are approximate

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> We have also made some minor edits to compile and link these examples to the v7.7.0 version of Sundials, which is the version used for all the benchmarks presented below.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> These results were generated using diffsol v0.13.0, and were run on a Dell PowerEdge R7525 2U rack server, with dual AMD EPYC 7343 3.2Ghz 16C CPU and 128GB Memory.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> For the small, dense, stiff `robertson` problem the diffsol implementation is very close and only slightly faster than Sundials (about 0.9).
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> For the sparse `heat2d` problem the diffsol implementation is slower than Sundials for smaller problems (about 1.5) but the performance improves significantly for larger problems until it is at about 0.6.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> For the `foodweb` problem the diffsol implementation is roughly 2 times slower than Sundials. It is interesting that when the problem is implemented in the DiffSl language (see benchmark below) the slowdown reduces slightly to 1.6,
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> The diffsol implementation of the `robertson_ode` problem ranges between 1.5 - 1.9 times slower than Sundials over the problem range
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> The `esdirk34` solver is similar, still slower than sundials but improved over the `tr_bdf2` solver.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> All rayon and openmp parallelism was turned off by setting `RAYON_NUM_THREADS=1` and `OMP_NUM_THREADS=1` in the environment variables.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> diffsol does not have a banded linear solver, so we use the faer sparse matrix and LU solver.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/sundials.md)

> At `ngroups` = 1, Casadi and Diffrax are between approximately 4 and 38 times slower than diffsol.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/python.md)

> At `ngroups` = 5000 and 10,000 with the tight tolerance (1e-8), Casadi is faster than diffsol (diffsol takes approximately 1.1 times as long as Casadi).
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/python.md)

> - Each library was allowed to use multiple threads according to their default settings.
>
> — [github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19…](https://github.com/martinjrobins/diffsol/blob/b93af0fe426875bfc2929188b8d19196a9aaf0fa/book/src/benchmarks/python.md)

</details>
