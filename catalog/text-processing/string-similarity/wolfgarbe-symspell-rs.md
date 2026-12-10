# symspell_rs (SymSpell spelling correction and bit-parallel OSA distance)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust SymSpell from its original author; its bounded bit-parallel OSA distance is about 11x faster than strsim's osa_distance on misspelled words, though not like for like.

| | |
|---|---|
| **Beats** | strsim 0.11.1 osa_distance (optimal string alignment, the restricted Damerau-Levenshtein distance) |
| **Claimed result** | Per call on misspelled and correct English word pairs, strsim v0.11.1 osa_distance vs SymSpell v7.0.1 damerau_levenshtein_osa: 169 ns vs 14 ns (11.89×) at maximum edit distance 1, 180 ns vs 16 ns (11.28×) at 2, 181 ns vs 17 ns (10.22×) at 3. Against its own v6.8.4 dynamic-programming OSA, 12.18× to 10.04×; the multi-word block fallback is 21 to 27 ns. Lookups average 2.8× faster than v6.8.4 |
| **Workload** | Edit distance between each misspelled word and its correct form for the first 1,000 unique words of Norvig's big.txt, each with 0 to min(length/2, 4) random edits, at maximum edit distance 1, 2 and 3; strsim's osa_distance computes the full distance and the result is discarded when above the maximum. |
| **Metric** | average latency per distance call (ns) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-29 |
| **Platforms** | Any Rust target with std; MSRV 1.91, edition 2024 |
| **Install** | cargo add symspell_rs |
| **Links** | [repository](https://github.com/wolfgarbe/symspell_rs) · [documentation](https://docs.rs/symspell_rs) · [benchmark](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/benches/results/RESULTS.md) |

## Verdict

The October 2026 benchmark has the crate's standalone damerau_levenshtein_osa 10.2x to 11.9x faster than strsim's osa_distance on misspelled English words, but the two don't do the same work: SymSpell's function is bounded by a maximum distance, returns early when the lengths differ by more than that bound and works on bytes for ASCII, while strsim computes the full distance over chars. That is SymSpell's use case, but not a drop-in measurement of osa_distance. The README's headline speedups over Norvig's algorithm and BK-trees come from older C# benchmarks.

**Why tier C:** First-party; the benchmark code and test data are in the repository, but no CPU, OS or rustc version is stated.

## Use it when

- Spelling correction or fuzzy lookup of words against a large dictionary
- You only need to know whether two strings are within a small OSA distance, not the exact distance beyond it

## Skip it when

- You need the exact OSA distance for arbitrary pairs: strsim's osa_distance or rapidfuzz's OSA compute it without a bound
- Memory is tight: the symmetric-delete index for the 500,000-word dictionary at edit distance 3 and prefix length 7 still takes 436 MiB

## How it is fast

damerau_levenshtein_osa uses Hyyrö's 2003 bit-parallel OSA algorithm, which processes up to 64 characters of one string per machine-word operation, plus a multi-word block version for longer strings. It strips common prefixes and suffixes, rejects pairs whose length difference already exceeds the maximum distance, and takes a byte path for ASCII. strsim's osa_distance fills the full dynamic-programming table over chars. For spelling correction itself, the symmetric-delete index precomputes deletions of dictionary words so that a lookup needs few distance calls at all.

## What it costs

- The symmetric-delete index trades memory and build time for lookup speed
- v7 changed the internal storage, so serialized dictionaries from earlier versions are not compatible

## Problems with the evidence

- Not like for like: SymSpell's function takes the maximum distance as a bound and returns early, strsim's computes the full distance and is filtered afterwards, which is why strsim's time barely changes with the bound
- The inputs are short English words (at most four edits), so the bit-parallel algorithm always fits in one machine word
- No hardware or compiler is stated
- The README's '1 million times faster' than Norvig's algorithm and '1,870 times faster' than BK-trees come from earlier benchmarks of the C# implementation against C# baselines, not from this crate
- The 2.8× lookup speedup compares the crate with its own previous release, not with another library
- The competing SymSpellCppPy project benchmarked symspell_rs 7.0.1 in its docs (one pinned Ryzen 9 9900X core, rustc 1.100 with LTO, medians of seven rounds, edit distance 2): 1,000 noisy lookups took 2.07 ms against 5.27 ms for SymSpellCppPy called from Python and 39.30 ms for pure-Python symspellpy 6.10.2, and one spelling correction 0.502 µs against 1.93 µs; this tests whole lookups, not the OSA distance against strsim, and the C++ side includes Python binding overhead.

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> | max edit distance | [strsim v0.11.1](https://github.com/rapidfuzz/strsim-rs) osa_distance | [SymSpell v7.0.1](https://github.com/wolfgarbe/symspell_rs/) damerau_levenshtein_osa | speedup | |---:|---:|---:|---:| | 1 | 169 ns | 14 ns | 11.89× | | 2 | 180 ns | 16 ns | 11.28× | | 3 | 181 ns | 17 ns | 10.22× |
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/benches/results/RESULTS.md)

> | 1 | 173 ns | 14 ns | 12.18× | | 2 | 170 ns | 16 ns | 10.63× | | 3 | 178 ns | 17 ns | 10.04× |
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/benches/results/RESULTS.md)

