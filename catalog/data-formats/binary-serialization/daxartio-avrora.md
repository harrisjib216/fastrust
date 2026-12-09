# avrora (Avro decoding for Python via Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> Rust Avro decoder for Python that is 1.42x slower than fastavro by its own benchmark; faster only than pure-Python avro.

| | |
|---|---|
| **Beats** | fastavro (Cython); the pure-Python avro package also measured |
| **Claimed result** | Mean µs per decode: fastavro 49.3465, avrora 69.9389 (1.42), avro 275.1037; with schema fastavro 136.2530 vs avrora 180.3059 |
| **Workload** | Decoding a single-record Avro container file from bytes |
| **Metric** | Mean microseconds per call |
| **Last commit** | 2025-06-20 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install avrora |
| **Links** | [repository](https://github.com/daxartio/avrora) · [documentation](https://pypi.org/project/avrora/) · [benchmark](https://github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c56ff0/README.md#benches) |

## Verdict

The project says so itself: it is not faster than fastavro. Reading one Avro record takes 69.9389 µs mean against fastavro's 49.3465 µs (1.42x slower), and 180.3059 vs 136.2530 µs with a schema supplied. It beats only the pure-Python avro package (275.1037 µs). A Rust binding does not automatically beat a mature Cython implementation when per-call conversion into Python objects dominates.

**Why tier C:** First-party pytest-benchmark output with the script public; no hardware or versions.

## Skip it when

- Use fastavro for speed

## How it is fast

Decoding runs in Rust, which beats the pure-Python avro package, but building the resulting Python objects costs more than fastavro's Cython path.

## What it costs

- Smaller API than fastavro

## Problems with the evidence

- Single-record benchmark

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> It is not faster than fastavro so far.
>
> — [github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c…](https://github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c56ff0/README.md)

> test_fastavro                  44.7170 (1.0)      204.2050 (1.0)       49.3465 (1.0)
>
> — [github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c…](https://github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c56ff0/README.md)

> test_avrora                    66.1640 (1.48)     390.8830 (1.91)      69.9389 (1.42)
>
> — [github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c…](https://github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c56ff0/README.md)

> test_fastavro_with_schema     123.0540 (2.75)     397.6430 (1.95)     136.2530 (2.76)
>
> — [github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c…](https://github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c56ff0/README.md)

> test_avrora_with_schema       170.7030 (3.82)     457.7960 (2.24)     180.3059 (3.65)
>
> — [github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c…](https://github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c56ff0/README.md)

> test_avro                     260.9860 (5.84)     647.6290 (3.17)     275.1037 (5.57)
>
> — [github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c…](https://github.com/daxartio/avrora/blob/2aae54e29bbbba88cbd5f3250d066c69d1c56ff0/README.md)

</details>
