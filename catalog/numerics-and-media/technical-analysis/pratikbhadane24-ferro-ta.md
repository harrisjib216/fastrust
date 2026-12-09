# ferro-ta (Rust technical-analysis indicators for Python and other languages)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Technical analysis indicators](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3; also WASM, Go, C ABI and Flutter bindings)` · `MIT` · 🟢 active

> Rust indicator library with TA-Lib-style API; near parity with TA-Lib on a curated 12, slower on 29 of 55 in its own full table.

| | |
|---|---|
| **Beats** | TA-Lib 0.6.8 Python bindings (C); Tulipy (C) and pure-Python pandas-ta, ta and finta also measured |
| **Claimed result** | Curated artifact, 100k bars: 7 wins, 3 ties, 2 losses vs TA-Lib, median speedup 1.1748; MFI 3.25×, WMA 2.20×, BBANDS 1.97×, SMA 1.93×. Full table, median µs ferro_ta vs talib vs tulipy: SMA 256 / 327 / 338; KAMA 992 / 369 / 367; CORREL 4277 / 413. Across the full table, faster than TA-Lib on 15 of 55 and slower on 29 (derived from page data) |
| **Workload** | Computing technical indicators on synthetic float64 OHLCV arrays of 10k and 100k bars |
| **Metric** | Median milliseconds or microseconds per call |
| **Hardware** | Apple M3 Max (14 logical cores) |
| **OS** | macOS 26.3.1 |
| **Toolchain** | CPython 3.13.5, rustc 1.91.1 (lto=true, codegen-units=1), NumPy 2.2.6, TA-Lib 0.6.8 |
| **Measured** | 2026-03-24 |
| **Last commit** | 2026-10-19 |
| **Platforms** | Python wheels, crates.io, npm, Go module, C/C++ libraries |
| **Install** | pip install ferro-ta |
| **Links** | [repository](https://github.com/pratikbhadane24/ferro-ta) · [documentation](https://pypi.org/project/ferro-ta/) · [benchmark](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/README.md#speed-comparison-100k-bars-median-s--lower-is-better) |

## Verdict

The headline wins (MFI 3.25x, WMA 2.20x, BBANDS 1.97x, SMA 1.93x) come from a curated 12-indicator artifact where ferro-ta wins 7 at 100k bars with a median speedup of about 1.17x. The repository's own full table of 62 indicators at 100k bars tells a different story: ferro-ta is faster than TA-Lib on 15 of the 55 shared indicators and slower on 29 (e.g. KAMA 992 vs 369 µs, CORREL 4277 vs 413 µs), and slower than Tulipy on 31 of 39 (derived from page data). The README's '150-350x' over 'pure-Python libraries like Tulipy' is wrong on its face: Tulipy is a C extension, and the benchmark README itself says so. Large gains exist only over pure-Python libraries such as ta and finta.

**Why tier A:** First-party, but the JSON artifact records hardware (Apple M3 Max), CPython 3.13.5, rustc 1.91.1 with LTO and codegen-units=1, package versions and runnable commands.

## Use it when

- You want TA-Lib-like indicators without installing the TA-Lib C library
- Replacing pure-Python libraries such as ta or finta, which are tens to hundreds of times slower on some indicators

## Skip it when

- You already have TA-Lib or Tulipy installed and need speed: they are faster on most indicators

## How it is fast

Indicators run in Rust over contiguous NumPy float64 buffers with few Python allocations; simple rolling windows (SMA, WMA, BBANDS, MFI) are where it beats TA-Lib's C.

## What it costs

- Broader catalogue (240+ indicators) and more language bindings than TA-Lib

## Problems with the evidence

- Headline wins are from a 12-indicator subset
- 'Pure-Python Tulipy' claim is incorrect; Tulipy is C

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Strong performance wins at 100k bars include `MFI` (`3.25×`), `WMA` (`2.20×`), `BBANDS` (`1.97×`), and `SMA` (`1.93×`) vs TA-Lib.
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/README.md)

> Compared to pure-Python libraries like Tulipy, `ferro-ta` provides 150-350x speedups through Rust-optimized implementations.
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/README.md)

> "size": 100000,       "rows": 12,       "wins": 7,       "ties": 3,       "losses": 2,
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/artifacts/latest/benchmark_vs_talib.json)

> "median_speedup": 1.1748,
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/artifacts/latest/benchmark_vs_talib.json)

> | SMA | 256 | 327 | 425 | 798 | 338 | 856 |
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/README.md)

> | KAMA | 992 | 369 | 140751 | N/A | 367 | 2501 |
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/README.md)

> | CORREL | 4277 | 413 | N/A | N/A | N/A | N/A |
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/README.md)

> **TA-Lib** and **Tulipy** (C extensions) are strong; ferro-ta is competitive and avoids native dependencies.
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/README.md)

> *Apple M3 Max, Python 3.13; 273 passed, 121 skipped (unsupported = N/A).
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/README.md)

> "cpu_model": "Apple M3 Max",
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/artifacts/latest/benchmark_vs_talib.json)

> release: 1.91.1
>
> — [github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa2…](https://github.com/pratikbhadane24/ferro-ta/blob/d79f1e642e0d57abd3083c8fa22b0f7a73acb62e/benchmarks/artifacts/latest/benchmark_vs_talib.json)

</details>
