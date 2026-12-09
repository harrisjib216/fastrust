# syllarust (English syllable counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> CMU-dictionary syllable counter with Python bindings: 200x the Python regex estimator by lookup, 2-3x on the same heuristic.

| | |
|---|---|
| **Beats** | The Python syllables package (python-syllables' syllables.estimate regex heuristic) |
| **Claimed result** | From Python: try_syllable_count ~0.07–0.09 µs and syllable_count ~0.07–1.0 µs vs Python syllables.estimate ~13–19 µs (README: up to 200× faster); same regex heuristic ported: ~5–8 µs vs ~13–19 µs |
| **Workload** | Counting syllables in English words, called per word from Python through PyO3 |
| **Metric** | time per call |
| **Hardware** | Apple Silicon |
| **Last commit** | 2026-03-31 |
| **Platforms** | Any Rust target; Python wheels via maturin |
| **Install** | cargo add syllarust (pip install syllarust) |
| **Links** | [repository](https://github.com/cyalen/syllarust) · [documentation](https://docs.rs/syllarust) · [benchmark](https://github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f645f8e26/README.md) |

## Verdict

The 'up to 200x' compares an O(1) lookup in the embedded CMU dictionary with Python's regex estimator, i.e. a different algorithm (and a more accurate one). The like-for-like port of the same regex heuristic is ~5-8 µs per call against ~13-19 µs, roughly 2-3x (derived from page data). The dictionary path is the real gain, and it applies only to words in the CMU dictionary.

**Why tier C:** First-party; the Python comparison script and Criterion benches are public, but only "Apple Silicon" is stated, with no versions.

## Use it when

- Readability scoring or poetry analysis over large English corpora from Python

## Skip it when

- Mostly out-of-dictionary words (names, jargon): those take the regex path, only ~2-3x faster

## How it is fast

Embeds the ~134k-entry CMU Pronouncing Dictionary at compile time for O(1) lookups, falling back to a Rust port of the python-syllables regex only for unknown words.

## What it costs

- Embedded dictionary enlarges the binary

## Problems with the evidence

- The headline compares dictionary lookup with a regex estimator
- Only "Apple Silicon" given as hardware

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | Python `syllables.estimate` | ~13–19 µs | | Rust `syllable_estimate` (regex, deprecated) | ~5–8 µs | | Rust `syllable_count` (CMU dict + fallback) | ~0.07–1.0 µs | | Rust `try_syllable_count` (CMU dict only) | ~0.07–0.09 µs |
>
> — [github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f64…](https://github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f645f8e26/README.md)

> `syllable_count` is up to **200× faster** than Python's estimator when called from Python.
>
> — [github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f64…](https://github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f645f8e26/README.md)

> Syllable counts are sourced from the [CMU Pronouncing Dictionary](http://www.speech.cs.cmu.edu/cgi-bin/cmudict) (~134k entries), embedded at compile time and queried in O(1). Words not found in the dictionary fall back to a regex heuristic ported from [python-syllables](https://github.com/prosegrinder/python-syllables).
>
> — [github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f64…](https://github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f645f8e26/README.md)

> ### Native Rust (criterion, 10-word batch, Apple Silicon)
>
> — [github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f64…](https://github.com/cyalen/syllarust/blob/644ae98b7deb3fda4e1ba26e6131a49f645f8e26/README.md)

</details>
