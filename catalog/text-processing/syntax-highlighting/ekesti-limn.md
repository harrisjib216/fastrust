# limn (lexical syntax highlighter, against syntect)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Syntax highlighting](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Lexical syntax highlighter with runtimes for Rust, Go, JS and Zig; its Rust side made HTML 66x-189x faster than syntect on small files, with less precise highlighting.

| | |
|---|---|
| **Beats** | syntect 5.3.0 with the Oniguruma regex backend and Sublime/TextMate grammars, the standard Rust highlighter (bat, zola, mdBook plugins) |
| **Claimed result** | End-to-end HTML highlighting, AMD Ryzen 7 PRO 8840HS: limn (Rust) 282.16 MB/s on sample.go, 192.72 MB/s on sample.js, 242.79 MB/s on sample.rs and 331.27 MB/s on sample.json against syntect 5.3.0 at 2.54, 1.02, 2.05 and 5.00 MB/s: 66x to 189x slower. Tokenization alone reaches 931.80 MB/s on JSON |
| **Workload** | Highlighting four 3-4 KB source files (Go, JavaScript, Rust, JSON) to HTML with inline styles and no line numbers, grammars and themes loaded once before timing |
| **Metric** | throughput (MB/s of source), at least 500 ms per case after 8 warm-up iterations |
| **Hardware** | AMD Ryzen 7 PRO 8840HS |
| **OS** | Linux 7.3.6 x86_64 |
| **Toolchain** | Rust 1.102.0-nightly, --release |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust crate (limn-hl) plus native runtimes for Go, JavaScript/TypeScript and Zig, and a C99 ABI library; 118 languages and 25 themes |
| **Install** | cargo add limn-hl |
| **Links** | [repository](https://github.com/ekesti/limn) · [documentation](https://docs.rs/limn-hl) · [benchmark](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md) |

## Verdict

End to end from source to inline-styled HTML on a Ryzen 7 PRO 8840HS, limn's Rust runtime highlighted four 3-4 KB files at 193-331 MB/s against syntect's 1.02-5.00 MB/s, 66x-189x faster. The comparison is of different kinds of highlighter: limn is a lexical scanner and the README says it does not give TextMate scope parity, so the gap reflects doing less analysis as well as faster code.

**Why tier A:** First-party, but the benchmark harnesses for every runtime are in the repository (bench/rust and others), with the CPU, kernel, Rust nightly version, library versions and warm-up and timing method stated.

## Use it when

- You highlight lots of code on a server or in a static-site build and token-level colouring is enough
- You want the same highlighting across Rust, Go, JS and C consumers from one grammar set

## Skip it when

- You need TextMate scope parity with editors or semantic highlighting; the README points to Tree-sitter or Shiki
- You rely on syntect's .sublime-syntax ecosystem for languages limn does not cover

## How it is fast

Grammars are compiled ahead of time to bytecode for a small scanner VM with dispatch tables, so highlighting is one linear lexical pass with no regex engine at run time; syntect evaluates full TextMate grammars with a stack of contexts and many Oniguruma regex matches per line.

## What it costs

- Less context-sensitive highlighting than TextMate or Tree-sitter grammars
- A separate grammar format; existing .sublime-syntax or .tmLanguage files cannot be reused

## Problems with the evidence

- Lexical highlighting is less precise than syntect's TextMate grammars, so the two do not produce the same tokens
- Small inputs only (3-4 KB files); no date is given for the measurements
- Rust results use a nightly toolchain
- A young project (0.8; the limn-hl crate was first published in November 2026)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured on AMD Ryzen 7 PRO 8840HS (Linux `7.3.6` x86_64) across four ~3-4 KB source files
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> | Rust (`1.102.0-nightly`, `--release`) | 705.09 MB/s | 367.08 MB/s | 606.28 MB/s | 931.80 MB/s |
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> | Go | Chroma (`v2.27.0`) | 1.02 MB/s | 1.20 MB/s | 0.95 MB/s | 2.99 MB/s | 75x to 192x slower | | Rust | **limn** | **282.16 MB/s** | **192.72 MB/s** | **242.79 MB/s** | **331.27 MB/s** | baseline | | Rust | syntect (`5.3.0`, `onig`) | 2.54 MB/s | 1.02 MB/s | 2.05 MB/s | 5.00 MB/s | 66x to 189x slower |
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> All grammars, themes, and highlighters are initialized once before warmup (`8` iterations) and timed over at least `500 ms` per case
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> `limn` executes a lexical bytecode scanner VM (`vm.md`), whereas TextMate engines such as `syntect` and `Shiki` evaluate full TextMate grammars at higher startup and runtime cost.
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> > `limn` is a lexical highlighter. It does not build an AST or resolve symbols across scopes; use Tree-sitter or Shiki when you need semantic highlighting or VS Code TextMate scope parity.
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/README.md)

</details>
