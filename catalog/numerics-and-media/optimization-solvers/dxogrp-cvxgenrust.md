# cvxgenrust (CVXPY-to-Rust custom solver generator using Clarabel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Python code generator emitting Rust crates (Clarabel) with optional PyO3 wrappers` · `Apache-2.0` · 🟢 active

> Generates Rust solver crates from parameterized CVXPY problems; median 2.7x (Python) to 6.3x (Rust) faster than direct CVXPY solves, on par with CVXPYgen's C code.

| | |
|---|---|
| **Beats** | Solving each problem instance directly through CVXPY (parse, canonicalize, then call Clarabel); also CVXPYgen's generated C solvers and their Python wrappers |
| **Claimed result** | Median speedup over direct CVXPY solves across 60 problem-size cases: 2.66x via the Python wrapper, 6.27x via direct Rust calls; close to CVXPYgen on its 40 supported cases |
| **Workload** | Twelve parameterized problem families (nonnegative least squares, box-constrained QP, simplex SOCP, parametric QP, trace-constrained SDP, logistic regression and others), five sizes each, three warm-up solves and 1000 timed samples per case. |
| **Metric** | time (median solve time per instance) |
| **Hardware** | AMD Ryzen 9 7950X |
| **OS** | Linux |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-13 |
| **Platforms** | Python 3.12+; generated crates build with stable Rust wherever Clarabel does |
| **Install** | pip install cvxgenrust (generated projects need a Rust toolchain) |
| **Links** | [repository](https://github.com/dxogrp/cvxgenrust) · [documentation](https://pypi.org/project/cvxgenrust/) · [benchmark](https://arxiv.org/html/2609.13875v1) |

## Verdict

Over 60 problem-size cases in twelve problem families (1000 timed samples each, all using Clarabel with the same tolerances), the generated solver had a median speedup of 2.66x over direct CVXPY solves through its Python wrapper and 6.27x when called from Rust. The gain comes from doing CVXPY's parsing and canonicalization once at code-generation time, not from Rust itself: on the 40 cases CVXPYgen supports, cvxgenrust is only close to CVXPYgen's C and Python interfaces. Its advantage over CVXPYgen is coverage (SDPs, exponential cones, parametric quadratic forms), not speed.

**Why tier C:** First-party (the tool's authors). The CPU and the benchmark repository are given, but CVXPY, Clarabel, CVXPYgen and Rust versions are not, and results are presented as a chart of medians.

## Use it when

- You solve the same CVXPY problem family repeatedly with new parameter values (MPC, embedded or online optimization)
- You need code generation for SDPs or exponential-cone problems, which CVXPYgen does not support

## Skip it when

- One-off solves, where CVXPY's overhead is paid once anyway
- Problem classes CVXPYgen already covers and you want C output: performance is comparable

## How it is fast

Canonicalization is done once: the generator extracts the affine maps from problem parameters to Clarabel's cone-program data, so each solve only updates numbers and calls Clarabel natively, skipping CVXPY's per-solve parsing and reduction chain.

## What it costs

- Problems must be DPP-compliant CVXPY problems with named parameters
- Adds a Rust build step per problem family

## Problems with the evidence

- First-party benchmark; chart of medians with no versions
- The speedup measures avoided CVXPY overhead, so it shrinks as solve time grows relative to canonicalization

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Figure 2 shows that both generated cvxgenrust interfaces reduce runtime relative to direct CVXPY solves, with median speedups of 2.66 × 2.66\times through Python and 6.27 × 6.27\times through direct Rust calls over the 60 problem-size cases. This improvement comes from avoiding repeated CVXPY parsing and canonicalization after code generation. On the 40 problem-size cases supported by CVXPYgen, th…
>
> — [arxiv.org/html/2609.13875v1](https://arxiv.org/html/2609.13875v1)

> Each case used three warm-up solves and 1000 timed samples; all methods used Clarabel with the same tolerances where applicable. Experiments ran on Linux with an AMD Ryzen 9 7950X CPU.
>
> — [arxiv.org/html/2609.13875v1](https://arxiv.org/html/2609.13875v1)

> Note that CVXPYgen is not available for the parametric quadratic-form, SDP, and logistic-regression examples in this benchmark suite.
>
> — [arxiv.org/html/2609.13875v1](https://arxiv.org/html/2609.13875v1)

> `cvxgenrust` takes a parameterized [CVXPY](https://www.cvxpy.org/) optimization problem and generates a Rust solver crate tailored to that problem family.
>
> — [github.com/dxogrp/cvxgenrust/blob/aace3ec55705f52f0dae3fa619b29a5e8…](https://github.com/dxogrp/cvxgenrust/blob/aace3ec55705f52f0dae3fa619b29a5e8e22cc98/README.md)

</details>
