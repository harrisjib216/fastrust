# OpenGreeks (Rust options pricing, Greeks and implied volatility, drop-in for vollib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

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

**Why tier B:** Independent: the author of pyvolr, a competitor, measured opengreeks 0.2.0 against vollib 1.0.11 on an Apple M4 Pro with pinned versions, and the per-call ratios agree with the first-party report, which itself was run on opengreeks 0.1.0 on an unnamed M-series machine with no date.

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
- An independent run by the author of pyvolr, a competing Rust library (README at a December 2026 commit, Apple M4 Pro, Python 3.12, opengreeks 0.2.0 against vollib 1.0.11), found Black-Scholes scalar calls 0.13 µs vs 1.5 µs for the price (about 11.5x) and 0.21 µs vs 13.2 µs for implied volatility (about 63x), and 10k-strike batches 223 µs vs 14.7 ms for prices and 3.35 ms vs 97.7 ms for implied volatility against a vollib scalar loop (ratios derived from page data).

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-10</summary>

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

> | Workload                      |       pyvolr | fast-vollib 0.1.6 ¹ | opengreeks 0.2.0 | vollib 1.0.11 ² | | ----------------------------- | -----------: | ------------------: | ---------------: | --------------: | | `bs.price`, scalar ⁴          |      0.25 µs |               88 µs |      **0.13 µs** |          1.5 µs | | `bs.price`, 10k strikes       |       189 µs |          **174 µs** |      …
>
> — [raw.githubusercontent.com/yipjunkai/pyvolr/4fd39e3ab9f8227cac703148…](https://raw.githubusercontent.com/yipjunkai/pyvolr/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> Measured on an Apple M4 Pro
>
> — [raw.githubusercontent.com/yipjunkai/pyvolr/4fd39e3ab9f8227cac703148…](https://raw.githubusercontent.com/yipjunkai/pyvolr/4fd39e3ab9f8227cac703148e4ae074df311fa56/README.md)

> entrants := "--python 3.12 --with 'vollib==1.0.11' --with 'opengreeks==0.2.0' --with 'fast-vollib[numba]==0.1.6' --with 'matplotlib>=3.8'"
>
> — [raw.githubusercontent.com/yipjunkai/pyvolr/4fd39e3ab9f8227cac703148…](https://raw.githubusercontent.com/yipjunkai/pyvolr/4fd39e3ab9f8227cac703148e4ae074df311fa56/justfile)

</details>
