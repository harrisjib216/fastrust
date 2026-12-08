# finl_unicode (grapheme clusters and character categories)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `(MIT OR Apache-2.0) AND Unicode-DFS-2016` · 🟢 active

> Forward grapheme-cluster iterator and character-category lookups; about 2.9x to 5x faster than unicode-segmentation in the author's benchmarks.

| | |
|---|---|
| **Beats** | unicode-segmentation 1.13.3 (str::graphemes(true)) for extended grapheme clusters; the unicode_categories 0.1.1 crate for character categories |
| **Claimed result** | Grapheme clusters, mean of criterion runs in µs (finl_unicode vs unicode-segmentation 1.13.3 vs bstr 1.13.1): Unicode graphemes test text 54.801 vs 220.34 vs 263.05; English 151.47 vs 469.54 vs 343.43; Hindi 85.208 vs 396.49 vs 825.76; Japanese 64.524 vs 319.58 vs 966.19; source code 159.29 vs 460.81 vs 484.42. Categories in ms (finl_unicode vs unicode_categories 0.1.1): Japanese letters 0.26330 vs 6.5904; Czech lowercase 0.07680 vs 0.58744; source code letters 0.02733 vs 1.0652. About 4.0x faster than unicode-segmentation on the Unicode test text, 2.9x on source code and 5.0x on Japanese (derived from page data) |
| **Workload** | Iterating over every extended grapheme cluster of nine texts (the Unicode grapheme break test data, English, Arabic, Hindi, Japanese, Korean, Mandarin, Russian and source code) and counting single-byte clusters; counting letters or lowercase letters in Project Gutenberg texts and neovim source for categories. |
| **Metric** | time (criterion mean) |
| **Hardware** | Apple M3 Max MacBook Pro |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-04 |
| **Platforms** | All Rust targets with std (no no_std support) |
| **Install** | cargo add finl_unicode (categories and grapheme_clusters are default features) |
| **Links** | [repository](https://github.com/dahosek/finl_unicode) · [documentation](https://docs.rs/finl_unicode) · [benchmark](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md) |

## Verdict

The README's October 2026 criterion run against the current unicode-segmentation release shows finl_unicode segmenting grapheme clusters about 2.9x to 5x faster on every one of nine texts, and bstr slower than both on every text but English. Category lookups are 7.6x to 39x faster than unicode_categories, though that crate is a 2016 release rather than anything std ships.

**Why tier C:** First-party criterion benchmarks with public code and texts in the repository and the machine stated (an M3 Max MacBook Pro), but no rustc version or build flags, and no independent run was found.

## Use it when

- Forward iteration over grapheme clusters of large texts, in any script: the README measured 2.9x to 5x over unicode-segmentation
- Code that already walks a Peekable<CharIndices> and occasionally needs the next cluster
- Testing Unicode general categories in bulk, where unicode_categories was 7.6x to 39x slower

## Skip it when

- You need GraphemeCursor, reverse iteration, legacy clusters, or word and sentence segmentation, which only unicode-segmentation provides
- no_std targets
- Simple category tests std already has, such as char::is_alphabetic or char::is_lowercase; std was not part of the comparison

## How it is fast

Each character's grapheme-break property comes from a two-level table: the high bits pick a 256-entry page and the low byte indexes it, so a lookup is two array reads. A fast path skips the cluster state machine for characters with no break-relevant property, which is most characters in ordinary text. Categories use the same two-step table lookup, where unicode_categories uses range checks and binary searches.

## What it costs

- The Peekable<CharIndices> extension returns an owned String per cluster, which the author says underperforms the &str iterator
- Forward iteration only; no cursor or reverse API
- Unicode data tables add to binary size

## Problems with the evidence

- All numbers come from the crate's author, on one Apple Silicon machine; the README notes that the gap has narrowed in some cases as the other crates were updated
- The benchmark closures return nothing, so the cluster count is not passed to black_box; this applies equally to every crate measured
- The categories comparison is against unicode_categories 0.1.1, not std's char methods
- finl_unicode leaves out legacy grapheme clusters, which the author speculates may be the whole reason for the difference

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> I compared against [unicode_segmentation](https://docs.rs/unicode-segmentation/latest/unicode_segmentation/) 1.13.3 (part of the unicode-rs project) and [bstr](https://docs.rs/bstr/latest/bstr/) 1.13.1.
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Unicode graphemes | 54.690/**54.801**/54.918 | 220.05/**220.34**/220.63 | 262.26/**263.05**/263.89 |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Arabic text       | 108.41/**108.87**/109.34 | 315.56/**316.26**/317.00 | 1031.0/**1034.8**/1038.8 |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | English text      | 151.20/**151.47**/151.77 | 468.32/**469.54**/470.85 | 342.28/**343.43**/344.69 |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Hindi text        | 84.608/**85.208**/85.898 | 395.39/**396.49**/397.72 | 823.94/**825.76**/827.68 |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Japanese text     | 64.420/**64.524**/64.631 | 319.04/**319.58**/320.13 | 964.42/**966.19**/968.03 |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Source code       | 159.04/**159.29**/159.57 | 459.64/**460.81**/461.96 | 482.66/**484.42**/486.23 |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> I compared against [unicode_categories](https://docs.rs/unicode_categories/latest/unicode_categories/) 0.1.1. All times are in ms. Smaller is better.
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Japanese text            | 0.26270/**0.26330**/0.26394 | 6.5762/**6.5904**/6.6051    |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Czech text (lowercase)   | 0.07642/**0.07680**/0.07717 | 0.58435/**0.58744**/0.59079 |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> | Source code              | 0.02727/**0.02733**/0.02740 | 1.0621/**1.0652**/1.0687    |
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> I ran three benchmarks to compare the performance of the crates on my M3 Max MacBook Pro.
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> `finl_unicode` uses two-step table lookup to be able to store categories compactly while `unicode_categories` uses a combination of range checks and binary searches on tables
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> it appears that with updates, that difference has narrowed in some cases.
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> There is no equivalent to `unicode_segmentation`’s `GraphemeCursor` as I don’t need that functionality for finl. Reverse iteration over graphemes is not supported, nor do I have plans to support it.
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> the iterator extension returns `Option<String>` rather than `Option<&str>`
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/README.md)

> GP_PAGES[usize::from(GP_TABLE[(c as usize) >> 8])][(c as usize) & 0xff]
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/src/grapheme_clusters.rs)

> // Fast path: a character with no grapheme-break-relevant property at all (the
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/src/grapheme_clusters.rs)

> input.graphemes(true).for_each(
>
> — [github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef55…](https://github.com/dahosek/finl_unicode/blob/383f4851cd7438ad96bbb3260cef5573da51ae6c/benches/grapheme_clusters.rs)

</details>
