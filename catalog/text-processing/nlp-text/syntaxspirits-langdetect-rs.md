# langdetect-rs (bit-identical Rust port of Python's langdetect)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟢 active

> A Rust port of langdetect that reproduces its random walk bit for bit, about 40-52x faster per text and around 300x with the multi-core batch API.

| | |
|---|---|
| **Beats** | langdetect 1.0.9 (pure Python) |
| **Claimed result** | ms per text, langdetect vs langdetect-rs loop / batch: papluca 1.452 vs 0.0365 / 0.0059 (39.8× / 245.9×); WiLI-2018 3.455 vs 0.0786 / 0.0118 (44.0× / 292.7×); with seed 0 up to 52.2× loop and 314.7× batch. Start-up plus one detection 244 ms vs 74 ms |
| **Workload** | Language detection of 2,000 sampled texts from each of WiLI-2018 (235 languages, 364 characters on average) and papluca/language-identification (20 languages, 111 characters), with and without a fixed seed |
| **Metric** | ms per text, best of three runs (two for langdetect) |
| **Hardware** | Apple M1 Pro, 8 cores |
| **OS** | macOS 14.5 |
| **Toolchain** | CPython 3.13.9; langdetect 1.0.9, langdetect-rs 0.1.0 |
| **Last commit** | 2026-11-15 |
| **Platforms** | CPython 3.9-3.15 and free-threaded 3.14 wheels; also a Rust crate (langdetect) |
| **Install** | pip install langdetect-rs |
| **Links** | [repository](https://github.com/SyntaxSpirits/langdetect-rs) · [documentation](https://pypi.org/project/langdetect-rs/) · [benchmark](https://github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433a22bcc9c8b3a88cf4/BENCHMARKS.md) |

## Verdict

On 2,000 texts each from WiLI-2018 and papluca, one detect() call takes 0.0365-0.0786 ms against 1.452-3.455 ms for langdetect (39.8-52.2x), and the batch API on 8 cores is 245.9-314.7x faster, with the full probability vector identical on all 127,500 test texts across four CPython versions.

**Why tier A:** First-party, but the machine, OS, CPython and package versions, datasets, sampling seed and run counts are stated, and the comparison and parity scripts plus raw JSON results are committed.

## Use it when

- Pipelines that depend on langdetect's exact output, such as unstructured or IFEval checks, and spend time in detection

## Skip it when

- You are free to change detector; other detectors give different answers and may suit you better

## How it is fast

The same n-gram random walk, Mersenne Twister and floating-point operations run in compiled Rust with profiles loaded once, instead of langdetect's pure-Python loop and 55 JSON profiles read at import; the batch API releases the GIL and uses every core.

## What it costs

- Native wheels instead of pure Python

## Problems with the evidence

- One Apple machine; batch figures use all 8 cores
- Measured on langdetect-rs 0.1.0

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> ## Apple M1 Pro, 8 cores, macOS 14.5, CPython 3.13.9, langdetect-rs 0.1.0
>
> — [github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433…](https://github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433a22bcc9c8b3a88cf4/BENCHMARKS.md)

> Each figure is the best of three runs (two for `langdetect`), in milliseconds per text.
>
> — [github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433…](https://github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433a22bcc9c8b3a88cf4/BENCHMARKS.md)

> | papluca | none | 1.452 | 0.0365 | 0.0059 | 39.8× | 245.9× | | WiLI-2018 | none | 3.455 | 0.0786 | 0.0118 | 44.0× | 292.7× | | papluca | 0 | 1.465 | 0.0285 | 0.0047 | 51.3× | 314.7× | | WiLI-2018 | 0 | 3.446 | 0.0660 | 0.0116 | 52.2× | 296.8× |
>
> — [github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433…](https://github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433a22bcc9c8b3a88cf4/BENCHMARKS.md)

> Starting Python, importing the package and detecting one text takes 244 ms with `langdetect`, which reads 55 JSON profiles, and 74 ms with `langdetect-rs`.
>
> — [github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433…](https://github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433a22bcc9c8b3a88cf4/BENCHMARKS.md)

> | 3.13.9 | 127,500 | 0 |
>
> — [github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433…](https://github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433a22bcc9c8b3a88cf4/BENCHMARKS.md)

> `langdetect` is pure Python and has not had a release since 2021
>
> — [github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433…](https://github.com/SyntaxSpirits/langdetect-rs/blob/fc7b2380efd25b305fa0433a22bcc9c8b3a88cf4/README.md)

</details>
