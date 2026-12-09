# json2xml (JSON to XML for Python, optional Rust extension)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Python with an optional Rust (PyO3) serializer, json2xml_rs` · `Apache-2.0` · 🟢 active

> JSON-to-XML converter for Python whose optional Rust backend was 3.7-14.4x faster than its pure-Python path in the latest dated run, not the 57-129x the README headlines.

| | |
|---|---|
| **Beats** | json2xml's own pure-Python dicttoxml path (the package's fallback when the json2xml_rs extension is absent) |
| **Claimed result** | README (Apple Silicon, macOS 26.4.1, Python 3.14.4, April 2026): pure Python vs Rust extension 31.49µs vs 0.55µs (56.8x) on 47 bytes, 1.69ms vs 16.15µs (105.0x) on 3.2 KB, 17.97ms vs 168.21µs (106.8x) on 32 KB, 183.33ms vs 1.42ms (129.0x) on 323 KB; '57-129x faster'. BENCHMARKS.md (May 27, 2026): 3.19µs vs 0.86µs (3.7x), 214.83µs vs 18.41µs (11.7x), 2.07ms vs 175.46µs (11.8x), 21.20ms vs 1.48ms (14.4x) |
| **Workload** | Converting generated JSON documents (47 bytes, 10, 100 and 1,000 nested records) and a 2 KB real-world file to XML through the Python API, pure-Python backend vs the PyO3 extension; Go and Zig CLIs were timed alongside. |
| **Metric** | time per conversion |
| **Hardware** | Apple Silicon (arm64), model not stated |
| **OS** | macOS 26.4.1 (README run); macOS 26.5 (BENCHMARKS.md run) |
| **Toolchain** | CPython 3.14.4; json2xml_rs 1.0.0 built with lto = true, codegen-units = 1, opt-level 3 (rustc version not stated) |
| **Measured** | 2026-05-27 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Rust wheels for Linux x86_64/aarch64, macOS x86_64/arm64 and Windows x86_64; pure Python elsewhere |
| **Install** | pip install json2xml (Rust backend via json2xml.dicttoxml_fast) |
| **Links** | [repository](https://github.com/vinitkumar/json2xml) · [documentation](https://json2xml.readthedocs.io/) · [benchmark](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md) |

## Verdict

The README advertises the Rust extension as '57-129x faster' than pure Python from an April 2026 run, but the dated May 27, 2026 run in BENCHMARKS.md, on the same kind of machine and the same test cases, has 3.7x-14.4x. The pure-Python times in the later run are about 9-10x lower (31.49 µs vs 3.19 µs on the small case), so the headline mostly reflects a slower baseline that no longer matches.

**Why tier C:** First-party; the benchmark scripts are in the repository and the Python and macOS versions are stated, but the machine is given only as 'Apple Silicon (arm64)' and the two published runs disagree by an order of magnitude.

## Use it when

- You convert many or large JSON documents to XML in-process; the gap grew with size in both runs
- You use only the features the Rust backend supports (no xpath_format, namespaces or custom item_func)

## Skip it when

- You need xpath_format, xml_namespaces or a custom item_func: those fall back to pure Python
- You convert small documents occasionally: at 47 bytes the later run measured 3.19 µs vs 0.86 µs

## How it is fast

The Rust extension walks the decoded Python dict/list tree once and writes escaped XML straight into a byte buffer, instead of the Python dicttoxml path building and joining many small strings per element.

## What it costs

- Two backends with different feature coverage; unsupported options silently take the slow path
- Native wheels for the fast path

## Problems with the evidence

- The README's 56.8x-129.0x table and the later BENCHMARKS.md 3.7x-14.4x table cover the same cases; the README still calls its run 'the latest benchmark'
- Single unnamed Apple Silicon machine, first-party
- An August 2026 hardening change also altered the pure-Python wrapper's speed (74-80% faster by default), so baseline timings keep moving

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Comprehensive benchmarks comparing all implementations (Apple Silicon, macOS 26.4.1, Python 3.14.4, April 2026):
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/README.rst)

>    * - **Small JSON** (47 bytes)      - 31.49µs      - 0.55µs      - **56.8x**    * - **Medium JSON** (3.2 KB)      - 1.69ms      - 16.15µs      - **105.0x**    * - **Large JSON** (32 KB)      - 17.97ms      - 168.21µs      - **106.8x**    * - **Very Large JSON** (323 KB)      - 183.33ms      - 1.42ms      - **129.0x**
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/README.rst)

> The Rust extension provides **57-129x faster** conversion compared to pure Python in the latest benchmark.
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/README.rst)

> - **Machine**: Apple Silicon (arm64) - **OS**: macOS 26.5 (Darwin 25.5.0) - **Python**: 3.14.4 - **Date**: May 27, 2026
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Small (47B) | 3.19µs | 0.86µs | 6.05ms | 3.08ms |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Medium (3.2KB) | 214.83µs | 18.41µs | 5.85ms | 3.12ms |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Large (32KB) | 2.07ms | 175.46µs | 5.89ms | 3.73ms |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Very Large (323KB) | 21.20ms | 1.48ms | 6.82ms | 7.82ms |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Small (47B) | **3.7x** | 0.0x* | 0.0x* |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Medium (3.2KB) | **11.7x** | 0.0x* | 0.1x* |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Large (32KB) | **11.8x** | 0.4x* | 0.6x* |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | Very Large (323KB) | **14.4x** | **3.1x** | **2.7x** |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

> | 1,000 records | Default | 86.79ms | 17.44ms | **79.9% faster** |
>
> — [github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c…](https://github.com/vinitkumar/json2xml/blob/a9c9d77b35aa8c7f97520ed94c4dd2c40d0500fe/BENCHMARKS.md)

</details>
