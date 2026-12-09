# tree-sitter-sg (ast-grep's Rust rewrite of the Tree-sitter runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with raw pointers and unsafe blocks for ABI compatibility with generated C parsers)` · `MIT` · 🟢 active

> A Rust rewrite of Tree-sitter's C runtime for whole-file parsing; about 30% faster raw parsing and 22% less CPU in ast-grep, at the cost of incremental reparsing and some memory.

| | |
|---|---|
| **Beats** | The upstream Tree-sitter runtime written in C, used through its Rust binding (the 'C / normal' build), with the same generated grammars |
| **Claimed result** | Normalized throughput, C = 100: raw parsing 129.74 (+29.74%, peak RSS 8.42–25.70 MiB vs 8.48–21.41 MiB); tree traversal 110.16 (+10.16%, RSS 22.20 vs 20.38 MiB). ast-grep outline over a TypeScript repository: user CPU 0.960 s vs 1.233 s (−22.2%), RSS 34.43 vs 26.52 MiB (+29.8%) |
| **Workload** | Parser benchmark over several language fixtures, a tree-traversal benchmark, and ast-grep's real workload: parse every file of the opencode TypeScript repository and walk each tree to extract a structural outline. |
| **Metric** | throughput |
| **Measured** | 2026-07 |
| **Last commit** | 2026-08-12 |
| **Platforms** | Wherever the Tree-sitter Rust binding builds; generated C grammars and external scanners stay compatible; no Wasm grammar loading |
| **Install** | cargo add tree-sitter-sg (the library is still named tree_sitter) |
| **Links** | [repository](https://github.com/HerringtonDarkholme/tree-sitter) · [documentation](https://docs.rs/tree-sitter-sg) · [benchmark](https://ast-grep.github.io/blog/tree-sitter-rust-rewrite.html) |

## Verdict

On the author's benchmarks the Rust runtime parses 29.74% faster, traverses trees 10.16% faster and cuts ast-grep's end-to-end user CPU by 22.2%, with identical output. But it gets there partly by dropping features: incremental reparsing of an old tree and loading Wasm-compiled grammars are gone, so it is not a replacement for editors; peak memory is 20-30% higher; and the hardware and harness are not published.

**Why tier C:** First-party write-up with a results table; the fork is public but the post does not give the machine, compiler or the exact benchmark commands.

## Use it when

- Batch tools that parse whole files from scratch: code search, linters, code-intelligence for AI agents
- You use ast-grep, which is the workload this was tuned for

## Skip it when

- Editors and language servers that reparse incrementally on every keystroke: old-tree reuse is gone
- You load grammars compiled to WebAssembly
- Memory is tighter than CPU: peak RSS is 20-30% higher

## How it is fast

Most parses never fork, so the parser keeps a straight stack and only builds Tree-sitter's graph-structured GLR stack when the grammar actually becomes ambiguous; subtrees are allocated from an arena with compact indexes, and editing-only bookkeeping is kept out of a fresh parse. Incremental old-tree reuse was removed altogether, which took its machinery out of the hot path.

## What it costs

- No incremental reparsing and no Wasm grammar loading
- About 8 MiB more peak memory in the ast-grep run

## Problems with the evidence

- Hardware, compiler and benchmark commands are not stated; the parser fixtures are summarized as one normalized number
- The post reports an earlier version that was 30% faster in the parser benchmark yet slower end to end, so parser-only numbers don't predict application speed
- Written largely by AI agents under review; the runtime still relies on many unsafe blocks

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Raw parsing Throughput: 100 RSS: 8.48–21.41 MiB Throughput: 129.74 RSS: 8.42–25.70 MiB +29.74% throughput +20.0% RSS upper bound
>
> — [ast-grep.github.io/blog/tree-sitter-rust-rewrite.html](https://ast-grep.github.io/blog/tree-sitter-rust-rewrite.html)

> Tree traversal Throughput: 100 RSS: 20.38 MiB Throughput: 110.16 RSS: 22.20 MiB +10.16% throughput +8.9% RSS
>
> — [ast-grep.github.io/blog/tree-sitter-rust-rewrite.html](https://ast-grep.github.io/blog/tree-sitter-rust-rewrite.html)

> Complete ast-grep outline User CPU: 1.233 s RSS: 26.52 MiB User CPU: 0.960 s RSS: 34.43 MiB −22.2% user CPU +29.8% RSS
>
> — [ast-grep.github.io/blog/tree-sitter-rust-rewrite.html](https://ast-grep.github.io/blog/tree-sitter-rust-rewrite.html)

> Native loading of WebAssembly-compiled languages and incremental old-tree reuse were removed.
>
> — [ast-grep.github.io/blog/tree-sitter-rust-rewrite.html](https://ast-grep.github.io/blog/tree-sitter-rust-rewrite.html)

> The agent ran that binary across opencode, a real TypeScript repository.
>
> — [ast-grep.github.io/blog/tree-sitter-rust-rewrite.html](https://ast-grep.github.io/blog/tree-sitter-rust-rewrite.html)

> How could a parser become thirty percent faster while the application became slower?
>
> — [ast-grep.github.io/blog/tree-sitter-rust-rewrite.html](https://ast-grep.github.io/blog/tree-sitter-rust-rewrite.html)

> This fork builds a new concrete syntax tree from the complete input on every parse.
>
> — [github.com/HerringtonDarkholme/tree-sitter/blob/a271a20f8434616c273…](https://github.com/HerringtonDarkholme/tree-sitter/blob/a271a20f8434616c2737fd87d9210ce5fed0daf1/README.md)

> name = "tree-sitter-sg"
>
> — [github.com/HerringtonDarkholme/tree-sitter/blob/a271a20f8434616c273…](https://github.com/HerringtonDarkholme/tree-sitter/blob/a271a20f8434616c2737fd87d9210ce5fed0daf1/lib/Cargo.toml)

</details>
