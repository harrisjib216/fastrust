# ZSpell (affix-expanding Hunspell-format spellchecker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Spellchecker that expands Hunspell affixes into hash sets at load: 4x to 27x faster checks than Hunspell on en_US, at 25x the memory and no compound support.

| | |
|---|---|
| **Beats** | Hunspell (C++) through FFI with the stock en_US dictionary, measured by Spellbook's author in November 2024 |
| **Claimed result** | Per check on en_US, Hunspell (libtest bench, Rust nightly-2024-08-21) vs ZSpell: earth 212.30 vs 46.86 ns, reearth 1,175.15 vs 62.47 ns, Earth 827.88 vs 50.51 ns, EARTH 1,426.46 vs 52.63 ns, unearth 288.74 vs 54.52 ns, unearthed 448.48 vs 61.13 ns, earthly 236.94 vs 54.94 ns; compounds such as 20000th and numbers are not supported. 4.3x (earthly) to 27x (EARTH) faster than Hunspell, 4.5x on a plain dictionary word (derived from page data) |
| **Workload** | Dictionary check of single words with the stock en_US Hunspell dictionary: a dictionary word, a misspelling with a bad prefix, title- and uppercase forms, and prefixed and suffixed forms. Hunspell is called through FFI with C string literals. |
| **Metric** | time per check (ns/iter, libtest bench) |
| **Toolchain** | Rust nightly-2024-08-21 |
| **Measured** | 2024-11-12 |
| **Last commit** | 2024-07-09 |
| **Platforms** | Any Rust target with std; MSRV 1.65; also a CLI and beta Python bindings |
| **Install** | cargo add zspell |
| **Links** | [repository](https://github.com/pluots/zspell) · [documentation](https://docs.rs/zspell) · [benchmark](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md) |

## Verdict

ZSpell's README says only that it 'tends to outperform other spellcheckers'. The one published comparison, by Spellbook's author, does show near-constant check times of 47 to 63 ns on en_US, 4.3x to 27x faster than Hunspell, but it gets there by expanding every affix at load: 83 MB allocated for en_US against Hunspell's 3.3 MB, no compound or number support, and the Brazilian Portuguese dictionary ran for more than six minutes and 100 GB before being killed.

**Why tier B:** Measured by the author of a competing library (Spellbook), not by ZSpell's authors, with public Hunspell FFI benchmarks and a stated nightly toolchain; no CPU or OS is given and the ZSpell harness is not linked.

## Use it when

- Checking a large corpus against a small, simple dictionary such as en_US where memory is not a concern
- You don't need compound words, numbers or suggestions

## Skip it when

- Dictionaries with many stems and affixes: Spellbook's author killed a pt_BR build after six minutes and more than 100 GB
- You need compound handling (en_US uses it for ordinals such as 20000th) or suggestions
- Memory-constrained environments

## How it is fast

Instead of storing stems and stripping prefixes and suffixes at check time as Hunspell does, ZSpell expands every stem with every allowed affix when the dictionary is built, so a check is a handful of hash-set lookups that short-circuit on the first hit. Check time is nearly constant whatever the word's morphology; the cost moves to dictionary construction and memory.

## What it costs

- About 83 MB allocated in total to check one word with en_US, against about 3.3 MB for Hunspell
- Dictionary construction is slow and grows with the number of affix combinations
- No compound-word handling, number detection or suggestions

## Problems with the evidence

- ZSpell's own README gives no numbers; the figures come from Spellbook's comparison page, written by a competing library's author
- The ZSpell figures date from November 2024 and have not been updated, while the Spellbook and Hunspell rows on the current page were re-measured with criterion in June 2026; the comparison here uses the November 2024 Hunspell rows from the same page
- The suffix case uses 'earthly', which Spellbook's benchmark notes is a literal stem in en_US, so it does not exercise suffix stripping
- No commits since July 2024

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> `zspell` tends to outperform other spellcheckers.
>
> — [github.com/pluots/zspell/blob/497fb8fa7c6a98d879e7541be942efa54242f…](https://github.com/pluots/zspell/blob/497fb8fa7c6a98d879e7541be942efa54242f595/README.md)

> we use `cargo bench` benchmarks as of Rust nightly-2024-08-21 (arbitrarily)
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `in_dictionary_word`           | earth             |   212.30 ns/iter (+/- 3.67)  |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `incorrect_prefix`             | reearth           | 1,175.15 ns/iter (+/- 12.86) |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `titlecase_in_dictionary_word` | Earth             |   827.88 ns/iter (+/- 13.48) |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `uppercase_in_dictionary_word` | EARTH             | 1,426.46 ns/iter (+/- 15.70) |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `word_with_prefix`             | unearth           |   288.74 ns/iter (+/- 7.82)  |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `word_with_prefix_and_suffix`  | unearthed         |   448.48 ns/iter (+/- 9.64)  |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `word_with_suffix`             | earthly           |   236.94 ns/iter (+/- 6.17)  |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `in_dictionary_word`           | earth             |   46.86 ns/iter (+/- 1.35)   | | | `incorrect_prefix`             | reearth           |   62.47 ns/iter (+/- 1.14)   | |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `titlecase_in_dictionary_word` | Earth             |   50.51 ns/iter (+/- 0.42)   | | | `uppercase_in_dictionary_word` | EARTH             |   52.63 ns/iter (+/- 0.46)   | | | `word_with_prefix`             | unearth           |   54.52 ns/iter (+/- 1.84)   | | | `word_with_prefix_and_suffix`  | unearthed         |   61.13 ns/iter (+/- 2.08)   | | | `word_with_suffix`             | earthly      …
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `compound_word`                | 20000th           | N/A                          | ZSpell does not support compounds |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> Total:     83,209,456 bytes in 731,177 blocks
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> Total:     3,325,493 bytes in 90,736 blocks
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> with ZSpell, initialization runs for more than six minutes and consumes more than 100GB of memory before I kill it.
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> (Contrast     // "earthly", which is a literal stem and short-circuits on the wordlist lookup without     // exercising suffixes.)
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/benches/check.rs)

</details>
