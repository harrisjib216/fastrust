# whitehole (parser combinators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Parser-combinator library that lexed JSON about 3.3x faster than nom in its author's benchmark, but parsed it slightly slower.

| | |
|---|---|
| **Beats** | nom 8.0.0, the usual Rust parser-combinator library |
| **Claimed result** | 3 JSON files, 4609769 bytes total, Criterion median: lexing whitehole 4.3519 ms vs nom 14.456 ms (about 3.3x faster, derived from page data); parsing to a tree whitehole 34.959 ms vs nom 32.512 ms (about 8% slower, derived from page data) |
| **Workload** | Lexing (tokenising whitespace, punctuation, numbers, strings and literals) and full recursive parsing, with heap allocation, of three JSON files totalling 4,609,769 bytes, each written once with whitehole combinators and once with nom combinators. |
| **Metric** | time |
| **Hardware** | Not stated ('my laptop') |
| **Toolchain** | cargo bench (Criterion); whitehole 0.5.0 and nom 8.0.0 |
| **Measured** | 2025-01 |
| **Last commit** | 2025-04-05 |
| **Platforms** | Any Rust target |
| **Install** | cargo add whitehole |
| **Links** | [repository](https://github.com/DiscreteTom/whitehole) · [documentation](https://docs.rs/whitehole) · [benchmark](https://github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f8f37d58d30d415fce/README.md) |

## Verdict

In the author's companion benchmark whitehole lexed 4.6 MB of JSON in 4.35 ms against nom's 14.46 ms, about 3.3x faster, but full JSON parsing was slightly slower than nom (34.96 ms vs 32.51 ms), which the README calls 'a low-light'. The numbers are from whitehole 0.5.0 on an unspecified laptop, and the crate is now at 0.8.0 with no rerun.

**Why tier C:** First-party; the Criterion benchmarks and JSON inputs are in a public repository, but the machine is only 'my laptop' and no toolchain is stated.

## Use it when

- Writing lexers or flat tokenisers where nom's generic error plumbing dominates the cost

## Skip it when

- Deeply nested grammars: on full JSON parsing it was slower than nom
- You need a mature ecosystem of combinators, error reporting and documentation: nom has far more users

## How it is fast

Combinators are small closures over the input position that work almost entirely on the stack (only `recur` allocates, for recursion), and the companion in_str macro turns character-set tests into a closure, so flat token rules (whitespace, punctuation, literals) compile into tight loops; recursive grammars go through `recur`, which is why the full-parse benchmark loses to nom.

## What it costs

- A small project with a less established API than nom or winnow

## Problems with the evidence

- Single author-run benchmark on an unnamed laptop, one input type (JSON)
- Measured with whitehole 0.5.0 in January 2025; the crate has since moved to 0.8.0 and the benchmark has not been rerun
- No commits since April 2025

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> All the results are tested on my laptop. Just clone the repo and run `cargo bench` to get your own results.
>
> — [github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f…](https://github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f8f37d58d30d415fce/README.md)

> lex_json_with_whitehole: lex 3 json files (total 4609769 bytes) time:   [4.2659 ms 4.3519 ms 4.4500 ms]  lex_json_with_nom: lex 3 json files (total 4609769 bytes) time:   [14.197 ms 14.456 ms 14.753 ms]
>
> — [github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f…](https://github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f8f37d58d30d415fce/README.md)

> - Parsing nested content (using `recur`) is currently a low-light of whitehole. - Heap allocation included.
>
> — [github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f…](https://github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f8f37d58d30d415fce/README.md)

> parse_json_with_whitehole: parse 3 json files (total 4609769 bytes) time:   [34.233 ms 34.959 ms 35.772 ms]  parse_json_with_nom: parse 3 json files (total 4609769 bytes) time:   [31.791 ms 32.512 ms 33.301 ms]
>
> — [github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f…](https://github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f8f37d58d30d415fce/README.md)

> whitehole = "0.5.0" nom = "8.0.0"
>
> — [github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f…](https://github.com/DiscreteTom/whitehole-bench/blob/7b09488bd99d07f303d2c3f8f37d58d30d415fce/Cargo.toml)

> It's a general purpose parser combinator framework aimed to be simple and fast.
>
> — [users.rust-lang.org/t/whitehole-a-simple-fast-intuitive-parser-comb…](https://users.rust-lang.org/t/whitehole-a-simple-fast-intuitive-parser-combinator-framework/124726)

> - Almost zero heap allocation: this framework only uses stack memory, except `recur` which uses some pointers for recursion.
>
> — [github.com/DiscreteTom/whitehole/blob/468deaf9df62cff28b970f207a7d8…](https://github.com/DiscreteTom/whitehole/blob/468deaf9df62cff28b970f207a7d88480337e8de/README.md)

</details>
