# papagan (Rust language detector for 10 languages with Node.js and Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, with PyO3 and napi-rs bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust language detector for 10 languages, 1.5-211x faster per token than Python detectors that cover far more languages, with no JavaScript baseline for its npm package.

| | |
|---|---|
| **Beats** | Python language detectors py3langid, langdetect and lingua-language-detector (all languages enabled); no JavaScript detector is measured |
| **Claimed result** | Darwin arm64, 8 cores, 2026-04-22, median of 7 sweeps, serial loop in ns per token on Tatoeba sentences / Leipzig paragraphs: papagan via Python 949 / 923; py3langid 6 442 / 1 395; langdetect 200 526 / 15 570; lingua (all langs) 106 613 / 30 893; papagan via Node 1 438 / 1 057 (batch 866 / 354). Accuracy on its 10 languages: Tatoeba 99.42 %, FLORES-200 devtest 99.86 % |
| **Workload** | Detecting the language of 5,000 Tatoeba sentences (35k tokens) and Leipzig news paragraphs (87k tokens) one call at a time, and in one batch call |
| **Metric** | nanoseconds per token (lower is better) |
| **Hardware** | Darwin arm64, 8 cores (CPU model not stated) |
| **OS** | macOS |
| **Toolchain** | Release build with all-langs; PyO3 0.28 and napi-rs 3 bindings |
| **Measured** | 2026-04-22 |
| **Last commit** | 2026-04-22 |
| **Platforms** | Rust crate, CPython 3.10+ abi3 wheels, Node.js and Bun native addon |
| **Install** | npm install papagan, pip install papagan, or cargo add papagan |
| **Links** | [repository](https://github.com/suleymanozkeskin/papagan) · [documentation](https://www.npmjs.com/package/papagan) · [benchmark](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md) |

## Verdict

The per-token rates are reproducible and papagan is 1.5-211x faster per token than the three Python detectors in a serial loop, but the comparison is uneven: papagan recognises 10 languages while the competitors run with their full models (dozens of languages), and their accuracy is not measured on the same fixtures. The npm package, the lead distribution, has no JavaScript baseline at all.

**Why tier C:** First-party; benchmark scripts and data fetchers are in the repository and the date is given, but the CPU model, Python and Node versions and competitor versions are not stated.

## Use it when

- Your inputs are only in its 10 languages (de, en, es, fr, it, nl, pl, pt, ru, tr) and you detect at high volume
- You want the same detector from Rust, Python and Node

## Skip it when

- Inputs can be in other languages: it cannot return them
- You need a measured comparison in Node: franc, cld and eld are not benchmarked

## How it is fast

Each token is looked up by binary search in a compile-time table of the top 3k words per enabled language (rank-weighted priors); only misses fall back to character-trigram models stored as compile-time perfect hashes. With 10 languages the tables are small, and batch calls fan out across cores with rayon.

## What it costs

- Language set fixed at compile time; binaries of 3.3-10.5 MB depending on dictionary tier

## Problems with the evidence

- Competitors run with all their languages; restricting lingua to the same 10 languages would change its speed and accuracy
- Competitor accuracy on the same fixtures is not reported
- lingua-language-detector's Python package is itself a Rust extension
- The Tatoeba fixture is close to papagan's OpenSubtitles training data

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured on Darwin arm64, 2026-04-22, all-langs release build, 8 cores. Median of 7 full-sweep iterations per cell.
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> | Python | papagan | 35k | 222 KB | **32.94** | **949** | **9.67** | **279** | — | | Python | papagan | 87k | 620 KB | **79.94** | **923** | **23.74** | **274** | — | | Python | py3langid | 35k | 222 KB | 223.59 | 6 442 | — | — | — | | Python | py3langid | 87k | 620 KB | 120.81 | 1 395 | — | — | — | | Python | langdetect | 35k | 222 KB | 6 959.25 | 200 526 | — | — | — | | Python | langdetect | 87k…
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> Competitor libraries don't have batch APIs, so their batch columns are empty; the comparison is on `Loop (ns/tok)`.
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> Tatoeba: **4,971 / 5,000 (99.42 %)**.  FLORES-200 devtest: **10,106 / 10,120 (99.86 %)**.
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

> Training corpus: [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords) (OpenSubtitles 2018, MIT licensed).
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/README.md)

>     detector = LanguageDetectorBuilder.from_all_languages().build()
>
> — [github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e…](https://github.com/suleymanozkeskin/papagan/blob/c5c5b59162b8d7dd4ba6fe225e699c43e4d8ab0c/papagan-py/bench/matrix.py)

</details>