> | 1 | 173 ns | 21 ns | 7.99× | | 2 | 170 ns | 27 ns | 6.17× | | 3 | 178 ns | 26 ns | 6.67× |
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/benches/results/RESULTS.md)

> strsim v0.11.1 **osa_distance** uses a vanilla implementation of the Damerau-Levenshtein algorithm.
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/benches/results/RESULTS.md)

> For each word a random number of edits in the range 0..Min(word.length/2 , 4) is chosen.
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/benches/results/RESULTS.md)

> All 81 lookup experiments are faster, by a geometric mean of 2.8× (range 1.5× to 5.9×).
>
> — [seekstorm.com/blog/symspell_rs-3x-faster-lookup-40-less-memory-11x-…](https://seekstorm.com/blog/symspell_rs-3x-faster-lookup-40-less-memory-11x-faster-levenshtein/)

> Largest example, 500k dictionary, prefix 7, edit distance 3: resident memory 874 MiB → 436 MiB
>
> — [seekstorm.com/blog/symspell_rs-3x-faster-lookup-40-less-memory-11x-…](https://seekstorm.com/blog/symspell_rs-3x-faster-lookup-40-less-memory-11x-faster-levenshtein/)

> Serialized dictionaries from previous versions ( serde feature) are not compatible.
>
> — [seekstorm.com/blog/symspell_rs-3x-faster-lookup-40-less-memory-11x-…](https://seekstorm.com/blog/symspell_rs-3x-faster-lookup-40-less-memory-11x-faster-levenshtein/)

> let result =                     osa_distance(&test_entry.misspelled_string, &test_entry.correct_string);                 if result <= max_edit_distance {
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/benches/basic.rs)

> pub fn damerau_levenshtein_osa(s1: &str, s2: &str, k: usize) -> Option<usize> {     if s1.is_ascii() && s2.is_ascii() {         let (mut a, mut b) = (s1.as_bytes(), s2.as_bytes());         if a.len().abs_diff(b.len()) > k {             return None;         }
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/src/symspell.rs)

> **1,870 times faster than [BK-tree](https://en.wikipedia.org/wiki/BK-tree)**
>
> — [github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24…](https://github.com/wolfgarbe/symspell_rs/blob/62131c2ca5bfd7fe8432e28b17b24dd98d959ee0/README.md)

> I compared three C# implementations of the BK-Tree
>
> — [seekstorm.com/blog/symspell-vs-bk-tree/](https://seekstorm.com/blog/symspell-vs-bk-tree/)

> All runs used the same English unigram and bigram files in this repository, the same 1,000 noisy queries, a dictionary edit distance of 2, and a prefix length of 7. Values are medians of seven rounds on one pinned AMD Ryzen 9 9900X core on Linux x86-64. The Python runs used CPython 3.13.15. Rust used rustc 1.100.0 in release mode with link-time optimization.
>
> — [github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca…](https://github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca70eeb6aaab/docs/source/benchmarks.rst)

> * - Spelling correction      - 1.93 µs      - 0.502 µs      - 0.496 µs
>
> — [github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca…](https://github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca70eeb6aaab/docs/source/benchmarks.rst)

> * - 1,000 noisy queries      - 5.27 ms      - 2.07 ms      - 2.01 ms
>
> — [github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca…](https://github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca70eeb6aaab/docs/source/benchmarks.rst)

> * - 1,000 noisy queries      - 5.27 ms      - 39.30 ms      - 19.28 ms
>
> — [github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca…](https://github.com/viig99/SymSpellCppPy/blob/533614d95b942345395ed2cd7ee1ca70eeb6aaab/docs/source/benchmarks.rst)

</details>
