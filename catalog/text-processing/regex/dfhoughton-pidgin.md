# pidgin (grammar-generated regexes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Grammar library whose trie-factored regexes are 7-9x faster than a naive anchored alternation but up to 330x slower unanchored, against regex 1.7.

| | |
|---|---|
| **Beats** | A naive alternation regex (foo\|bar\|baz) compiled by the regex crate |
| **Claimed result** | 750-word alternation, bounded: match 1.0029 ms vs 7.3446 ms naive, non-match 151.75 µs vs 1.3434 ms; unbounded: match 14.349 ms vs 159.93 µs naive, non-match 17.577 ms vs 53.637 µs. About 7-9x faster bounded and 90-330x slower unbounded (derived from page data) |
| **Workload** | is_match over 750 matching and 750 non-matching random alphanumeric words against a 750-word alternation, anchored and unanchored |
| **Metric** | time (criterion mean) |
| **Toolchain** | regex 1.7.1, criterion 0.4 (from Cargo.toml at the time) |
| **Measured** | 2023-01 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any |
| **Install** | cargo add pidgin |
| **Links** | [repository](https://github.com/dfhoughton/pidgin) · [documentation](https://docs.rs/pidgin) · [benchmark](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md) |

## Verdict

Its 2018 README said the pidgin-optimized regex beat the naive alternation in every case; after the regex crate improved, the author rewrote the section (January 2023, regex 1.7.1): pidgin still wins for anchored (bounded) patterns, 1.0029 ms vs 7.3446 ms matching and 151.75 µs vs 1.3434 ms not matching, but loses badly when unanchored, 14.349 ms vs 159.93 µs and 17.577 ms vs 53.637 µs. The figures predate regex 1.9's engine rewrite and have not been rerun.

**Why tier C:** First-party criterion suite in the repository; no hardware, OS or toolchain stated with the table.

## Use it when

- You match whole strings (\A...\z) against large word lists and want the grammar structure as well

## Skip it when

- Searching for any of many words inside text: a plain alternation or aho-corasick is far faster
- You only want speed: re-measure on current regex first

## How it is fast

Factors a word list into a trie-shaped pattern (foo|ba[rz]) so an anchored match never revisits alternatives; unanchored, the factored pattern defeats the regex crate's literal prefilters that the plain alternation gets.

## What it costs

- Generated patterns are harder to read than a plain alternation

## Problems with the evidence

- Numbers from regex 1.7.1 (January 2023); regex 1.9 replaced the matching engines
- The original 2018 claim (faster in every case) was withdrawn by the author
- No hardware stated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> |✓|✓|✓|**1.0029 ms**|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> | |✓|✓|7.3446 ms|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> |✓| |✓|**151.75 µs**|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> | | |✓|1.3434 ms|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> |✓|✓| |14.349 ms|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> | |✓| |**159.93 µs**|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> |✓| | |17.577 ms|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> | | | |**53.637 µs**|
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> In the unbounded case, the naive regular expression performs better.
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/README.md)

> LazyLock::new(|| WORDS.iter().take(750).cloned().collect::<Vec<_>>());
>
> — [github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0…](https://github.com/dfhoughton/pidgin/blob/691f8c8763666e6815f3feb9b0b626cd0012cf68/benches/regex_comparison.rs)

</details>
