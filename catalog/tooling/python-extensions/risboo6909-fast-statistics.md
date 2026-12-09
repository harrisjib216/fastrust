# fast-statistics (Rust version of Python's statistics module)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust (rust-cpython/PyO3)` · `MIT` · 🔴 abandoned

> 2018 Rust rewrite of Python's statistics functions using f64 math; much faster stdev/harmonic_mean, slower mode, unmaintained.

| | |
|---|---|
| **Beats** | Python's built-in statistics module (Python 3.6) |
| **Claimed result** | stdev 38.9 msec vs 3.3 sec; harmonic_mean 40.3 msec vs 1.18 sec; median (heterogeneous) 49.7 msec vs 636 msec; median (homogeneous) 58.6 msec vs 137 msec; mode_int 151 msec vs 134 msec for statistics.mode (slower); README: almost 10 times faster |
| **Workload** | Statistics over a 1,000,000-element Python list |
| **Metric** | timeit best of 3, msec per loop |
| **Hardware** | Intel Core i7-4600U @ 2.10GHz |
| **Toolchain** | Python 3.6 |
| **Measured** | 2018 |
| **Last commit** | 2018-11-02 |
| **Platforms** | PyPI 0.2.0 (2018), Linux |
| **Install** | pip install fast-statistics |
| **Links** | [repository](https://github.com/risboo6909/fast-statistics) · [documentation](https://pypi.org/project/fast-statistics/) · [benchmark](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/tests/benchmarks.sh) |

## Verdict

The 2018 numbers hold up for the functions where the standard library does exact arithmetic: stdev 38.9 msec vs 3.3 sec and harmonic_mean 40.3 msec vs 1.18 sec on a million floats. Medians are 2-13x faster, and mode is slower (151 msec vs 134 msec). But the speed partly comes from dropping the standard library's exact Fraction-based summation in favour of plain f64, and the README says so. The baseline is Python 3.6, the package's only release dates from 2018, and the build pulls PyO3 from git master. The README's "almost 10 times" fits only some functions.

**Why tier C:** First-party timeit results with the CPU named and a public script, but no Python or Rust versions beyond the 3.6 build path; numbers are from 2018.

## Use it when

- Never for new code: use NumPy or a maintained library instead

## Skip it when

- You need exact results on big ints, Decimals or Fractions
- You need a maintained package for modern Python

## How it is fast

Converts the list to native i64/f64 once and computes in compiled loops (with quickselect and a parallel sort for medians), skipping the standard library's exact Fraction arithmetic.

## What it costs

- f64 summation loses the standard library's exactness on mixed-magnitude data

## Problems with the evidence

- Baseline is Python 3.6's statistics module
- No releases since 2018; depends on PyO3 from git

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> fast_stat.stdev 10 loops, best of 3: 38.9 msec per loop statistics.stdev 10 loops, best of 3: 3.3 sec per loop
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> fast_stat.harmonic_mean 10 loops, best of 3: 40.3 msec per loop statistics.harmonic_mean 10 loops, best of 3: 1.18 sec per loop
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> fast_stat.median 10 loops, best of 3: 49.7 msec per loop statistics.median 10 loops, best of 3: 636 msec per loop
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> fast_stat.median 10 loops, best of 3: 58.6 msec per loop statistics.median 10 loops, best of 3: 137 msec per loop
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> fast_stat.mode_int 10 loops, best of 3: 151 msec per loop
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> statistics.mode 10 loops, best of 3: 134 msec per loop
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> Intel(R) Core(TM) i7-4600U CPU @ 2.10GHz
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> works almost 10 times faster.
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> I didn't implement such a behaviour in the first version of fast-statistics
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/README.md)

> PYTHONPATH=../build/lib.linux-x86_64-3.6/
>
> — [github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318…](https://github.com/risboo6909/fast-statistics/blob/e9c014f3832f5045f9c75318c621b3efcfde258e/tests/benchmarks.sh)

</details>
