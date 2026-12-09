# textstat-rs (Rust readability metrics, drop-in for Python's textstat)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> textstat's readability formulas in Rust with embedded word lists, typically 3-7x faster on large texts and 10x faster to first result.

| | |
|---|---|
| **Beats** | textstat 0.7.13 (pure Python) |
| **Claimed result** | 100 Wikipedia articles (0.46 MB), steady state: flesch_reading_ease 39.29 vs 149.60 ms (3.81x), dale_chall_readability_score 28.11 vs 186.25 ms (6.63x), smog_index 27.78 vs 207.86 ms (7.48x), mcalpine_eflaw 18.61 vs 42.15 ms (2.26x), linsear_write_formula 0.04 vs 4.16 ms (107.98x); first-call resource load up to 34 ms vs 361 ms |
| **Workload** | One call per readability metric over 100 concatenated Wikipedia articles |
| **Metric** | median of 5 runs, ms |
| **Toolchain** | Python 3.12.4; generated from commit dc1a373 |
| **Measured** | 2026-08-24 |
| **Last commit** | 2026-08-24 |
| **Platforms** | CPython wheels |
| **Install** | pip install textstat-rs |
| **Links** | [repository](https://github.com/czboop/textstat-rs) · [documentation](https://pypi.org/project/textstat-rs/) · [benchmark](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/README.md) |

## Verdict

The method is careful: both libraries are warmed so textstat's ~360 ms first-call resource load is excluded, and textstat gets a fresh process per sample to defeat its lru_cache. On 0.46 MB of Wikipedia text most metrics are 2.3x-7.5x faster. The 107.98x on linsear_write_formula is an outlier on a metric that only scores the first 100 words (0.04 ms vs 4.16 ms) and says little about typical use.

**Why tier C:** First-party; the benchmark harness and commit are public with Python 3.12.4 and textstat 0.7.13 stated, but no hardware is given and the default is 3-5 samples with ~15% run-to-run variance noted.

## Use it when

- Scoring readability over large corpora or many documents
- Short-lived processes that pay textstat's ~360 ms first-call load

## Skip it when

- Scoring a few short texts, where textstat's lru_cache and small inputs make the difference negligible

## How it is fast

Tokenization, syllable counting (CMUdict plus hyphenation dictionaries) and word-list lookups run in Rust over the whole text, and the dictionaries are compiled into the extension so there is no runtime load.

## What it costs

- Scores are checked for parity against textstat on Wikipedia text, but a reimplementation can drift

## Problems with the evidence

- No hardware stated; ~15% run-to-run variance per the bench README
- linsear_write's 108x is an outlier

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> One call per metric over 100 concatenated Wikipedia articles (0.46 MB), median of 5. Both libraries are warmed first, so these are steady-state numbers with lazy resource loading excluded.
>
> — [github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f26…](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/README.md)

> | flesch_reading_ease | 39.29 | 149.60 | 3.81x |
>
> — [github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f26…](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/README.md)

> | dale_chall_readability_score | 28.11 | 186.25 | 6.63x |
>
> — [github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f26…](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/README.md)

> | smog_index | 27.78 | 207.86 | 7.48x | | linsear_write_formula | 0.04 | 4.16 | 107.98x | | mcalpine_eflaw | 18.61 | 42.15 | 2.26x |
>
> — [github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f26…](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/README.md)

> On top of that, the first call in a fresh process pays a one-off load of the syllable and word-list resources: up to 34 ms for `textstat-rs` against 361 ms for `textstat`.
>
> — [github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f26…](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/README.md)

> _Generated from `dc1a373` on 2026-08-24, python 3.12.4 vs textstat 0.7.13._
>
> — [github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f26…](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/README.md)

> Python gets a fresh process per sample, as textstat lru_caches its metric functions and a repeat call on the same text would time as 0ms.
>
> — [github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f26…](https://github.com/czboop/textstat-rs/blob/016964e84f02af5acfaa59a7d3ef2f262e5cd377/bench/README.md)

</details>
