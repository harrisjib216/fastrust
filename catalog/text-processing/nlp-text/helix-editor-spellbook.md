# Spellbook (Hunspell-compatible spellchecker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Rust rewrite of Nuspell that reads Hunspell dictionaries; checks words 1.5x to 15.6x faster than Hunspell in its author's en_US benchmark.

| | |
|---|---|
| **Beats** | Hunspell (C++) through FFI, with the stock en_US dictionary; Nuspell (C++), the code Spellbook ports, measured the same way |
| **Claimed result** | Criterion median per check, en_US, Hunspell vs Nuspell vs Spellbook: earth 197.25 vs 125.89 vs 42.82 ns; 8675,309.0 220.89 vs 112.92 vs 14.14 ns; light-weight-like 4,329.10 vs 1,248.90 vs 779.06 ns; 20000th 3,204.10 vs 656.35 vs 676.08 ns; EARTH 1,430.00 vs 882.94 vs 433.00 ns; unearthed 405.81 vs 521.53 vs 264.98 ns. Against Hunspell 4.6x on a dictionary word, 15.6x on a number, 5.6x on a hyphenated word, 3.3x on an uppercase word and 1.5x on a prefixed and suffixed word; against Nuspell 0.97x on the compound and 1.5x to 8x on the rest (derived from page data) |
| **Workload** | Dictionary::check on single words with the stock en_US Hunspell dictionary: a dictionary word, a number, a hyphenated word, a compound, title- and uppercase forms, and prefixed and suffixed forms. Hunspell and Nuspell are called through FFI with C string literals, so no string conversion is timed. Dictionary loading and suggestion are not measured. |
| **Metric** | time per check (criterion median point estimate) |
| **Measured** | 2026-06-07 |
| **Last commit** | 2026-07-11 |
| **Platforms** | Any Rust target; no_std with alloc, MSRV 1.70; depends only on hashbrown (foldhash by default) |
| **Install** | cargo add spellbook |
| **Links** | [repository](https://github.com/helix-editor/spellbook) · [documentation](https://docs.rs/spellbook) · [benchmark](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/docs/compare.md) |

## Verdict

In the author's June 2026 criterion run, every one of ten check benchmarks is faster than Hunspell, from 1.5x on 'unearthed' to 15.6x on a number, typically 3x to 5x. Against Nuspell, the code it ports, it is level on compound words and 1.5x to 8x faster elsewhere.

**Why tier C:** First-party. The Spellbook benchmarks and the Hunspell and Nuspell FFI benchmarks are public, but the comparison page states no CPU, OS or rustc version for the current numbers.

## Use it when

- Spellchecking in a Rust application (an editor, a linter) with existing Hunspell .aff/.dic dictionaries
- Checking many words where per-word latency and dictionary memory matter
- no_std targets with an allocator

## Skip it when

- You need Hunspell's phonetic suggestions or exact Hunspell behaviour on dictionaries with complex compounding, which the README says may work less well
- You need a stable API: the project calls itself alpha

## How it is fast

The check algorithm is Nuspell's, but the word list is a hashbrown HashTable (SIMD group probing) keyed with foldhash instead of a hand-rolled C++ multimap with std::hash, and stems and flag sets use compact small-string and small-slice representations that cut memory traffic. The author attributes the gap to these choices and to the standard library's memchr and SIMD string routines; Hunspell's own code is not profiled.

## What it costs

- Alpha status: the API, MSRV and dependencies may change
- MPL-2.0, a file-level copyleft licence, rather than MIT/Apache-2.0
- Suggestions follow Nuspell and omit phonetic suggestions

## Problems with the evidence

- First-party numbers with no CPU, OS or compiler stated; the November 2024 version of the table named Rust nightly-2024-08-21 and has Spellbook slower than Hunspell on 'unearth' (539.69 vs 288.74 ns), a gap the 2026 run no longer shows
- Only en_US is compared, a small and simple dictionary; the repository's own benchmarks add fr_FR because its affix table exercises much more of the affix-stripping code
- Only check is compared; dictionary initialization and suggest are not
- In DHAT, Spellbook allocated 2,580,386 bytes in total for one check of en_US against Hunspell's 3,325,493

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> To measure `check`/`spell` we use [Criterion](https://github.com/bheisler/criterion.rs) `cargo bench` benchmarks; the figures below are Criterion's median point estimate.
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/docs/compare.md)

> Note that these use `c"word"` sigils so the benchmark doesn't pay the cost of converting from a Rust string to a C/C++ string. These tests are run against the stock en_US dictionary.
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/docs/compare.md)

> | `breaks`                       | light-weight-like | 4,329.10 ns | 1,248.90 ns | 779.06 ns | | `compound_word`                | 20000th           | 3,204.10 ns |   656.35 ns | 676.08 ns | | `in_dictionary_word`           | earth             |   197.25 ns |   125.89 ns |  42.82 ns | | `incorrect_prefix`             | reearth           | 1,161.30 ns |   527.68 ns | 346.36 ns | | `number`          …
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/docs/compare.md)

> Total:     3,325,493 bytes in 90,736 blocks
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/docs/compare.md)

> Total:     2,580,386 bytes in 44,741 blocks
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/docs/compare.md)

> Nuspell rolls its own hash table type for this while Spellbook uses `hashbrown::HashTable` which has SIMD optimizations for searching.
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/docs/compare.md)

> we use `cargo bench` benchmarks as of Rust nightly-2024-08-21 (arbitrarily)
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> | `word_with_prefix`             | unearth           |   288.74 ns/iter (+/- 7.82)  |   924.66 ns/iter (+/- 35.69) | 539.69 ns/iter (+/- 10.97) |
>
> — [github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1…](https://github.com/helix-editor/spellbook/blob/ca13e830a87a9ae56e948a7e14d1351ef84e2828/docs/compare.md)

> // French has a much larger affix table than en_US, so checking exercises the affix-stripping // machinery far more heavily.
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/benches/check.rs)

> Spellbook should be considered to be in _alpha_.
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/README.md)

> Some dictionaries which use complex compounding directives may work less well.
>
> — [github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c886…](https://github.com/helix-editor/spellbook/blob/119625e5b6fb374e818e2372c8860aa7202e16bb/README.md)

</details>
