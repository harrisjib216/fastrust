# Optimization Engine (OpEn, embedded nonconvex optimization solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust solver, with a Python (opengen) and MATLAB code generator` · `MIT OR Apache-2.0` · 🟢 active

> Rust PANOC-based solver for embedded nonconvex optimization; 1.4 ms vs IPOPT's 8.2 ms on one small example in its 2020 paper, without hardware or matched accuracy.

| | |
|---|---|
| **Beats** | IPOPT (interior-point, C++) and SciPy's SLSQP, given the same auto-generated cost and gradient code |
| **Claimed result** | Small nonconvex test problem: OpEn 1.4 ms (augmented Lagrangian) or 3.5 ms (penalty) vs IPOPT 8.2 ms and SLSQP 15.3 ms; NMPC obstacle-avoidance example faster than both per the paper's figure |
| **Workload** | A 5-variable parametric nonconvex problem with a norm-ball constraint and nonlinear constraints solved for one parameter value; nonlinear MPC of an autonomous ground vehicle avoiding obstacles (closed-loop per-step solve times). |
| **Metric** | time (solve time per problem) |
| **Measured** | 2020-03 |
| **Last commit** | 2026-03-31 |
| **Platforms** | Any Rust target including ARM Cortex-A; C/C++ bindings, TCP server |
| **Install** | cargo add optimization_engine, or pip install opengen to generate solvers |
| **Links** | [repository](https://github.com/alphaville/optimization-engine) · [documentation](https://alphaville.github.io/optimization-engine/) · [benchmark](https://arxiv.org/html/2003.00292v1) |

## Verdict

The 2020 paper backs its speed claim with one worked example in text and one plotted MPC run. On a 5-variable nonconvex test problem, OpEn's augmented-Lagrangian formulation solved in 1.4 ms (3.5 ms with the penalty formulation) where IPOPT took 8.2 ms and SLSQP 15.3 ms, and in the obstacle-avoidance MPC example the per-step times are only shown in a figure. No hardware, versions or solver tolerances for IPOPT are given, and first-order PANOC solvers like OpEn reach lower accuracy than interior-point methods, so the times are not at matched solution quality. The direction is plausible for small embedded problems, but the evidence is thin and six years old.

**Why tier D:** First-party, a single text example plus a chart, with no hardware, software versions or baseline settings stated.

## Use it when

- Embedded nonlinear MPC or estimation with small problems and tight real-time budgets
- You want generated, allocation-free solver code callable from Rust, C or ROS

## Skip it when

- You need high-accuracy solutions or large sparse problems, where interior-point solvers like IPOPT are more robust
- Convex QPs, where OSQP or Clarabel are the better fit

## How it is fast

PANOC uses only gradient evaluations and projections with quasi-Newton (L-BFGS) directions, wrapped in penalty and augmented-Lagrangian outer loops, so each iteration is a few vector operations with no linear system solves or QP subproblems, and the generated code allocates nothing at run time.

## What it costs

- First-order methods converge slowly on ill-conditioned problems
- Constraints must admit cheap projections or be handled by penalty/ALM outer loops

## Problems with the evidence

- First-party, 2020 numbers from a single example and a chart
- No hardware or IPOPT/SciPy settings stated; accuracy is not matched across solvers

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> The formulation based on the augmented Lagrangian method ran in 1.4
>
> — [arxiv.org/html/2003.00292v1](https://arxiv.org/html/2003.00292v1)

> the formulation with the penalty method led to 7 outer iterations, 647 inner iterations in total and executed in 3.5
>
> — [arxiv.org/html/2003.00292v1](https://arxiv.org/html/2003.00292v1)

> IPOPT solves the same problem in 8.2
>
> — [arxiv.org/html/2003.00292v1](https://arxiv.org/html/2003.00292v1)

> scipy ’s SQP solver, SLSQP, which is based on ( Kraft, 1988 ) , in 15.3
>
> — [arxiv.org/html/2003.00292v1](https://arxiv.org/html/2003.00292v1)

> OpEn outperforms significantly the interior point solver IPOPT and the SQP solver of Python’s package scipy , SLSQP, as illustrated in Figure 4 . All software make use of the same auto-generated code to evaluate the cost function
>
> — [arxiv.org/html/2003.00292v1](https://arxiv.org/html/2003.00292v1)

> Optimization Engine (OpEn) is a solver for Fast & Accurate Embedded Optimization for next-generation Robotics and Autonomous Systems.
>
> — [github.com/alphaville/optimization-engine/blob/e243d0992ba0b0912871…](https://github.com/alphaville/optimization-engine/blob/e243d0992ba0b091287199ed8b4d3bc9a63fcf35/README.md)

</details>
