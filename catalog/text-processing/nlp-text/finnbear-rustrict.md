# rustrict (profanity filter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Evasion-resistant profanity filter; on 100,000 texts it ran in 6s vs 13s for censor and 29s for stfu, with the best recall of the three.

| | |
|---|---|
| **Beats** | The censor crate 0.3 (kaikalii/censor), a word-list profanity filter; stfu was also measured |
| **Claimed result** | First 100,000 items of the profanity-check clean_data.csv, one core of an AMD Ryzen AI Max+ 395: rustrict 6s, censor 13s, stfu 29s; accuracy 80.01% vs 76.16% vs 91.74%, positive accuracy 94.07% vs 72.76% vs 77.69%. The README also gives 3 MB/s in release mode and 100 KB/s in debug mode. That is 2.2x faster than censor and 4.8x faster than stfu (derived from page data). |
| **Workload** | Classifying 100,000 short user-generated texts from the profanity-check training set as profane or clean |
| **Metric** | total time (s) and accuracy (%) |
| **Hardware** | AMD Ryzen AI Max+ 395 (one core, Balanced power mode) |
| **Toolchain** | cargo test --release (make compare); rustc version not stated |
| **Measured** | 2026-08 |
| **Last commit** | 2026-08-15 |
| **Platforms** | Any Rust target, including wasm (used in the browser game Mk48.io) |
| **Install** | cargo add rustrict |
| **Links** | [repository](https://github.com/finnbear/rustrict) · [documentation](https://docs.rs/rustrict) · [benchmark](https://github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55939b779/README.md) |

## Verdict

On the first 100,000 items of the profanity-check dataset, on one core, rustrict took 6s against censor's 13s and stfu's 29s, while detecting far more profanity than either (94.07% positive accuracy). stfu had better overall and negative accuracy, so rustrict wins on speed and recall, not on everything.

**Why tier C:** First-party comparison run by the repo's own test harness (make compare); the CPU is named but rustc version and crate versions of the competitors are not.

## Use it when

- You filter chat or usernames in a game or community app and need resistance to evasions like spacing, repeated letters and look-alike Unicode
- You want to censor in place rather than only classify

## Skip it when

- False positives on clean text are your main concern: stfu's negative accuracy was 95.25% vs rustrict's 76.50%
- Your text is mostly not English

## How it is fast

A single O(n) pass over the text with a custom trie of profane words and their alternative spellings (no regex), normalising confusable characters, repeats and spacing as it goes.

## What it costs

- Censoring removes most accents and forces left-to-right text
- Larger embedded word lists than a plain word filter

## Problems with the evidence

- First-party comparison on one dataset, timed on one machine; competitor versions not stated
- The dataset is labelled for a Python classifier and its labels don't match each filter's definition of profanity

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> - 3 MB/s in `release` mode   - 100 KB/s in `debug` mode
>
> — [github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55…](https://github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55939b779/README.md)

> is used as a dataset. Positive accuracy is the percentage of profanity detected as profanity. Negative accuracy is the percentage of clean text detected as clean. Time is benchmarked on one core of a AMD RYZEN AI MAX+ 395 in Balanced mode.
>
> — [github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55…](https://github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55939b779/README.md)

> To compare filters, the first 100,000 items of
>
> — [github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55…](https://github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55939b779/README.md)

> | Crate | Accuracy | Positive Accuracy | Negative Accuracy | Time | |-------|----------|-------------------|-------------------|------| | [rustrict](https://crates.io/crates/rustrict) | 80.01% | 94.07% | 76.50% | 6s | | [censor](https://crates.io/crates/censor) | 76.16% | 72.76% | 77.01% | 13s | | [stfu](https://crates.io/crates/stfu) | 91.74% | 77.69% | 95.25% | 29s |
>
> — [github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55…](https://github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55939b779/README.md)

> compare: 	COMPARE=1 make test
>
> — [github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55…](https://github.com/finnbear/rustrict/blob/136f437b33dbef370e1b37e226fe3aa55939b779/Makefile)

</details>
