# wildflower (wildcard * and ? matching)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Small no_std wildcard matcher (* and ?) that matched in 7 to 104 ns against 416 to 494 ns for 2023 wildmatch and 832 to 2,222 ns for glob in its own benchmark.

| | |
|---|---|
| **Beats** | wildmatch (as of March 2023), and the glob and regex crates |
| **Claimed result** | matching/text: wildflower 7 ns vs wildmatch 416 ns, regex 415 ns, glob 832 ns; matching/complex: 104 ns vs 494, 409 and 2,222 ns; compiling/text 362 ns vs 390, 131,770 and 2,041 ns; compiling/complex 218 ns vs 47, 84,236 and 165 ns. README: "76x and 4x as fast as wildmatch". From the table the matching ratios are 59x and 4.8x over wildmatch and 119x and 21x over glob (derived from page data) |
| **Workload** | wildmatch's pattern benchmark (a plain-text pattern and a complex pattern with several wildcards), compiling the pattern and matching one input string |
| **Metric** | time per operation (ns) |
| **Measured** | 2023-03 |
| **Last commit** | 2024-05-21 |
| **Platforms** | Any Rust target; no_std with optional alloc |
| **Install** | cargo add wildflower |
| **Links** | [repository](https://github.com/cassaundra/wildflower) · [documentation](https://docs.rs/wildflower) · [benchmark](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md) |

## Verdict

The table supports large matching wins over glob (119x and 21x) and wildmatch, but the prose overstates its own numbers ("76x" where the table gives 416/7 = 59x), the benchmark code is not in the repository, and the comparison is against 2023 wildmatch: wildmatch's current README reports 186 ns and 310 ns for the same two matching cases, less than half the times wildflower measured for it. wildflower has had no commit since May 2024.

**Why tier C:** First-party, one machine ("my machine", unspecified), adapted from wildmatch's benchmark but without the adapted code or versions published.

## Use it when

- You match many strings against simple * and ? patterns and compile each pattern once
- You need no_std wildcard matching

## Skip it when

- You need full shell glob syntax (character classes, braces, path separators), where glob or globset apply
- You compile a pattern per match with complex patterns, where its compile step is slower than wildmatch and glob

## How it is fast

Patterns are preprocessed into segments at compile time, with fast paths such as plain-text patterns that need no wildcard search, so matching avoids the general backtracking loop.

## What it costs

- Only * and ? wildcards (plus escapes), not character classes
- Slower pattern compilation for complex patterns

## Problems with the evidence

- The "76x" in the prose does not match the table (59x)
- Benchmark code and library versions are not published; the regex and glob timings differ greatly from wildmatch's own README, so results are machine- and setup-specific
- wildmatch has released many versions since (2.7.0 in October 2026) and now reports 186 ns and 310 ns on these cases

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | Benchmark         | wildflower | wildmatch |      regex |     glob |
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> | compiling/text    |     362 ns |    390 ns | 131,770 ns | 2,041 ns | | compiling/complex |     218 ns |     47 ns |  84,236 ns |   165 ns | | matching/text     |       7 ns |    416 ns |     415 ns |   832 ns | | matching/complex  |     104 ns |    494 ns |     409 ns | 2,222 ns |
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> In this benchmark run, wildflower is shown to be 76x and 4x as fast as wildmatch in the simple and complex case of matching respectfully.
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> Using a benchmark similar to the one found in wildmatch
>
> — [github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e27…](https://github.com/cassaundra/wildflower/blob/f7428c1b8aecccda1cf3f9f9b2e2721e04bb538c/README.md)

> | matching/text     |    **186 ns** |   4,065 ns |     456 ns     | 6,097 ns | matching/complex  |    **310 ns** |  16,085 ns |   1,426 ns     | 3,773 ns
>
> — [github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1…](https://github.com/becheran/wildmatch/blob/df84b98eaa35ed94f15301666d19d1e1f101cc09/README.md)

</details>
