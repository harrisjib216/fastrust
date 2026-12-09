# fugazi (incremental trading indicators and backtesting engine, Rust with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 bindings)` · `MIT` · 🟢 active

> Streaming (per-bar) indicators that match or beat TA-Lib's array C code on most indicators, with a stated 3.5x loss on stddev for accuracy.

| | |
|---|---|
| **Beats** | TA-Lib's C library for the Rust engine, and `talib` (TA-Lib's Python bindings) for the Python bindings |
| **Claimed result** | ns/sample, lower is better (TA-Lib C vs fugazi Rust): sma 1.39 vs 1.40 (1.01×), ema 2.05 vs 1.43 (0.69×), rsi 4.72 vs 4.66 (0.99×), atr 4.85 vs 4.61 (0.95×), macd 12.95 vs 1.57 (0.12×); losses: stddev 3.26 vs 11.34 (3.48×), bbands 4.04 vs 13.99 (3.46×). Python vs talib: macd 21.31 vs 5.81 (0.27×), atr 12.98 vs 6.09 (0.47×), sma 1.47 vs 1.72 (1.17×) |
| **Workload** | Indicators over a 200 000-sample price series, fugazi updating one bar at a time vs TA-Lib computing whole arrays |
| **Metric** | ns per sample (minimum of 7 reps per pass, repeated until converged) |
| **Hardware** | 16-core machine (CPU model not stated) |
| **OS** | Linux 6.18 |
| **Toolchain** | rustc 1.95, release profile; TA-Lib C compiled with cc from the pixi bench environment |
| **Last commit** | 2026-10-31 |
| **Platforms** | Rust crate; Python 3.11+ wheels for Linux, macOS and Windows |
| **Install** | pip install fugazi |
| **Links** | [repository](https://github.com/acpuchades/fugazi) · [documentation](https://pypi.org/project/fugazi/) · [benchmark](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/README.md#throughput-against-ta-lib) |

## Verdict

The claim is modest and carefully stated: one-bar-at-a-time indicators run at parity with or faster than array-at-once TA-Lib C on sma/ema/rsi/atr (1.01x to 0.69x of its time) and well ahead on macd (0.12x), while stddev and bbands are about 3.5x slower on purpose for numerical accuracy. Each tier is compared with the matching baseline (Rust vs TA-Lib C through a standalone C harness, Python vs talib), and the losses are published alongside the wins.

**Why tier A:** Public harness (tools/bench_three_tier.py driving benches/three_tier.rs and a standalone TA-Lib C program) run from a locked pixi environment, rustc 1.95 release profile, Linux 6.18 on a 16-core machine; first-party and the CPU model is not named.

## Use it when

- You want the same indicator code for backtests and live bar-by-bar updates
- MACD/DMI/ADX-heavy pipelines, where single-pass state beats TA-Lib's per-line passes

## Skip it when

- Your hot path is stddev or Bollinger Bands on large windows: about 3.5x TA-Lib's time
- You need tick or order-book (L2) data; the unit of time is a bar

## How it is fast

Each indicator is a small state machine updated once per bar with no allocation, so independent recurrences (the three EMAs of MACD, the shared true range of DMI/ADX) run in one pass instead of TA-Lib's separate passes and temporary arrays; Python feeds return one (lines, n) buffer instead of one array per line.

## What it costs

- stddev uses a centred pass that is slower but avoids TA-Lib's catastrophic cancellation (TA-Lib returns 0.0 for 896 of 4,981 windows on the benchmark series)

## Problems with the evidence

- Numbers are from one machine and the project says to re-measure locally
- sma, rsi and aroon are at parity, not faster
- Through Python, sma, adx, aroon and bbands are slower than talib

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | `sma` | 1.39 | 1.40 | 1.01× | 1.47 | 1.72 | **1.17×** | | `ema` | 2.05 | 1.43 | **0.69×** | 2.22 | 1.65 | **0.74×** | | `rsi` | 4.72 | 4.66 | **0.99×** | 5.08 | 5.35 | **1.05×** | | `atr` | 4.85 | 4.61 | **0.95×** | 12.98 | 6.09 | **0.47×** | | `stddev` | 3.26 | 11.34 | 3.48× | 3.73 | 12.65 | 3.39× | | `macd` | 12.95 | 1.57 | **0.12×** | 21.31 | 5.81 | **0.27×** |
>
> — [github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee32…](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/README.md)

> | `bbands` | 4.04 | 13.99 | 3.46× | 11.22 | 21.23 | 1.89× |
>
> — [github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee32…](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/README.md)

> *Lower is better. 200 000 samples, minimum of 7 reps per pass;
>
> — [github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee32…](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/README.md)

> The chart's baseline is the C library. For a **Python** user the like-for-like comparison is against `talib`, TA-Lib's own bindings, since both cross a Python boundary
>
> — [github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee32…](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/README.md)

> on the very price series these figures are measured over, `talib.STDDEV` returns **exactly `0.0` for 896 of 4 981 windows**
>
> — [github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee32…](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/README.md)

> the numbers below are from one machine (16 cores, Linux 6.18, rustc 1.95, release profile)
>
> — [github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee32…](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/docs/PERFORMANCE.md)

> The native tier of the TA-Lib comparison: TA-Lib's C API, no Python.
>
> — [github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee32…](https://github.com/acpuchades/fugazi/blob/7f807b0dca6cd7ec8c23c577f1dffee329f42b44/tools/bench_talib_native.c)

</details>
