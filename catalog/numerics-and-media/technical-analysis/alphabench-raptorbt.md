# RaptorBT (Rust strategy runtime's indicator library, against TA-Lib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3)` · `MIT` · 🟢 active

> Rust backtesting and live-trading runtime whose indicators are mostly slower than TA-Lib one at a time, and 3-10x faster only when expressions share work or parameters are swept.

| | |
|---|---|
| **Beats** | C TA-Lib 0.6.4 through its Python wrapper, timed in a separate process from the same Python harness |
| **Claimed result** | Ratio raptorbt / TA-Lib, single series, one thread: 35 of 158 functions within 1.1x, 56 within 1.5x; WMA 6.40, VAR 6.18, CDLDOJI 5.94, MAVP 15.47 (slower); RSI 0.44, ATR 0.36 (faster). Shared work: shared_nodes 0.1315 vs 0.0345 s at 1,000,000 bars (0.26); rolling_max_200 0.8612 vs 0.1229 s at 10,000,000 bars (0.14) but 0.0090 vs 0.0209 s at 1,000,000 (2.33); 100-binding sweep joint / independent 0.25 on one thread, 0.10 on ten |
| **Workload** | 158 TA-Lib functions on single price series of 1M and 10M bars at periods 14 and 200, plus composite cases: 20 expressions sharing SMA/EMA terms, a 200-bar rolling max, SMA(20) across 500 instruments, and a 100-combination SMA-crossover parameter sweep |
| **Metric** | Ratio of raptorbt time to TA-Lib time (below 1.0 is faster), worst case across sizes per function; median of several calls after warm-up, best of two process runs |
| **Hardware** | Apple M4, arm64, 10 cores (not a quiet machine) |
| **OS** | macOS (arm64) |
| **Toolchain** | raptorbt 1.0.0 wheel, TA-Lib 0.6.4; rustc version and flags not stated |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Python 3.10+ wheels; x86 performance not measured |
| **Install** | pip install raptorbt |
| **Links** | [repository](https://github.com/alphabench/raptorbt) · [documentation](https://www.alphabench.in/raptorbt) · [benchmark](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md) |

## Verdict

The project's own measurements show it is not a faster TA-Lib for single indicators: on one series and one thread only 35 of 158 functions were within 1.1x of TA-Lib, with WMA 6.4x, VAR 6.2x and CDLDOJI 5.9x slower and MAVP 15.5x. It wins only where work is shared or the algorithm differs: 20 expressions sharing sma and ema in 0.26-0.30x of TA-Lib's time, rolling_max over 200 bars at 0.14x on 10M bars (but 2.3x slower at 1M), and a 100-combination parameter sweep at 0.25x of evaluating each on its own.

**Why tier A:** First-party but unusually candid: the comparison script is in the repository, the page states the machine, TA-Lib and wheel versions and date, the method (median after warm-up, best of two process runs), and that the machine was busy. The rustc version and build flags are not stated.

## Use it when

- Strategies built from many indicator expressions that share moving averages, or parameter sweeps over the same series
- You want one deterministic engine for backtest, paper and live trading and can accept TA-Lib-level indicator speed

## Skip it when

- You need the fastest single indicator calls: most of its 158 functions were slower than TA-Lib on one series
- Candlestick pattern scans, where every CDL function measured 1.3-5.9x slower

## How it is fast

Where it wins, it plans many expressions as one graph, so shared subexpressions such as an sma or ema are computed once instead of once per indicator call, and parameter sweeps reuse intermediate series; rolling extrema use an O(n) window instead of TA-Lib's rescan. Single indicators favour exact accuracy bookkeeping over raw speed.

## What it costs

- Accuracy bookkeeping and zero unsafe code were chosen over single-indicator speed

## Problems with the evidence

- First-party, one busy Apple M4, two process runs; x86 not measured
- Per-function figures are the worst ratio across sizes and periods, so typical cases may be closer
- The engine's backtest timings are not compared against vectorbt, backtrader or another default

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> They come from two process runs on an Apple M4 (arm64, 10 cores, TA-Lib 0.6.4, raptorbt 1.0.0 wheel, 2026-11-20), not a quiet machine; x86 has not been measured.
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/README.md)

> The single-series bar (within 1.1x of TA-Lib for 90% of functions, 1.5x for all) is not met: 35 of 158 functions are within 1.1x and 56 within 1.5x. MAVP is 15.5x by design (one core per period)
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | WMA | 6.40 | n=1,000,000 p=14 | FAIL |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | VAR | 6.18 | n=1,000,000 p=14 | FAIL |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | CDLDOJI | 5.94 | n=1,000,000 p=None | FAIL |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | MAVP | 15.47 | n=10,000,000 p=14 | FAIL |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | RSI | 0.44 | n=1,000,000 p=200 | PASS 1.1x |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | ATR | 0.36 | n=1,000,000 p=200 | PASS 1.1x |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | rolling_max_200 | 1,000,000 | 1 | 1 | 0.0090 | 0.0209 | 2.33 | | shared_nodes | 1,000,000 | 1 | 1 | 0.1315 | 0.0345 | 0.26 |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | rolling_max_200 | 10,000,000 | 1 | 1 | 0.8612 | 0.1229 | 0.14 |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> | 1,000,000 | 100 | 1 | 0.1586 | 0.6436 | 0.25 | | 1,000,000 | 100 | 10 | 0.0654 | 0.6474 | 0.10 |
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/docs/quantitative-correctness/speed.md)

> Where raptorbt is faster is shared work: 20 shared expressions take 0.26-0.30x of TA-Lib's time
>
> — [github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028…](https://github.com/alphabench/raptorbt/blob/53625fbc614f170f43da75b7f33c028dc94e5504/README.md)

</details>
