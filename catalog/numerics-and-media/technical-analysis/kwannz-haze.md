# Haze-Library (Rust technical-analysis indicators for Python, PyPI: haze-library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3)` · `Proprietary` · 🟡 stale

> A proprietary-licensed Rust indicator library whose 5-8x-over-TA-Lib table has no benchmark code behind it.

| | |
|---|---|
| **Beats** | pandas-ta and TA-Lib (README table only) |
| **Claimed result** | RSI (14) 1.3 ms vs TA-Lib 8.2 ms / pandas-ta 12.5 ms (6.3x); Bollinger 4.8x; MACD 6.0x; ADX 5.6x; SuperTrend 7.9x vs pandas-ta (unmeasured in repo) |
| **Workload** | Compute indicators over 10,000 price points |
| **Metric** | ms per indicator |
| **Last commit** | 2025-12-30 |
| **Platforms** | CPython wheels |
| **Install** | pip install haze-library |
| **Links** | [repository](https://github.com/kwannz/haze) · [documentation](https://pypi.org/project/haze-library/) · [benchmark](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md) |

## Verdict

The README's benchmark table (10,000 data points) lists pandas-ta, TA-Lib and Haze times. Its speedup column is against TA-Lib: RSI 6.3x (8.2 ms vs 1.3 ms), Bollinger 4.8x, MACD 6.0x, ADX 5.6x. SuperTrend's 7.9x is against pandas-ta because TA-Lib has none. Nothing in the repository produces these numbers. The only benchmarks are Rust criterion files (rust/benches/hotspots.rs, kahan_benchmark.rs, numerical_precision.rs) that time Haze's own functions, and no script times pandas-ta or TA-Lib. There is no hardware, Python version or run count. Because the TA-Lib baseline is a C library, the claim that Rust bindings beat it by 5-6x needs a harness, and none is published.

**Why tier D:** First-party table with no script, hardware or raw output; the baseline columns cannot be traced to any code.

## Use it when

- You want pandas-ta-compatible indicators and accept a proprietary licence

## Skip it when

- You need a measured speedup over TA-Lib
- You need an open-source licence

## How it is fast

Indicators are computed in Rust over NumPy arrays, with Kahan summation for stability.

## What it costs

- Proprietary licence

## Problems with the evidence

- No harness for the baseline columns
- Hardware and versions not stated
- Proprietary licence

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> 测试环境：10,000 个数据点
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md)

> | 指标 | pandas-ta | TA-Lib | Haze-Library | 加速比 |
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md)

> | RSI (14) | 12.5 ms | 8.2 ms | **1.3 ms** | 6.3x |
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md)

> | Bollinger (20) | 15.8 ms | 10.1 ms | **2.1 ms** | 4.8x |
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md)

> | MACD (12/26/9) | 18.3 ms | 11.4 ms | **1.9 ms** | 6.0x |
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md)

> | SuperTrend (10) | 22.1 ms | - | **2.8 ms** | 7.9x |
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md)

> | ADX (14) | 19.5 ms | 12.3 ms | **2.2 ms** | 5.6x |
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/README.md)

> PROPRIETARY LICENSE - ALL RIGHTS RESERVED
>
> — [github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076…](https://github.com/kwannz/haze/blob/56287755f22fabd9243d5549dfa3f3257b90076b/LICENSE)

</details>
