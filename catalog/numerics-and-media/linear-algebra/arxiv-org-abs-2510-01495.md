# Rust kernels for the Python Tensor Toolbox (pyttb), Sandia study, against Python loops, Numba and pyttb's NumPy code

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Linear algebra](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · No open-source license · `Rust (Python extension via PyO3 and maturin)` · ⚪ unknown

> Study of Rust extension kernels for pyttb: 100x+ over pure-Python loops but level with Numba, and about 10x over pyttb's NumPy sparse tensor-times-vector, figures only.

| | |
|---|---|
| **Beats** | Single-loop pure-Python implementations of the dot product and dense matrix-vector product, the same loops compiled with Numba, and pyttb 1.8.2's NumPy implementation of sparse tensor-times-vector |
| **Claimed result** | Rust from Python vs Python: "greater than 2 orders of magnitude" for dot product and dense matrix-vector product, "approximately 1 order of magnitude" for sparse tensor times vector against pyttb; vs Numba: negligible differences at larger vector sizes. First-call overhead, dot product of 10^3 elements: Rust from Python 1.44 × 10^-4 s vs Numba 3.17 × 10^-1 s |
| **Workload** | Vector dot product (10^3 to 10^8 elements), dense matrix-vector product, and sparse third-order tensor times vector (1% density, dimensions 100 to 1200), called from Python |
| **Metric** | Average runtime over 30 trials per size, plus estimated first-call overhead |
| **Hardware** | AMD EPYC 9345P (1.8 GHz), 768 GB RAM |
| **OS** | Red Hat Enterprise Linux 9.5 |
| **Toolchain** | Rust 1.81, PyO3 0.25.0, ndarray 0.16.1, rust-numpy 0.25.0; Python 3.12, NumPy 2.2.6, Numba 0.61.2, pyttb 1.8.2, maturin 1.9.4 |
| **Measured** | 2025-10 |
| **Platforms** | Linux (as tested) |
| **Install** | Not released; pyttb itself is pip install pyttb |
| **Links** | [documentation](https://arxiv.org/abs/2510.01495) · [benchmark](https://arxiv.org/html/2510.01495v1) |

## Verdict

The "greater than 2 orders of magnitude" gains are against interpreted Python for-loops, which no NumPy user would write; against the same loops under Numba the paper reports negligible differences at larger sizes, so the lasting advantage is first-call overhead (about 1.44e-4 s vs 0.317 s for Numba's compile). The one comparison against real library code, pyttb's NumPy sparse tensor-times-vector, shows about one order of magnitude, read off a figure, with the authors unsure how much comes from memory layout, compiler optimization or FFI.

**Why tier D:** Academic paper from a national-lab collaboration that states hardware and every package and crate version, but the runtimes appear only in plots (the text gives orders of magnitude), and the Rust and benchmark code are not published.

## Use it when

- As evidence that a Rust extension can replace hot NumPy-based loops in a tensor library with about a 10x gain on sparse kernels
- You choose between Numba and a PyO3 extension and care about first-call latency

## Skip it when

- As an estimate of Rust vs NumPy for vectorized dense work: the dense baselines were pure-Python loops
- You need the code: it is not published

## How it is fast

The kernels are compiled Rust loops over ndarray views of NumPy arrays passed through rust-numpy, so there is no per-element interpreter work and no JIT compilation on first call; the sparse kernel iterates nonzeros directly instead of through pyttb's NumPy index arithmetic.

## What it costs

- A compiled extension module per platform instead of Numba's on-the-fly JIT

## Problems with the evidence

- Runtimes only in plots; the text gives orders of magnitude
- Pure-Python loop baselines for the two simple kernels
- The authors do not isolate why the sparse kernel is faster

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Demonstration of runtime performance improvements greater than 2 orders of magnitude using Rust from Python over Python for two simple tensor kernels: vector dot product and dense matrix-vector product; and • Demonstration of runtime performance improvements by approximately 1 order of magnitude using Rust from Python over Python for a more advanced tensor kernel: sparse tensor times vector produc…
>
> — [arxiv.org/html/2510.01495v1](https://arxiv.org/html/2510.01495v1)

> We implement Equation 1 using a single loop over the two vectors in Python, Rust, and using Rust from Python.
>
> — [arxiv.org/html/2510.01495v1](https://arxiv.org/html/2510.01495v1)

> At larger vector sizes, the plot illustrates negligible differences between the average runtime performance between using Rust from Python, Rust, and using Numba .
>
> — [arxiv.org/html/2510.01495v1](https://arxiv.org/html/2510.01495v1)

> Table 1: Estimated overhead costs (in seconds) for using Rust from Python and using the Numba Python JIT compiler for the vector dot product. Size of Vector Rust from Python Numba 10 3 10^{3} 1.44 × 10 − 4 1.44\times 10^{-4} 3.17 × 10 − 1 3.17\times 10^{-1}
>
> — [arxiv.org/html/2510.01495v1](https://arxiv.org/html/2510.01495v1)

> The results shown in Figure 4 demonstrate an improved runtime performance of approximately 1 order of magnitude when using Rust from Python over using the Python implementation in pyttb .
>
> — [arxiv.org/html/2510.01495v1](https://arxiv.org/html/2510.01495v1)

> All numerical experiments were performed on a system with an AMD 1.8 GHz EPYC 9345P processor and 768GB RAM, running Red Hat Enterprise Linux Release (RHEL) 9.5 and the following versions of Python, Rust, and their respective packages and crates: • Python 3.12 and the following packages: pyttb 1.8.2, NumPy 2.2.6, Maturin 1.9.4, Numba 0.61.2; and • Rust 1.81 and the following crates: PyO3 0.25.0, N…
>
> — [arxiv.org/html/2510.01495v1](https://arxiv.org/html/2510.01495v1)

</details>
