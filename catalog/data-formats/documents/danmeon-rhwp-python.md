# rhwp-python (Python bindings to the rhwp HWP/HWPX parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings to edwardkim/rhwp)` · `MIT` · 🟢 active

> Python bindings to the Rust rhwp parser for Korean HWP/HWPX files; the claimed 62x over pyhwp comes from one undocumented run.

| | |
|---|---|
| **Beats** | pyhwp (pure Python HWP5 parser, unmaintained since 2016) |
| **Claimed result** | HWP5 text extraction 96 ms vs 5,980 ms for pyhwp (62x); separately, parallel parsing of 9 files 268 ms on 1 worker vs 67 ms on 8 (4.01x) on an Apple M2 |
| **Workload** | Text extraction from an HWP5 (Hangul Word Processor) document |
| **Metric** | Wall time |
| **Hardware** | Not stated for the pyhwp comparison (Apple M2 for the thread-scaling table) |
| **Last commit** | 2026-07-07 |
| **Platforms** | abi3 wheels for CPython 3.10+ |
| **Install** | pip install rhwp-python |
| **Links** | [repository](https://github.com/danmeon/rhwp-python) · [documentation](https://pypi.org/project/rhwp-python/) · [benchmark](https://github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f6484aaffad3/README_EN.md) |

## Verdict

The 62x (96 ms vs 5,980 ms) for HWP5 text extraction is a single 'sandbox benchmark' with no file named, no script in the repository and no hardware or versions, so it cannot be reproduced. A pure-Python parser being an order of magnitude slower is plausible, but the figure rests on one unspecified run. The README's other table (4.01x with 8 threads on an Apple M2) measures rhwp against itself, not against pyhwp.

**Why tier D:** One first-party figure with no benchmark code, input or environment for the pyhwp comparison.

## Use it when

- You need text or rendering from HWPX files, which pyhwp cannot read
- Bulk HWP ingestion for RAG pipelines (a LangChain loader is included)

## Skip it when

- You need an official package: this is an unofficial community binding of edwardkim/rhwp

## How it is fast

Parsing runs in compiled Rust and releases the GIL, so threads can parse several documents at once; pyhwp parses HWP5 in pure Python.

## What it costs

- Unofficial binding; core bugs go upstream to rhwp

## Problems with the evidence

- No script, file or hardware for the pyhwp comparison

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **62× faster** than `pyhwp` on HWP5 text extraction (96 ms vs 5,980 ms, sandbox benchmark).
>
> — [github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f64…](https://github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f6484aaffad3/README_EN.md)

> The major Python alternative `pyhwp` supports only HWP5 and has been   unmaintained since 2016.
>
> — [github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f64…](https://github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f6484aaffad3/README_EN.md)

> Apple M2 (8 코어) release 빌드.
>
> — [github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f64…](https://github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f6484aaffad3/README.md)

> | 1       | 268 ms     | 1.00× (기준)      |
>
> — [github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f64…](https://github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f6484aaffad3/README.md)

> | 8       | 67 ms      | **4.01×**         |
>
> — [github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f64…](https://github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f6484aaffad3/README.md)

> 워크로드: 9 개 파일
>
> — [github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f64…](https://github.com/danmeon/rhwp-python/blob/d9b009c83edef34172a57a1306f6f6484aaffad3/README.md)

</details>
