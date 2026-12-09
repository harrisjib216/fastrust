# fast_math (Rust number-theory helpers for Python, PyPI: fast-math-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Rust integer helpers for Python that win 5-24x on loop-heavy calls and lose to C builtins on single cheap operations.

| | |
|---|---|
| **Beats** | CPython operator/math builtins where they exist; hand-written Python loops otherwise |
| **Claimed result** | fibonacci(90) 0.066 vs 1.621 µs Python loop (24.45x); is_prime 1000 numbers 896 vs 4,938 µs (5.51x); primes_up_to(10**6) 2,208 vs 19,848 µs (8.99x); add 0.54x, gcd 0.86x, factorial 0.61x vs C builtins |
| **Workload** | Single calls of integer helpers (add, pow, gcd, factorial, fibonacci, primality, sieve) |
| **Metric** | µs per call (best of 7) |
| **Hardware** | Apple M-series (model unstated) |
| **OS** | macOS |
| **Toolchain** | CPython 3.14.6, release build via uv sync |
| **Last commit** | 2026-10-24 |
| **Platforms** | CPython abi3 wheels, plus free-threaded 3.14t |
| **Install** | pip install fast-math-rs |
| **Links** | [repository](https://github.com/troyan-dy/fast_math) · [documentation](https://pypi.org/project/fast-math-rs/) · [benchmark](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md) |

## Verdict

The README table and docs/benchmarks.md agree, and the committed table includes the losses: add(2, 3) runs at 0.54x of operator.add, gcd at 0.86x of math.gcd and factorial at 0.61x of math.factorial, because a PyO3 call costs about 20 ns more than a C builtin. The wins are in functions that loop inside one call: fibonacci(90) 24.45x over a Python loop, is_prime on 1000 numbers near 10**18 5.51x over a Python Miller-Rabin, and primes_up_to(10**6) 8.99x over a Python sieve. Each figure is the best of 7 rounds, single-threaded, and the script checks that both sides agree first. Those baselines are plain Python, not gmpy2, sympy or a NumPy sieve, which the project does not compare against.

**Why tier C:** First-party, with a runnable script and committed JSON. The CPU is only given as 'Apple M-series'.

## Use it when

- You need a sieve, primality test or similar loop on machine-sized integers from Python

## Skip it when

- You call one cheap operation per call (operator and math builtins are faster)
- You already use gmpy2, sympy or NumPy, which were not compared

## How it is fast

Runs whole loops (Fibonacci, Miller-Rabin in u128, a Vec<bool> sieve) inside one PyO3 call instead of Python bytecode.

## What it costs

- PyO3 call overhead of about 20 ns per call

## Problems with the evidence

- Baselines are hand-written Python, not optimized libraries
- CPU model unstated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Apple M-series, macOS, CPython 3.14.6, the release build of `uv sync`
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> | `add(2, 3)` | 0.048 | operator.add | 0.026 | 0.54x |
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> | `gcd(2**40, 6**15)` | 0.072 | math.gcd | 0.062 | 0.86x |
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> | `factorial(20)` | 0.051 | math.factorial | 0.031 | 0.61x |
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> | `fibonacci(90)` | 0.066 | Python loop | 1.621 | 24.45x |
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> | `is_prime, 1000 numbers ~10**18` | 896 | Python Miller-Rabin | 4,938 | 5.51x |
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> | `primes_up_to(10**6)` | 2,208 | Python sieve | 19,848 | 8.99x |
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> Each figure is the best of 7 rounds of about 0.2 s, one call
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> costs about 20 ns more than a call of a C builtin
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/docs/benchmarks.md)

> | `fibonacci(90)` | 66 ns | Python loop, 1.6 µs | 24x |
>
> — [github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf0…](https://github.com/troyan-dy/fast_math/blob/33f02c5516a42a4d26e73445ab7caf011dcfb166/README.md)

</details>
