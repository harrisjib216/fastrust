# talib-rs (pure-Rust TA-Lib replacement, against C TA-Lib)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `BSD-3-Clause` · 🟢 active

> Bit-exact, C-free TA-Lib replacement with 158 indicators: median speed equal to C TA-Lib, with 1.5-10x wins on a handful of indicators at long series.

| | |
|---|---|
| **Beats** | C TA-Lib through its Python wrapper (import talib), called from the same Python 3.13 harness as talib-rs's PyO3 binding |
| **Claimed result** | Apple M4, median of 20 iterations, 90 indicators: average 1.16x / 1.34x / 1.40x / 1.41x and median 1.00x / 1.02x / 1.06x / 1.07x at 1,000 / 10,000 / 100,000 / 1,000,000 bars; 33 slower at 1K and 8 slower at 1M. At 1M bars: MIDPOINT(14) 39,300 vs 3,720 us (10.6x); BBANDS(20) 3.0x; RSI(14) 3,807 vs 3,727 us (1.02x); EMA(20) 1.04x |
| **Workload** | 90 TA-Lib indicators (overlap, momentum, volatility, volume, price transforms) on 1K to 1M-bar synthetic OHLCV arrays, called from Python |
| **Metric** | median wall time of 20 iterations after 3 warm-ups (time.perf_counter_ns), as speedup = C time / Rust time |
| **Hardware** | Apple M4 |
| **OS** | macOS (Darwin arm64) |
| **Toolchain** | Python 3.13.5; talib-rs built --release with fat LTO, codegen-units=1, no target-cpu=native; C TA-Lib version not stated |
| **Last commit** | 2026-11-02 |
| **Platforms** | Linux, macOS, Windows wheels for Python 3.10-3.13; Rust crate |
| **Install** | pip install talib-rs (import talib API), or cargo add talib-rs |
| **Links** | [repository](https://github.com/0xcjun/talib-rs) · [benchmark](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/BENCHMARK.md) |

## Verdict

Over 90 indicators the average speedup is 1.16x at 1K bars and 1.41x at 1M, but the median is 1.00x and 1.07x: for a typical indicator talib-rs is about as fast as C TA-Lib, and at 1K bars 33 of 90 indicators are slower. The average is pulled up by a few algorithmic rewrites, chiefly MIDPOINT (10.6x at 1M) where C does an O(n x period) rescan. Bit-exact output and no C build are the real draw; the speed is parity with some large wins at long series.

**Why tier A:** First-party, but the pytest harness and report generator are in the repository, BENCHMARK.md lists every indicator at four sizes, and it states the CPU, Python version, build flags (fat LTO, one codegen unit, no target-cpu=native) and median-of-20 method. The C TA-Lib version is not stated.

## Use it when

- You want TA-Lib's results without building the C library (Windows, macOS, CI wheels)
- Long series with MIDPOINT, BBANDS, TEMA, LINEARREG-style indicators, where it measured 2-10x faster

## Skip it when

- You expect a blanket speedup: for most indicators it is within ±5% of C
- Short series (about 1K bars), where a third of indicators were slower

## How it is fast

Where it wins it changes the algorithm or fuses passes: O(n) sliding windows and cached min/max indices instead of TA-Lib's O(n x period) rescans (MIDPOINT, LINEARREG), single-pass fused SMA+STDDEV for Bollinger Bands, and EMA cascades without intermediate arrays.

## What it costs

- A young reimplementation of a 25-year-old reference, though it ships thousands of bit-exactness tests

## Problems with the evidence

- Both sides are timed through Python bindings, so call overhead is included
- One machine (Apple M4); C TA-Lib version and build not recorded
- Single author; release 0.1.2 in March 2026

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> > **Platform:** Darwin arm64 | Apple M4 | Python 3.13.5 | `--release` (LTO fat, codegen-units=1)   > **Method:** median of 20 iterations, 3 warm-up runs | `time.perf_counter_ns()`
>
> — [github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01e…](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/BENCHMARK.md)

> | 1,000 | 90 | **31** | 26 | 33 | **1.16x** | **1.00x** | | 10,000 | 90 | **38** | 34 | 18 | **1.34x** | **1.02x** | | 100,000 | 90 | **45** | 39 | 6 | **1.40x** | **1.06x** | | 1,000,000 | 90 | **47** | 35 | 8 | **1.41x** | **1.07x** |
>
> — [github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01e…](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/BENCHMARK.md)

> | MIDPOINT(14) | 39,300 | 3,720 | **10.6x** | O(n) cached index vs C's O(n×p) brute scan | | BBANDS(20) | 3,500 | 1,160 | **3.0x** | Single-pass fused SMA+STDDEV |
>
> — [github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01e…](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/README.md)

> | RSI(14) | 3.9 | 3.9 | 1.01x | 38.7 | 38.1 | 1.01x | 381 | 371 | 1.03x | 3,807 | 3,727 | 1.02x |
>
> — [github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01e…](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/BENCHMARK.md)

> | EMA(20) | 1.5 | 1.7 | _0.88x_ | 12.6 | 13.1 | 0.96x | 120 | 123 | 0.97x | 1,303 | 1,248 | 1.04x |
>
> — [github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01e…](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/BENCHMARK.md)

> > **Fair:** no `target-cpu=native`, no platform-specific SIMD flags, **zero unsafe** code
>
> — [github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01e…](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/BENCHMARK.md)

> pytest benches/ --benchmark-sort=name  # Python vs C TA-Lib
>
> — [github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01e…](https://github.com/0xcjun/talib-rs/blob/94f573fb8aae8087666a29545e9af11c01ea875a/README.md)

</details>
