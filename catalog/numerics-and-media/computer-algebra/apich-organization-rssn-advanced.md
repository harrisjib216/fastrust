# rssn-advanced (JIT evaluation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Symbolic expression engine with a Cranelift JIT; evaluates expressions 1.5-43x faster than NumPy by fusing them into one loop, unmeasured against numexpr or Numba.

| | |
|---|---|
| **Beats** | NumPy evaluating the same expression array by array, and SymPy lambdify with the NumPy backend |
| **Claimed result** | N = 1,000,000 rows, best of 5, ns per evaluation, JIT bulk / JIT batch / NumPy: x + y + 10.0 1.87 / 1.13 / 2.82 (1.5× / 2.5×); (x-y)^4 2.73 / 1.28 / 19.21 (7× / 15×); cubic surface 3.73 / 1.77 / 75.75 (20× / 43×); rational with CSE 2.53 / 1.27 / 15.91 (6× / 13×) |
| **Workload** | Evaluate four symbolic expressions of 2-3 variables over 1,000,000 rows of float64 inputs |
| **Metric** | ns per evaluated row (best of 5 runs) |
| **Hardware** | Dell Latitude 5400, Intel Core i7-8665U @ 1.90 GHz, 32 GiB RAM |
| **OS** | Fedora Linux 44, kernel 6.19 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-08-20 |
| **Platforms** | Targets supported by the Cranelift JIT; MSRV 1.93 |
| **Install** | cargo add rssn-advanced |
| **Links** | [repository](https://github.com/Apich-Organization/rssn-advanced) · [documentation](https://docs.rs/rssn-advanced) · [benchmark](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md) |

## Verdict

The speedup over NumPy is real but expected: NumPy allocates a temporary array for every operation, while the JIT fuses the whole expression into one loop. The gap is 1.5x/2.5x for x + y + 10 and grows to 20x/43x for a ten-term cubic, as the README explains. The fair baselines for fused evaluation (numexpr, Numba, or a compiled loop) are not measured. The numbers come from one laptop, and the authors call the project highly experimental and lacking review.

**Why tier C:** First-party, with hardware, OS and N stated and best-of-5 timing; benchmark code is in the repository but no Rust toolchain or flags are stated.

## Use it when

- Evaluating large symbolic expressions over many rows from Rust, where NumPy's temporaries dominate
- You need symbolic manipulation and fast numeric evaluation in one Rust library

## Skip it when

- You are in Python and can use numexpr or Numba, which also fuse expressions
- Simple expressions: the gain over NumPy is 1.5-2.5x
- You need a reviewed, stable library: the authors call it highly experimental

## How it is fast

Expressions live in a hash-consed DAG with common subexpressions shared, and are compiled with Cranelift into one loop that keeps every intermediate value in registers and reads each input column once. The batch path unrolls two rows for instruction-level parallelism. NumPy instead allocates a full temporary array per operation.

## What it costs

- JIT compilation cost per expression, not included in the per-row figures
- Early-stage project without extensive code review

## Problems with the evidence

- Single laptop run by the authors
- The batch path uses 2-row unrolling, not AVX-width vectors; Cranelift code is not as tight as LLVM's for simple expressions, per the README
- Fused-evaluation baselines (numexpr, Numba, a hand-written Rust loop) are absent

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Bulk evaluation of **N = 1,000,000 rows**, best of 5 runs.
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> **Test hardware:** Dell Latitude 5400 · Intel i7-8665U @ 1.90 GHz · 32 GiB RAM · Fedora Linux 44, kernel 6.19
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> **Baseline:** hand-optimised `NumPy` (BLAS-linked, SIMD-enabled C backend).
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> x + y + 10.0 (trivial baseline) 1.87 ns 1.13 ns 2.82 ns 1.5× / 2.5×
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> (x-y)^4 (degree-4 polynomial) 2.73 ns 1.28 ns 19.21 ns 7× / 15×
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> cubic surface (10 terms, 3 vars) 3.73 ns 1.77 ns 75.75 ns 20× / 43×
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> rational w/ CSE (repeated subexpression) 2.53 ns 1.27 ns 15.91 ns 6× / 13×
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> `NumPy` allocates one `float64[N]` scratch array per arithmetic operation.
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> - Numbers from a single laptop; your mileage will vary.
>
> — [github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4…](https://github.com/Apich-Organization/rssn-advanced/blob/f44853007c20dc84c4325126c211c2df9ecbb04a/README.md)

> This project is highly experimental and is eager for external reviews.
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

> N = 1,000,000 rows per expression | 5 repeats, best time reported
>
> — [users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1…](https://users.rust-lang.org/t/releasing-dtact-v0-2-2-and-rssn-advanced-v0-1-0/140278)

</details>
