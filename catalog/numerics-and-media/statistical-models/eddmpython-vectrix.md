# Vectrix (time-series forecasting library with a built-in Rust engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Python with a Rust (PyO3) extension for 29 hot loops` · `MIT` · 🟢 active

> A forecasting library whose Rust extension speeds up its own Python models 5-10x end to end; it has no speed comparison against statsforecast or statsmodels.

| | |
|---|---|
| **Beats** | Vectrix's own pure-Python code paths ('Python Only') |
| **Claimed result** | forecast() 200pts 295ms vs 52ms (5.6x); AutoETS fit 348ms vs 32ms (10.8x); DOT fit 240ms vs 10ms (24x); ETS filter hot loop 0.17ms vs 0.003ms (67x); all vs Vectrix's own Python path |
| **Workload** | Forecast a 200-point series and fit individual models |
| **Metric** | wall time per call |
| **Last commit** | 2026-10-20 |
| **Platforms** | Wheels for Linux x86_64, macOS (ARM, x86) and Windows |
| **Install** | pip install vectrix |
| **Links** | [repository](https://github.com/eddmpython/vectrix) · [documentation](https://pypi.org/project/vectrix/) · [benchmark](https://github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf51ed659e/README.md) |

## Verdict

The speed table compares Vectrix with and without its own Rust extension: forecast() 295ms vs 52ms (5.6x), AutoETS fit 348ms vs 32ms (10.8x), ETS filter loop 0.17ms vs 0.003ms (67x). The figures appear only as changelog notes, with no hardware, harness or repetition count. The baseline is the project's own Python loops, not statsforecast or statsmodels, the usual defaults. The README compares against those libraries on features and accuracy, not speed. The headline 24x and 67x rows are a single model fit and an inner loop, not end-to-end forecasting.

**Why tier D:** First-party numbers from release notes; no hardware, script or raw results.

## Use it when

- You use Vectrix and want to confirm the Rust engine is installed

## Skip it when

- You are choosing a fast forecasting library: there are no published speed numbers vs statsforecast

## How it is fast

ETS, ARIMA and Theta objective and filter loops are moved from Python to Rust.

## What it costs

- Rust engine is bundled in the default wheel

## Problems with the evidence

- Baseline is the project's own Python fallback
- No hardware or harness for the speed table

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | `forecast()` 200pts | 295ms | **52ms** | **5.6x** | | AutoETS fit | 348ms | **32ms** | **10.8x** | | DOT fit | 240ms | **10ms** | **24x** | | ETS filter (hot loop) | 0.17ms | **0.003ms** | **67x** |
>
> — [github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf…](https://github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf51ed659e/README.md)

> | Component | Python Only | With Rust | Speedup |
>
> — [github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf…](https://github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf51ed659e/README.md)

> - `forecast()` end-to-end: 295ms → 52ms (5.6x faster)
>
> — [github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf…](https://github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf51ed659e/CHANGELOG.md)

> | | Vectrix | statsforecast | Prophet | Darts |
>
> — [github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf…](https://github.com/eddmpython/vectrix/blob/74d109bc7fc71f2753ac02b1a647ccdf51ed659e/README.md)

</details>
