# square-rulerpack (SIQS integer factoring with a Rust engine for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer algebra](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 extension) with a pure-Python/numba port` · `MIT` · 🟢 active

> Self-initialising quadratic sieve with a Rust engine for Python; factors 60-digit semiprimes in under a second where sympy.factorint takes minutes.

| | |
|---|---|
| **Beats** | sympy.factorint (Pollard rho, p-1 and ECM) |
| **Claimed result** | 60-digit semiprime: 0.80 s (Rust extension) vs 14.8 s (Python port) vs 116.6 s (sympy.factorint); 50-digit: 0.06 s vs 0.33 s vs 8.8 s; 40-digit: 0.01 s vs 0.27 s vs 7.8 s; about 146x over sympy at 60 digits (derived from page data) |
| **Workload** | Factoring random balanced semiprimes of 40-80 digits |
| **Metric** | Wall time per factorization |
| **Hardware** | Intel Core i9-11900H (8 cores), 8 threads |
| **Last commit** | 2026-11-14 |
| **Platforms** | PyPI (Linux, macOS, Windows wheels for the native extra) |
| **Install** | pip install 'square-rulerpack[native]' |
| **Links** | [repository](https://github.com/oppressionslayer/square-rulerpack) · [documentation](https://pypi.org/project/square-rulerpack/) · [benchmark](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md) |

## Verdict

The README's table does show the Rust extension factoring a 60-digit balanced semiprime in 0.80 s against 116.6 s for sympy.factorint (about 146x, derived) on an i9-11900H. But most of that gap is the algorithm, not Rust: sympy.factorint has no quadratic sieve, and the author's own pure-Python port of the same SIQS already takes 14.8 s. Rust over that Python port is 18x at 60 digits. The project has no comparison with the dedicated factoring tools (YAFU, msieve, PARI/GP) whose parameter tables it reuses. The README is also inconsistent about whether its timings used one worker or 8 threads.

**Why tier C:** First-party timings with the CPU, thread count and exact inputs, and the code is public, but no compiler, Python or sympy versions are given and each number is a single run.

## Use it when

- You need to factor 40-100 digit balanced semiprimes from Python, e.g. as a sympy factor_cache hook

## Skip it when

- You can call YAFU, msieve or PARI/GP directly: no comparison with them is published
- Numbers have a small factor: sympy's ECM handles those fine

## How it is fast

Uses a quadratic sieve with double large primes and block Lanczos, which scales with the size of n rather than of the smallest factor, and runs the sieve in Rayon-parallel Rust.

## What it costs

- Native wheels needed for the fast path; the pure-Python fallback is 30-60x slower per polynomial

## Problems with the evidence

- The gain over sympy is mostly algorithmic (no QS in sympy.factorint)
- The linked square-rulerpack-rs repository contains only a LICENSE file
- README says both 8 threads and workers=1 for the same table

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | 60-digit semiprime, two random 30-digit primes | 0.80 s | 14.8 s | 116.6 s |
>
> — [github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7c…](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md)

> | 50-digit semiprime, two random 25-digit primes | 0.06 s | 0.33 s | 8.8 s |
>
> — [github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7c…](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md)

> | 40-digit semiprime, two random 20-digit primes | 0.01 s | 0.27 s | 7.8 s |
>
> — [github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7c…](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md)

> Measured on an i9-11900H (8 cores), 8 threads, quiet machine:
>
> — [github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7c…](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md)

> `sympy.factorint` has Pollard rho, p−1 and ECM but no quadratic sieve
>
> — [github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7c…](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md)

> using the workers=1 acheive theabove results
>
> — [github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7c…](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md)

> Python is roughly 30–60× slower than the Rust engine per polynomial.
>
> — [github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7c…](https://github.com/oppressionslayer/square-rulerpack/blob/e6a8f14e67768cc7ccca97a4e486bb38371cdee5/README.md)

> where sympy's own `qs` had not finished after 15 minutes on the same machine.
>
> — [github.com/oppressionslayer/square-rulerpack-py/blob/c75965ff8b63c9…](https://github.com/oppressionslayer/square-rulerpack-py/blob/c75965ff8b63c993edc181f65dd61191d37ba743/README.md)

</details>
