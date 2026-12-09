# faster-fishers (Fisher's exact test for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 extension for Python)` · `MIT` · 🟢 active

> Rust/PyO3 Fisher's exact test that took 60.5 ms for 10,000 2x2 tables against 1,885 ms for SciPy's fisher_exact called in a Python loop.

| | |
|---|---|
| **Beats** | SciPy's scipy.stats.fisher_exact, called once per 2x2 table through np.vectorize |
| **Claimed result** | pytest-benchmark over the random batch of contingency tables, one-sided "greater": faster_fishers mean 60.5012 ms (min 59.8543) vs scipy mean 1,885.3549 ms (min 1,859.7465), shown as 31.16x on the mean; README: "about 30x faster" on many inputs and "about 10x faster" on one input |
| **Workload** | p-values (and odds ratios) for 10,000 random 2x2 contingency tables with cell counts below 1000, alternative="greater" |
| **Metric** | time (ms per call over the batch, pytest-benchmark) |
| **Toolchain** | RUSTFLAGS='-C target-cpu=native' maturin develop --release; pytest-benchmark |
| **Measured** | 2022-11 |
| **Last commit** | 2026-04-10 |
| **Platforms** | Python via maturin wheels, or as a Rust crate |
| **Install** | pip install faster-fishers (or cargo add faster-fishers) |
| **Links** | [repository](https://github.com/Maxyme/faster_fishers) · [documentation](https://github.com/Maxyme/faster_fishers/) · [benchmark](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/README.md) |

## Verdict

The 31x is real for the benchmark as written, but it compares a Rust batch function that can spread tables across cores with rayon against a single-threaded Python loop that calls scipy.stats.fisher_exact once per table through np.vectorize, so it mostly measures per-call Python overhead and parallelism rather than the test itself. The 10x single-input figure has no published numbers, and the table dates from November 2022.

**Why tier C:** First-party pytest-benchmark output with the benchmark code public; no CPU, OS, Python, SciPy or rustc version is stated, and the README asks for target-cpu=native builds.

## Use it when

- You need one-sided or two-sided Fisher p-values for many 2x2 tables at once (for example genomics or A/B screens)

## Skip it when

- You test a handful of tables, where SciPy is fast enough and better maintained
- You can use a vectorized formulation, such as scipy.stats.hypergeom.sf over arrays for one-sided tests, which removes the per-table Python loop that the benchmark penalizes

## How it is fast

The whole batch of tables crosses into Rust once as NumPy arrays and is computed with hypergeometric probabilities from statrs, iterating with rayon; SciPy is invoked once per table from Python, paying interpreter and argument-conversion overhead each time.

## What it costs

- A compiled extension to build or install instead of a SciPy call
- 2x2 tables only

## Problems with the evidence

- The SciPy baseline is a per-table Python loop via np.vectorize, not a vectorized alternative
- The Rust side uses rayon (par_iter), so part of the gap is multi-core against single-core
- No numbers are published for the "about 10x" single-input claim
- No hardware or software versions stated; the table was last updated in November 2022

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks show that this version is about 30x faster than scipy's version when running on a large range of inputs and about 10x faster when running on 1 input:
>
> — [github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f…](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/README.md)

> test_benchmark_faster_fischer        59.8543 (1.0)         61.0522 (1.0)         60.5012 (1.0)
>
> — [github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f…](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/README.md)

> test_benchmark_scipy              1,859.7465 (31.07)    1,935.8237 (31.71)    1,885.3549 (31.16)
>
> — [github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f…](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/README.md)

> RUSTFLAGS='-C target-cpu=native' maturin develop --release
>
> — [github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f…](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/README.md)

> values = np.random.randint(1000, size=(10_000, 4), dtype=np.uint64)
>
> — [github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f…](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/tests/test_exact.py)

> function = np.vectorize(scipy_p_values)
>
> — [github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f…](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/tests/test_exact.py)

> .into_par_iter()
>
> — [github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f…](https://github.com/Maxyme/faster_fishers/blob/9a24205d9e172483928103d4fcc3f87f271ae353/src/lib.rs)

</details>
