# toml 0.9: new toml_parser-based parser

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [YAML and TOML](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> toml 0.9 rewrote the default TOML crate's parser; its maintainer measured a large Cargo.toml parsing 1.7x faster than the toml_edit path toml 0.8 used.

| | |
|---|---|
| **Beats** | toml 0.6 to 0.8, which parsed through toml_edit (v0.22.27 measured) into an order-preserving Document; toml 0.5's original parser also shown |
| **Claimed result** | Parsing web-sys's Cargo.toml: toml_edit v0.22.27 Document 542us; toml v0.9.0 DeTable<'static> 501us default, 320us with preserve_order, 304us with preserve_order,fast_hash; borrowed DeTable<'s> 398us, 283us, 267us; toml v0.5 Table 939us (895us with preserve_order); serde_json Value 259us (158us). About 1.7x faster than the toml_edit Document path and 1.9x faster than toml v0.5 (ratios derived from page data) |
| **Workload** | Parse web-sys's Cargo.toml (51 KB, 1,632 lines, mostly a long [features] table) into each library's untyped table: toml_edit's Document and toml 0.9's DeTable (owned, or borrowing the input). Per the post's bench commands, the toml 0.5 row deserializes into the suite's Cargo-like Manifest struct, and serde_json parses the same document converted to JSON into a toml::Value, for reference. |
| **Metric** | time |
| **Measured** | 2025-07 |
| **Last commit** | 2026-12-01 |
| **Platforms** | portable; no_std with alloc |
| **Install** | cargo add toml (0.9.0 or later, released 2025-07-08; now 1.x) |
| **Links** | [repository](https://github.com/toml-rs/toml) · [documentation](https://docs.rs/toml) · [benchmark](https://epage.github.io/blog/2025/07/toml-09/) |

## Verdict

toml 0.9 replaced the winnow-based toml_edit parser with a hand-written lexer and event parser, and its maintainer measured parsing a large Cargo.toml in 320us against 542us for the toml_edit path toml 0.8 used, and 939us for toml 0.5. The speedup comes with upgrading the default crate, but it is one first-party measurement of one manifest, without hardware or toolchain.

**Why tier C:** First-party blog post by the maintainer; the divan benchmarks and the exact commands are public (the commands sit in an HTML comment in the post), but no CPU, OS or rustc version is given.

## Use it when

- You are on toml 0.8 or earlier: upgrading is the whole change, apart from the 0.9 migration steps
- You parse many TOML files per run (build tools, Cargo-like workspaces) and want the borrowed DeTable or preserve_order paths

## Skip it when

- You need format-preserving edits: that is still toml_edit, which got a smaller gain (542us to 478us in the same post)
- TOML parsing is not on a hot path: the differences are fractions of a millisecond per file

## How it is fast

toml 0.6 to 0.8 parsed with winnow combinators straight into toml_edit's format-preserving items, which needed backtracking, large return values and two map lookups per table. toml 0.9's toml_parser runs an infallible byte lexer into a presized Vec of tokens, then a parser that looks only at token kinds and reports events through callbacks; toml builds a DeTable from those events, borrowing strings with Cow when there are no escapes and validating scalars only as they are decoded.

## What it costs

- The maintainer notes the hand-written parser maps less clearly to the TOML grammar than the combinator version and is harder to maintain
- 0.9 was a breaking release: serde and std became default features and from_str no longer preserves order without preserve_order

## Problems with the evidence

- One first-party measurement on one large manifest; no CPU, OS or rustc version stated
- The rows are not all the same operation: the post's bench commands time toml 0.5 with the typed 'manifest' benchmark while toml 0.9 is timed building an untyped DeTable
- toml 0.9 with default features is 501us, only 1.1x faster than the 542us toml_edit path; the 1.7x figure needs the preserve_order feature (derived from page data)
- Further parser changes since (toml 1.1.6 'Reduce allocations when parsing') have no published numbers

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> is a near-complete rewrite with dramatic performance improvements, no_std support, and many other improvements.
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> toml v0.5 Table 939us 895us -
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> toml_edit v0.22.27 Document - 542us -
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> toml_edit v0.23.0 Document - 478us -
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> toml v0.9.0 DeTable<'static> 501us 320us 304us
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> toml v0.9.0 DeTable<'s> 398us 283us 267us
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> serde_json v1.0.140 Value 259us 158us -
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> toml v0.6 delegated parsing to toml_edit which parses directly into a Document representing the logical structure
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> cargo bench --bench 0-cargo -- 0_cargo::toml_v05::manifest::2-features 939us
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> cargo bench --bench 0-cargo -F preserve_order -- 0_cargo::toml::detable_owned::2-features 320us
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> toml v0.9 (via toml_parser ) has an infallible tokenizer that we collect into a Vec<Token> , assuming the capacity based on the length of the &str we are tokenizing.
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> Maintaining this in the future will be quite a burden
>
> — [epage.github.io/blog/2025/07/toml-09/](https://epage.github.io/blog/2025/07/toml-09/)

> Data("2-features", FEATURES),
>
> — [github.com/toml-rs/toml/blob/c7d93e5524227cc7ead57fe9c5325bf14bab19…](https://github.com/toml-rs/toml/blob/c7d93e5524227cc7ead57fe9c5325bf14bab1965/crates/benchmarks/src/lib.rs)

> const FEATURES: &str = include_str!("Cargo.web-sys.toml");
>
> — [github.com/toml-rs/toml/blob/c7d93e5524227cc7ead57fe9c5325bf14bab19…](https://github.com/toml-rs/toml/blob/c7d93e5524227cc7ead57fe9c5325bf14bab1965/crates/benchmarks/src/lib.rs)

> - `from_str`, `Deserializer`, etc no longer preserve order, requiring the `preserve_order` feature like `Table`
>
> — [github.com/toml-rs/toml/blob/bb7cf00b39c785431b978ae1179bbbc888a84f…](https://github.com/toml-rs/toml/blob/bb7cf00b39c785431b978ae1179bbbc888a84f00/crates/toml/CHANGELOG.md)

> ## [0.9.0] - 2025-07-08
>
> — [github.com/toml-rs/toml/blob/bb7cf00b39c785431b978ae1179bbbc888a84f…](https://github.com/toml-rs/toml/blob/bb7cf00b39c785431b978ae1179bbbc888a84f00/crates/toml/CHANGELOG.md)

</details>
