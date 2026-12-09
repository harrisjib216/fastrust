# CodecCat (character-encoding detection in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3/maturin)` · `MIT` · 🟢 active

> Rust-backed encoding detector for Python; lower total CPU and tail latency than chardet, but slower typical latency and slightly lower decode accuracy.

| | |
|---|---|
| **Beats** | chardet and charset-normalizer |
| **Claimed result** | Total CPU time 779 ms vs 1,008 ms (chardet) and 1,205 ms (charset-normalizer); p50 latency 0.94–1.04 ms vs 0.49–0.83 ms for chardet (slower); p95 latency 1.38–1.65 ms vs 3.23–3.86 ms; about 1.3x less total CPU than chardet (derived from page data) |
| **Workload** | Detecting and decoding 843 text samples across five fixed test sets |
| **Metric** | Total CPU time and per-sample latency percentiles |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Python 3.12 |
| **Last commit** | 2026-11-08 |
| **Platforms** | PyPI wheels (Python 3.10+) |
| **Install** | pip install codeccat |
| **Links** | [repository](https://github.com/Johnny-Kao/CodecCat) · [documentation](https://pypi.org/project/codeccat/) · [benchmark](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/docs/BENCHMARKS.md) |

## Verdict

The README is candid that this is not a clear speed win. On 843 samples CodecCat used 779 ms total CPU against chardet's 1,008 ms (about 1.3x, derived) and charset-normalizer's 1,205 ms, and its p95 latency was lower. But chardet's typical (p50) latency was better, 0.49–0.83 ms against 0.94–1.04 ms, and chardet decoded slightly more samples correctly. The numbers come from a shared CI runner, and the author warns that small timing differences are not statistically meaningful.

**Why tier C:** First-party CI benchmark with stated OS and Python version, public scripts and workflow, but on a shared runner with no hardware details.

## Use it when

- You care about tail latency on hard inputs and exact encoding names more than median latency

## Skip it when

- Typical per-file latency or best decode accuracy matter: chardet was ahead on both in the author's tests

## How it is fast

Detection runs a compiled model in a native Rust extension instead of chardet's pure-Python probers, which mainly cuts the slow tail cases.

## What it costs

- Higher peak RAM (66–69 MiB vs 61–64 MiB for chardet)

## Problems with the evidence

- Benchmark includes 633 samples from the model's training source
- Shared CI runner; the author warns small timing differences are not significant

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | Total CPU time | **779 ms** | 1,008 ms | 1,205 ms |
>
> — [github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4…](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/README.md)

> | Typical latency (p50 range) | 0.94–1.04 ms | **0.49–0.83 ms** | 0.85–1.16 ms |
>
> — [github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4…](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/README.md)

> | Slower-case latency (p95 range) | **1.38–1.65 ms** | 3.23–3.86 ms | 3.55–5.15 ms |
>
> — [github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4…](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/README.md)

> CodecCat v0.1.0 was compared with `chardet` and `charset-normalizer` using the same 843 text samples across five fixed test sets on Ubuntu 24.04 / Python 3.12.
>
> — [github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4…](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/README.md)

> These measurements were collected on a shared CI runner. Small timing differences should not be interpreted as statistical guarantees.
>
> — [github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4…](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/README.md)

> The 843-sample benchmark above includes **633 samples from the model's training source**
>
> — [github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4…](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/README.md)

> | Peak RAM | 66–69 MiB | 61–64 MiB | **40–44 MiB** |
>
> — [github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4…](https://github.com/Johnny-Kao/CodecCat/blob/25708680f74aff3f32f5967fbae72d4f0c412448/README.md)

</details>
