# OpenGreeks (Rust options pricing, Greeks and implied volatility, drop-in for vollib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust reimplementation of vollib's Black-76, Black-Scholes and BSM functions with the same names and bit-identical Greeks, roughly 13-58x faster per call.

| | |
|---|---|
| **Beats** | vollib 1.0.7 and py_vollib 1.0.1 |
| **Claimed result** | Black-76 chain, 177 strikes, batch vs vollib 1.0.7 loop: vega 795 µs vs 4.3 µs (183×), IV 4.37 ms vs 0.26 ms (17×). Single call vs vollib 1.0.7: Black-76 price 4.38 µs vs 0.33 µs (13.1×), IV 28.75 µs vs 0.50 µs (57.5×) |
| **Workload** | Scalar Black-76, Black-Scholes and BSM prices, Greeks and implied volatility, and 85-177-strike option chains, single thread |
| **Metric** | median time per call |
| **Hardware** | Apple M-series (model not stated) |
| **OS** | macOS arm64 |
| **Toolchain** | Python 3.12.12; --release with LTO=fat; opengreeks 0.1.0 |
| **Last commit** | 2026-05-31 |
| **Platforms** | CPython wheels; only NumPy at runtime |
| **Install** | pip install opengreeks |
| **Links** | [repository](https://github.com/marketcalls/opengreeks) · [documentation](https://pypi.org/project/opengreeks/) · [benchmark](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/bench/RESULTS.md#4-performance--chain-wide-177-strike-nifty-like--85-strike-equity) |

## Verdict

The 'up to 183x' headline compares OpenGreeks' batch call over 177 strikes with a Python loop of vollib scalar calls; like for like, a single Black-76 call is 12.7-34.2x faster for the price and first-order Greeks and 57.5x for implied volatility, and the chain IV gain is 17x. Those are still large gains with bit-identical Greeks, but no vectorized NumPy baseline is measured.

**Why tier C:** First-party; Python 3.12.12, LTO and the bench script are given, but the machine is only 'macOS arm64 (M-series)', the report was run on opengreeks 0.1.0, and there is no date.

## Use it when

- Real-time option-chain Greeks and implied volatility in Python
- Replacing vollib's dependency stack (pandas, scipy) with one NumPy dependency

## Skip it when

- You already use a vectorized implementation such as py_vollib_vectorized, which this report does not compare

## How it is fast

Pricing, Greeks and the Let's Be Rational implied-volatility solver run in compiled Rust, and chain functions take arrays so a whole option chain is one call instead of a Python loop over vollib's scalar functions.

## What it costs

- Native wheels instead of pure Python

## Problems with the evidence

- Chain speedups compare a batch call with a per-strike Python loop
- Measured on opengreeks 0.1.0; the repository is at 0.2.0
- Machine model and date not stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> ## Up to 183× faster than vollib. Bit-identical Greeks. One dependency.
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/README.md)

> **Environment**: macOS arm64 (M-series), Python 3.12.12, single thread, `--release` build (LTO=fat).
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/bench/RESULTS.md)

> **Candidate**: `opengreeks==0.1.0` (Rust core, zero deps + PyO3 wrapper).
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/bench/RESULTS.md)

> | Function | opengreeks (batch) | py_vollib 1.0.1 (loop) | vollib 1.0.7 (loop) | speedup vs 1.0.1 | speedup vs 1.0.7 |
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/bench/RESULTS.md)

> | VEGA  | 4.3 µs | 262 µs | 795 µs | 61× | **183×** |
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/bench/RESULTS.md)

> | Black-76 IV × 177-strike chain | 4.37 ms | **0.26 ms** | **17×** |
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/README.md)

> | Black-76 | price | 0.33 µs | 4.38 µs | 13.1× |
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/bench/RESULTS.md)

> | Black-76 | **iv**    | 0.50 µs | 28.75 µs | **57.5×** |
>
> — [github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74…](https://github.com/marketcalls/opengreeks/blob/98c18349673b51e0dbf4c7e76d74b84741bfc707/bench/RESULTS.md)

</details>
