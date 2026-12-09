# MPL FastParse (mpl-macro static parser codegen)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Single-rule-form parsing language whose FastParse derive generates recognizers up to 2.5x faster than peg and far faster than pest, but its token-producing parsers are only on par with pest.

| | |
|---|---|
| **Beats** | pest 2.8.6, plus peg 0.8.6, nom 8.0.0, winnow 1.0.3 and chumsky 0.13.0 |
| **Claimed result** | Recognition: nested-1024 parentheses 2.26 µs vs pest 93.8 µs, nom 7.50 µs, peg 8.70 µs; JSON json-1024 148 µs vs peg 261 µs (mpl 1.76× faster), canada-1024 18.2 vs 45.1 µs (2.48×). Token output vs pest: json-1024 1.52 ms vs 1.78 ms (1.17×), canada-1024 406 µs vs 241 µs (pest 1.68× faster). serde_json Value: json-1024 637 µs, canada-1024 94.5 µs. |
| **Workload** | Parsing balanced parentheses, a JSON subset over json/canada/twitter/citm-shaped inputs, and a left-recursive sum grammar |
| **Metric** | time per parse (criterion, sample size 100) |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native" |
| **Measured** | 2026-05-30 |
| **Last commit** | 2026-05-30 |
| **Platforms** | Any Rust target |
| **Install** | cargo add mpl mpl-macro |
| **Links** | [repository](https://github.com/kurotakazuki/mpl) · [documentation](https://docs.rs/mpl) · [benchmark](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md) |

## Verdict

On recognition-only tests the generated parsers are fastest in every row: 1.76x to 2.48x faster than peg on JSON, and 2.3x to 3.3x faster than nom and 41x to 46x faster than pest on parentheses. The README's headline that it beats every comparator, including serde_json, rests on comparing a yes/no recognizer with parsers that build output. When mpl has to produce tokens it is about level with pest (1.05x to 1.17x faster) and 1.68x slower on canada, and its token output is slower than serde_json building a full Value tree on all four JSON inputs.

**Why tier C:** First-party criterion results with dependency versions, date and RUSTFLAGS stated and the harness in the repository, but no CPU or rustc version.

## Use it when

- Validating input against a PEG-style grammar where only accept/reject is needed
- Grammars with direct left recursion that you do not want to rewrite

## Skip it when

- You need a typed AST or deserialized data: serde_json or a pest/nom parser that builds output may be as fast or faster
- Deeply nested numeric data such as canada.json, where pest's token output is quicker

## How it is fast

#[derive(FastParse)] reads the grammar at compile time and emits one inlined function per rule, turning character-class cascades into 256-entry byte tables, multi-prefix choices into first-byte match dispatch, tail recursion into loops, and exempting rules with disjoint FIRST sets from memoisation.

## What it costs

- Grammars must be written in MPL's single A = B C / D rule form
- Token output is a flat Start/End stream rather than a typed tree

## Problems with the evidence

- Headline compares recognition-only output with libraries that build trees or tokens
- No CPU or rustc version
- mpl-macro was first published in February 2022, but these numbers come from a May 2026 rewrite

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> with a static-codegen backend (`FastParse`) that beats `pest`, `peg`, `nom`, `winnow`, `chumsky`, and even `serde_json` on equal-work recognition benchmarks.
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> Benchmarks were re-run on 2026-05-30 with `RUSTFLAGS="-C target-cpu=native"` after dependency refresh (`pest 2.8.6`, `pest_derive 2.8.6`, `peg 0.8.6`, `winnow 1.0.3`, `nom 8.0.0`, `chumsky 0.13.0`, `criterion 0.8.2`).
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> | nested-1024 | **2.26 µs** | 8.70 µs | 8.68 µs | 7.50 µs | 93.8 µs | 23.7 µs |
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> | json-1024 (~85 KB) | **148 µs** | 261 µs | mpl 1.76× faster |
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> | canada-1024 | **18.2 µs** | 45.1 µs | mpl 2.48× faster |
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> | json-1024 | **1.52 ms** | 1.78 ms | mpl 1.17× faster |
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> | canada-1024 | 406 µs | **241 µs** | pest 1.68× faster |
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> | json-1024 | 148 µs | 1.52 ms | 637 µs |
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

> | canada-1024 | 18.2 µs | 406 µs | 94.5 µs |
>
> — [github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb…](https://github.com/kurotakazuki/mpl/blob/3d3d98cfa49824c9fcca6e18a4ccfe06cb21dbdb/README.md)

</details>
