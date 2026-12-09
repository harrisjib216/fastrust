# volas (OHLCV DataFrame and technical indicators for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust kernels with a Python (PyO3) API` · `MIT` · 🟢 active

> Rust-backed OHLCV DataFrame for Python: refreshes indicators on a new bar in under 1 µs against about 15 µs for TA-Lib recomputing.

| | |
|---|---|
| **Beats** | TA-Lib (C, through its Python wrapper), the standard indicator library; pandas, polars and pandas_ta as dataframe baselines |
| **Claimed result** | Batch ATR(14): volas 4.50 µs vs TA-Lib 14.83 µs median; batch EMA(12): 5.21 µs vs 7.00 µs median (means 10.65 µs vs 8.68 µs); append one bar, ATR(14): 625.0 ns vs 14.87 µs; windowed 1m-to-15m stream, ATR(14): 1.12 µs vs 8.30 µs per bar; README: "~5×" faster than TA-Lib on incremental update |
| **Workload** | OHLCV indicator computation from Python: full-series batch indicators, appending one bar and refreshing the indicator, and a 20,000-bar live stream folded into 15-minute bars with a bounded window. |
| **Metric** | time per call (mean and median, pytest-benchmark style rounds) |
| **Hardware** | Apple M1 (virtual machine) |
| **OS** | macOS |
| **Toolchain** | Python 3.12.10; rust-toolchain.toml pinned in the repository |
| **Measured** | 2026-10-05 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Python 3 wheels for Linux, macOS, Windows |
| **Install** | pip install volas |
| **Links** | [repository](https://github.com/kaelzhang/volas) · [documentation](https://github.com/kaelzhang/volas/blob/main/docs/index.md) · [benchmark](https://volas.ost.ai/) |

## Verdict

In the published report volas beat TA-Lib on 151 of 158 shared indicators. On full-series batch computation the margin is modest (ATR 4.50 against 14.83 µs median; EMA 5.21 against 7.00 µs, with TA-Lib ahead on the mean), so the large figures come from incremental refresh: appending one bar costs 625 ns against 14.87 µs for TA-Lib, which has no cache and recomputes the series, and 7.4x on a bounded-window stream where TA-Lib is given a hand-written window.

**Why tier A:** Public harness (make benchmark) and a regenerated report stating the machine (Apple M1, virtual), Python version, rounds, mean and median; the Rust toolchain is pinned in the repository. First-party.

## Use it when

- Live trading loops that refresh indicators on every tick or bar
- You want pandas-shaped indexing over OHLCV data without pandas at runtime

## Skip it when

- One-off batch backtests where TA-Lib is already within 1.3-3x
- General dataframe work: it is not a pandas replacement

## How it is fast

Caches indicator columns on the frame and refreshes only the O(lookback) tail when a bar arrives, with compiled Rust kernels; TA-Lib and pandas recompute the whole series.

## What it costs

- Narrow API focused on OHLCV frames

## Problems with the evidence

- The report is regenerated on each release, so its numbers change; the README cited an older run (139/157)
- Append-one-bar compares incremental refresh with full recomputation, not equal work
- First-party, on a virtual M1

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> **~5×** faster than TA-Lib, and up to
>
> — [github.com/kaelzhang/volas/blob/5082d2162f03e4b7284cbe289ec3f17b358…](https://github.com/kaelzhang/volas/blob/5082d2162f03e4b7284cbe289ec3f17b3584ec08/README.md)

> On this run, volas beats TA-Lib on 151 / 158 covered indicators by the default ratio
>
> — [volas.ost.ai/](https://volas.ost.ai/)

> 2026-10-05T12:54:53.556454+00:00 · Apple M1 (Virtual) · Python 3.12.10
>
> — [volas.ost.ai/](https://volas.ost.ai/)

> volas 5.39 µs 4.50 µs 185,692 37325 138.79× talib 18.74 µs 14.83 µs 53,368 30929 42.10×
>
> — [volas.ost.ai/](https://volas.ost.ai/)

> volas 10.65 µs 5.21 µs 93,927 24845 13.57× talib 8.68 µs 7.00 µs 115,187 31704 10.10×
>
> — [volas.ost.ai/](https://volas.ost.ai/)

> volas 696.2 ns 625.0 ns 1,436,431 500 1327.90× talib 18.54 µs 14.87 µs 53,926 500 55.79×
>
> — [volas.ost.ai/](https://volas.ost.ai/)

> volas 1.03 µs 1.12 µs 968,733 3 65.24× talib 8.40 µs 8.30 µs 119,013 3 8.78×
>
> — [volas.ost.ai/](https://volas.ost.ai/)

> the libraries with no indicator cache (pandas / pandas_ta / polars / talib) must recompute the series (O(n))
>
> — [volas.ost.ai/](https://volas.ost.ai/)

</details>
