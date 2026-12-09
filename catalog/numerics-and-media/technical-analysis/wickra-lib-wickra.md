# Wickra (technical-analysis indicators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (bindings for Python, Node.js, WASM, C, C++, C#, Go, Java, R)` · `MIT OR Apache-2.0` · 🟢 active

> Streaming technical indicators far faster than recompute-per-tick Python libraries; in Rust, ta-rs streams all six measured indicators faster and only its SIMD batch beats kand.

| | |
|---|---|
| **Beats** | ta 0.5.0 (ta-rs, the long-standing Rust streaming indicator crate), kand 0.2.2 and yata 0.7.0 in Rust; talipp and TA-Lib in Python |
| **Claimed result** | Rust streaming, whole 50 000-bar series: SMA(20) 48 µs vs 46 for ta-rs; EMA(20) 72 vs 54; RSI(14) 171 µs vs 76 for ta-rs and 202 for kand; MACD(12, 26, 9) 228 vs 64 (ta-rs) and 178 (kand); Bollinger(20, 2) 175 vs 163 and 290; ATR(14) 86 vs 68 and 164. Rust batch: RSI 85 µs exact and 47 µs batch_fast vs 222 for kand; SMA(20) 48 exact, 23 fast vs 41. Python streaming: MACD 0.084 µs per tick vs 4.30 µs for talipp (51×); README headline 9–56× faster than the only other incremental peer. |
| **Workload** | Indicators (SMA, EMA, RSI, MACD, Bollinger, ATR) over a 50,000-bar series in Rust, streaming tick by tick and in one batch call into a caller buffer; Python per-tick latency after seeding 5,000 bars and feeding 10,000 ticks. |
| **Metric** | time per series (µs); per-tick latency |
| **Hardware** | AMD Ryzen 9 9950X, 64 GB DDR5 |
| **OS** | Windows 11 Pro 26200 |
| **Toolchain** | Rust 1.92, release with lto = "fat", codegen-units = 1 |
| **Last commit** | 2026-11-27 |
| **Platforms** | All Rust targets; MSRV 1.86 |
| **Install** | cargo add wickra |
| **Links** | [repository](https://github.com/wickra-lib/wickra) · [documentation](https://docs.rs/wickra) · [benchmark](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md) |

## Verdict

The 9-56x streaming headline is against talipp in Python. In its own Rust streaming table ta-rs is faster on all six indicators measured (RSI 76 vs 171 µs, MACD 64 vs 228 µs per 50,000 bars), and the exact batch trails kand on SMA and EMA; only the opt-in SIMD batch_fast wins every Rust batch row.

**Why tier A:** First-party, but the cross-library Criterion harness with pinned competitor versions is public and the CPU, OS, Rust version and LTO/codegen settings are stated.

## Use it when

- Python or other non-Rust bindings where the alternative recomputes indicators over the whole history on each tick
- Rust batch indicator runs where batch_fast's last-few-ULP differences are acceptable
- You need warmup handling and validation that ta-rs does not provide

## Skip it when

- Pure-Rust streaming of the classic indicators where ta-rs is enough: it was faster on SMA, EMA, RSI, MACD, Bollinger and ATR in Wickra's own table

## How it is fast

Each indicator keeps incremental state so a tick costs O(1) or O(period) rather than a pass over the history; batch reuses fused paths that keep streaming's bit-exact order, and the opt-in batch_fast runs SIMD kernels that reorder the arithmetic within a few ULPs.

## What it costs

- batch_fast is not bit-identical to the streaming result
- A large surface (515 indicators, ten language bindings) compared with single-purpose crates

## Problems with the evidence

- The headline 9-56x streaming figure compares Wickra's Python binding with talipp, not Rust crates
- The authors note that ta-rs returns values from the first tick without warmup or validation, which is part of its lead
- No benchmark date; single Windows machine

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> - **Reproduced on:** Windows 11 Pro 26200, AMD Ryzen 9 9950X, 64 GB DDR5, Rust 1.92 (release: `lto = "fat"`, `codegen-units = 1`), Python 3.12, .NET 10.
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> **Rust — per-tick latency** (whole 50 000-bar series, µs, lower = faster):
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | SMA(20) | 48 | 37 | 46 | **37** |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | EMA(20) | 72 | 69 | **54** | 72 |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | RSI(14) | 171 | 202 | **76** | — |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | MACD(12, 26, 9) | 228 | 178 | **64** | — |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | Bollinger(20, 2) | 175 | 290 | **163** | — |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | ATR(14) | 86 | 164 | **68** | — |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> `ta-rs` hands back a bare `f64` from the first tick with no warmup and no validation; it leads the table by giving those guarantees up.
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | RSI(14) | 85 | **47 ★** | 222 |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | SMA(20) | 48 | **23 ★** | 41 |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> | MACD(12, 26, 9) | **0.084 µs ★** | 4.30 µs (51×) | 278 µs (3 300×) |
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/BENCHMARKS.md)

> it is **9–56× faster** than the only other incremental peer and **thousands of times** faster than recompute-on-every-tick libraries.
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/README.md)

> ta = "0.5.0"
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/crates/wickra-bench/Cargo.toml)

> kand = "0.2.2"
>
> — [github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9…](https://github.com/wickra-lib/wickra/blob/a76cb0c8c5b53c107b4ec789fb85499b9e6d313d/crates/wickra-bench/Cargo.toml)

</details>
