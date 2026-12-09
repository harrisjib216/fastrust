# rscopulas (Rust copula and vine-copula library with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust with PyO3 bindings` · `MIT` · 🟢 active

> A Rust copula library for Python that is 20-500x faster than R's VineCopula but only about 1.1-1.4x faster than pyvinecopulib at fitting vines.

| | |
|---|---|
| **Beats** | R's copula / VineCopula packages for the headline; pyvinecopulib 0.7.6 (C++ vinecopulib), the usual Python library, in a separate report |
| **Claimed result** | vs R: R-vine fit 0.75 ms vs 16.5 ms (22×), sample 2.5 ms vs 114.1 ms (46×), log_pdf 4.8 µs vs 2.47 ms (514×); README intro says ~100× / 3–4×. vs pyvinecopulib: fit 1.197 s vs 1.783 s (0.7x time), 1.119 s vs 1.259 s (0.9x) |
| **Workload** | Fit, sample and score mixed R-vine copulas; structure selection on simulated 5-d vines with 2,000 training points |
| **Metric** | mean iteration time (R harness); fit wall time (pyvinecopulib report) |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS 15.5 |
| **Toolchain** | Python 3.12.11, NumPy 2.4.4, rscopulas 0.6.1, pyvinecopulib 0.7.6 |
| **Measured** | 2026-11-18 |
| **Last commit** | 2026-11-19 |
| **Platforms** | CPython wheels and a Rust crate |
| **Install** | pip install rscopulas |
| **Links** | [repository](https://github.com/alexwox/rscopulas) · [documentation](https://pypi.org/project/rscopulas/) · [benchmark](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/docs/pyvinecopulib-comparison.md) |

## Verdict

The large multiples are against R. In the 0.6.1 harness on an Apple M3 Pro, the mixed R-vine fit is 0.75 ms vs 16.5 ms (22×), sample 46×, and log_pdf 4.8 µs vs 2.47 ms (514×). The README intro still says '~100×' and '3–4×' for the same workloads, so the page disagrees with itself. Against pyvinecopulib, the C++-backed Python library, the committed comparison shows rscopulas taking 0.7x-0.9x the fit time, about 1.1x-1.4x faster (derived from page data), with matching log-likelihoods on the Gaussian case. The R timings are one run and include R's interpreter overhead around VineCopula's routines.

**Why tier A:** Public cross-language harness and a committed pyvinecopulib report with platform, CPU, Python, NumPy and library versions; first-party.

## Use it when

- You move vine-copula work from R to Python
- You want the same copula core from both Rust and Python

## Skip it when

- You already use pyvinecopulib and need only speed (gains are small)

## How it is fast

Pair-copula densities, h-functions and vine traversal run in compiled Rust over NumPy arrays.

## What it costs

- Default selection criterion (AIC) differs from pyvinecopulib's BIC

## Problems with the evidence

- Headline ratios are against R
- README intro and performance table disagree
- R timings are one run

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Mixed R-vine **fit** | **22×** | **19×** | 0.75 ms / 0.86 ms / 16.5 ms | | Mixed R-vine **sample** | **46×** | **40×** | 2.5 ms / 2.9 ms / 114.1 ms | | Mixed R-vine **`log_pdf`** | **514×** | **426×** | 4.8 µs / 5.8 µs / 2.47 ms |
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/README.md)

> mean iteration time vs `VineCopula`/R is about **3–4× faster** for `fit` and `sample`, and about **100× faster** for `log_pdf`
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/README.md)

> Those multiples are from one run of release 0.6.1 on an Apple M3 Pro (2026-11-18).
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/README.md)

> | rscopulas (AIC) | 1.197 | 2608.9 | 2607.6 | 10 | 0.0232 (0.23) | 0.0548 | | pyvinecopulib (BIC) | 1.783 | 2608.9 | 2607.6 | 10 | 0.0232 (0.23) | 0.0493 |
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/docs/pyvinecopulib-comparison.md)

> Fit-time ratio rscopulas (AIC) / pyvinecopulib (BIC): **0.7x**.
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/docs/pyvinecopulib-comparison.md)

> | rscopulas (AIC) | 1.119 | 4385.4 | 4450.8 | 14 | 0.0287 (0.07) | 0.1045 | | pyvinecopulib (BIC) | 1.259 | 4378.7 | 4443.8 | 13 | 0.0212 (0.33) | 0.0835 |
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/docs/pyvinecopulib-comparison.md)

> Fit-time ratio rscopulas (AIC) / pyvinecopulib (BIC): **0.9x**.
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/docs/pyvinecopulib-comparison.md)

> | platform | macOS-15.5-arm64-arm-64bit | | cpu | Apple M3 Pro | | python | 3.12.11 | | numpy | 2.4.4 | | rscopulas | 0.6.1 | | pyvinecopulib | 0.7.6 |
>
> — [github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc…](https://github.com/alexwox/rscopulas/blob/983d39225b4525dda405c4c524749d6dc030f7ea/docs/pyvinecopulib-comparison.md)

</details>
