# OpenAlgo Python library (indicators moved from Numba to a Rust core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, abi3) inside a Python trading library` · `MIT` · 🟢 active

> OpenAlgo's indicators rewritten in Rust; the 50-2,500x speedups are against the old Numba kernels run without the JIT, so they overstate the gain.

| | |
|---|---|
| **Beats** | OpenAlgo's previous Numba indicator kernels, run interpreted (Numba not installed) |
| **Claimed result** | 924,782 bars, Rust vs interpreted old kernels: sma(20) 3.64 vs 193.5 ms (53.1x); beta(60) 8.29 vs 21104.0 ms (2545.6x); obv 4.78 vs 279.6 ms (58.5x). 100k bars: bbands(20) 0.939 vs 0.980 ms (1.0x) |
| **Workload** | Computing technical indicators over NIFTY 50 1-minute bars and synthetic series |
| **Metric** | Milliseconds per indicator call (best of 3 for Rust, single run for the old kernels) |
| **Last commit** | 2026-11-24 |
| **Platforms** | abi3 wheels for CPython 3.12-3.14 |
| **Install** | pip install openalgo |
| **Links** | [repository](https://github.com/marketcalls/openalgo-python-library) · [documentation](https://pypi.org/project/openalgo/) · [benchmark](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md) |

## Verdict

The 34x-2,545x speedups on 924,782 NIFTY 1-minute bars compare the Rust kernels with the old Numba kernels executed as plain interpreted Python, because Numba would not import on the Python 3.14 / NumPy 2.x environment. The benchmark page itself says real Numba would be faster and the true speedups smaller, so these are upper bounds against a baseline nobody ran in production. Where the old code was already vectorised NumPy, the gap vanishes (bbands 1.0x in the speed table). The migration's real gains are packaging (no numba/llvmlite, Python 3.12-3.14 wheels), not a measured speedup over the JIT. One kernel also disagrees with the old output (correlation max|d| 1.0).

**Why tier C:** First-party with scripts in the repository; old timings are single runs and no hardware is given for the indicator tables.

## Use it when

- You use OpenAlgo and need Python 3.13/3.14 or want to drop numba/llvmlite

## Skip it when

- Comparing against a working Numba setup: no JIT-to-Rust numbers are published

## How it is fast

Each indicator is an O(n) loop compiled into the wheel, so no JIT warm-up or Numba dependency is needed; versus interpreted Python the gap is the usual loop-in-Python cost.

## What it costs

- Indicators are now a compiled dependency rather than editable Python

## Problems with the evidence

- Baseline is the Numba code run interpreted
- correlation(20) differs from the old output by up to 1.0

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> original kernels run INTERPRETED. numba does not import on this Python 3.14 / numpy 2.x env (the reason for the migration), so this is a conservative lower bound on the old JIT speed - real numba would be faster, so true speedups are smaller.
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md)

> **924,782 bars**
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md)

> | sma(20) | 3.64 | 193.5 | 53.1x | 6.4e-10 |
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md)

> | beta(60) | 8.29 | 21104.0 | 2545.6x | 7.9e-12 |
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md)

> | obv | 4.78 | 279.6 | 58.5x | 0.0e+00 |
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md)

> | correlation(20) | 23.72 | 11775.6 | 496.4x | 1.0e+00 |
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md)

> Times are best-of-3 (New) / single-run (Old, since interpreted is slow), in ms.
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/FULL_BENCHMARK.md)

> ### Synthetic 100k (100000 bars)
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/SPEED.md)

> | bbands(20) | 0.939 | 0.980 | 1.0x |
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/benchmark/SPEED.md)

> The legacy   `pip install openalgo[indicators]` extra and the `numba`/`llvmlite` dependencies are   removed
>
> — [github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944…](https://github.com/marketcalls/openalgo-python-library/blob/534dc8ed44b7944211a45b03ca6bee068206eaeb/README.md)

</details>
