# wildmatch (? and * wildcard matching)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A dependency-free ? and * wildcard matcher, 2.5-4.6x faster than glob at matching a string; its 20-50x lead over regex comes from benchmarking regex with its perf features off.

| | |
|---|---|
| **Beats** | glob 0.3 Pattern (and regex 1.10 / regex-lite 0.1 as shown in the same table) |
| **Claimed result** | wildmatch vs regex vs glob vs regex_lite: matching/text 186 ns vs 4,065 ns vs 456 ns vs 6,097 ns; matching/complex 310 ns vs 16,085 ns vs 1,426 ns vs 3,773 ns; compiling/text 462 ns vs 39,714 ns vs 1,470 ns vs 13,210 ns; compiling/complex 190 ns vs 153,830 ns vs 238 ns vs 60 ns. Against glob: 2.5x and 4.6x faster matching, 3.2x and 1.3x faster compiling (derived from page data). |
| **Workload** | Compiling and matching two patterns against a ~300-character Lorem ipsum string: the full text itself, and a pattern with ? and * wildcards (regex given equivalent anchored regexes). |
| **Metric** | time |
| **Toolchain** | criterion; regex 1.10.2 and glob 0.3.1 with default-features = false; rustc not stated |
| **Measured** | 2024-03-13 |
| **Last commit** | 2026-10-20 |
| **Platforms** | Any target; std only, no dependencies |
| **Install** | cargo add wildmatch |
| **Links** | [repository](https://github.com/becheran/wildmatch) · [documentation](https://docs.rs/wildmatch) · [benchmark](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/README.md) |

## Verdict

Against glob, the like-for-like comparison, wildmatch is 2.5x to 4.6x faster at matching and 1.3x to 3.2x faster at compiling one 300-character text. The much larger margins over regex (22x to 52x) are inflated: the benchmark turns off regex's default features, and with criterion enabling only std, regex runs without its perf-* optimizations (literal prefilters, lazy DFA, one-pass); regex_lite is handed the wildcard patterns rather than their regex translations.

**Why tier C:** First-party criterion benchmark in the repository; no hardware, OS or rustc version, and the regex columns use a non-default configuration.

## Use it when

- You match plain strings (not paths) against simple user-supplied wildcard patterns such as allowlists or topic filters
- You want zero dependencies

## Skip it when

- You match file paths or need [], {} or ** semantics: use globset or glob
- You match many patterns against each string: globset's combined automaton matches a set at once

## How it is fast

Patterns compile to a flat list of literal characters and wildcard steps, matched by a greedy single pass with backtracking to the last *, with no automaton construction and no allocation per match. It supports only ? and * (no character classes or escapes), which keeps both compile and match cheap.

## What it costs

- Only ? and * with no escape character, so a literal ? or * cannot be matched

## Problems with the evidence

- The regex comparison is not representative: Cargo.toml sets default-features = false on regex, and criterion enables only std, so regex runs without its perf features
- regex_lite is constructed from the wildcard patterns (FULL_TEXT_PATTERN, COMPLEX_PATTERN), not the regex translations, so its column does not measure the same match
- A single input string, and no hardware stated
- An independent run of a benchmark modelled on wildmatch's, by the author of the competing wildflower crate (undated, machine and crate versions not stated), had wildmatch 2.0x and 4.5x faster than glob at matching (416 vs 832 ns, 494 vs 2,222 ns) but level with regex on the text case (416 vs 415 ns) and slower on the complex one (494 vs 409 ns), while wildflower itself matched in 7 and 104 ns (ratios derived from page data).

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> | compiling/text    |    **462 ns** |  39,714 ns |   1,470 ns     | 13,210 ns
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/README.md)

> | compiling/complex |     190 ns    | 153,830 ns |     238 ns     | **60 ns**
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/README.md)

> | matching/text     |    **186 ns** |   4,065 ns |     456 ns     | 6,097 ns
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/README.md)

> | matching/complex  |    **310 ns** |  16,085 ns |   1,426 ns     | 3,773 ns
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/README.md)

> regex = { version = "1.10.2", default-features = false } glob = { version = "0.3.1", default-features = false }
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/Cargo.toml)

> let regex_lite1 = RegexLite::new(FULL_TEXT_PATTERN).unwrap();     let regex_lite2 = RegexLite::new(COMPLEX_PATTERN).unwrap();
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/benches/patterns.rs)

> const COMPLEX_PATTERN: &str = "Lorem?ipsum*dolore*ea* ?????ata*."; const COMPLEX_REGEX: &str = "^Lorem.ipsum.*dolore.*ea.* .....ata.*\\.$";
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/benches/patterns.rs)

> Using a benchmark similar to the one found in wildmatch ([source](https://github.com/becheran/wildmatch/blob/master/benches/patterns.rs)), I obtained the following results on my machine:
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> | Benchmark         | wildflower | wildmatch |      regex |     glob |
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> | compiling/text    |     362 ns |    390 ns | 131,770 ns | 2,041 ns |
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> | matching/text     |       7 ns |    416 ns |     415 ns |   832 ns |
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> | matching/complex  |     104 ns |    494 ns |     409 ns | 2,222 ns |
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

</details>
