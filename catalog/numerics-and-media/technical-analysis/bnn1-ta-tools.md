# ta-tools (Rust/WebAssembly technical-analysis indicators for JavaScript)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust compiled to WebAssembly` · `MIT` · 🟡 stale

> Technical-analysis indicators in Rust compiled to WASM that beat JavaScript libraries on large batch calculations but are level or slower on small inputs and single streaming updates.

| | |
|---|---|
| **Beats** | Pure JavaScript/TypeScript indicator libraries: indicatorts, trading-signals and fast-technical-indicators |
| **Claimed result** | Huge dataset (100k): SMA 1.46x vs indicatorts and 13.41x vs trading-signals; RSI 4.10x vs indicatorts, 15.71x vs fast-technical-indicators. Small (1k): SMA 0.58x vs indicatorts; RSI 2.52x; VWAP 0.83x vs indicatorts. Streaming single next(): SMA 0.99x vs fast-technical-indicators; MACD 0.81x; Stochastic 0.73x vs trading-signals; ADX 0.87x |
| **Workload** | Batch calculation of SMA, EMA, RSI, MACD, Bollinger Bands, ATR, Stochastic, MFI, ADX, Ichimoku and VWAP over 1k, 10k and 100k bars, and single streaming updates |
| **Metric** | operations per second (relative) |
| **Hardware** | not stated |
| **Toolchain** | release profile opt-level 3, lto = true; wasm-opt -Oz; indicatorts ^2.2.2, trading-signals ^7.1.1, fast-technical-indicators ^1.1.4 |
| **Measured** | 2025-12-09 |
| **Last commit** | 2025-12-10 |
| **Platforms** | Node.js, Bun, Deno and browsers |
| **Install** | npm install @bnn1/ta-tools |
| **Links** | [repository](https://github.com/bnn1/ta-tools) · [documentation](https://www.npmjs.com/package/@bnn1/ta-tools) · [benchmark](https://github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca24ed/README.md) |

## Verdict

Batch indicator calculations on 10k-100k bars are faster than all three JavaScript libraries (often 2-20x), but the project's own table has it losing to indicatorts on SMA at 1k and 10k bars (0.58x, 0.69x) and on small-input VWAP, and its streaming single-update mode is roughly level with the JavaScript libraries (0.73x-1.19x), which is the mode live trading code uses.

**Why tier C:** First-party Vitest bench output and scripts are committed with dated result files, but no hardware or Node.js version is stated.

## Use it when

- Backtests that recompute indicators over long price histories
- Batch screening of many symbols

## Skip it when

- Live trading loops that push one bar at a time, where it is roughly level with JavaScript
- Short series (around 1k bars) of simple indicators such as SMA

## How it is fast

Indicator loops run in WASM over Float64Array inputs with O(1) rolling windows, so large batches avoid JavaScript's per-element overhead; for a single streaming update the JS-to-WASM call costs about as much as the arithmetic.

## What it costs

- A WASM module to load and initialize
- Two calling styles (batch vs streaming) with very different performance

## Problems with the evidence

- The most popular JavaScript library, technicalindicators, is not in the comparison
- No hardware or runtime version is stated
- The README table inverts some report lines (where another library won) into multipliers below 1

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | Indicator | Small (1k) | Big (10k) | Huge (100k) | Streaming (single next) | |---|---:|---:|---:|---:| | SMA | vs indicatorts: 0.58×<br>vs fast-technical-indicators: 1.82×<br>vs trading-signals: 8.51× | vs indicatorts: 0.69×<br>vs fast-technical-indicators: 2.63×<br>vs trading-signals: 14.14× | vs indicatorts: 1.46×<br>vs fast-technical-indicators: 4.95×<br>vs trading-signals: 13.41× | vs fast-t…
>
> — [github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca2…](https://github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca24ed/README.md)

> | VWAP (Session) | vs indicatorts: 0.83× | vs indicatorts: 1.33× | vs indicatorts: 1.31× | - |
>
> — [github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca2…](https://github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca24ed/README.md)

>   indicatorts - tests/benchmark.bench.ts > SMA (Simple Moving Average) > Small dataset (1,000 items)     1.73x faster than ta-tools (WASM)     3.15x faster than fast-technical-indicators     14.73x faster than trading-signals
>
> — [github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca2…](https://github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca24ed/benchmarks/2025-12-09-results.md)

>     "fast-technical-indicators": "^1.1.4",     "indicatorts": "^2.2.2",     "trading-signals": "^7.1.1",
>
> — [github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca2…](https://github.com/bnn1/ta-tools/blob/d4a24fccf27e2b8638661134cf8519797eca24ed/package.json)

</details>
