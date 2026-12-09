# Lady Deirdre (incremental parsing and analysis framework for compilers and language servers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `LicenseRef-Lady-Deirdre-EULA (source-available General License Agreement with a revenue-capped commercial grant)` · 🟢 active

> Rust framework for error-tolerant incremental parsing: about 3x faster than Tree-sitter on whole-file parses, but 7.5x slower on edits to large files.

| | |
|---|---|
| **Beats** | Tree-sitter 0.25 (incremental GLR parser) through its Rust binding; nom 8, Ropey and Logos as references for one-shot parsing, text storage and lexing |
| **Claimed result** | Ratios as the page gives them, for each reference tool relative to Lady Deirdre. Entire-file parse, Small File (~2,000 lines): mutable 714.61 us, immutable 518.64 us, nom 434.73 us, Tree-sitter 2.21 ms (3.10x slower). Large File (~40,000 lines): 18.39 ms, 12.90 ms, nom 9.98 ms (1.84x faster), Tree-sitter 54.75 ms (2.98x slower). Keystroke reparsing: Small File 21.22 ms vs Tree-sitter 45.49 ms (2.14x slower); Large File 376.75 ms vs Tree-sitter 50.07 ms (7.53x faster). Text loading vs Ropey: 174.53 us vs 16.41 us (10.63x faster) and 4.92 ms vs 581.09 us (8.46x faster). Lexer vs Logos: 2.75x and 2.95x faster |
| **Workload** | Randomly generated, deeply nested JSON files of about 2,000 lines (~64 KB) and 40,000 lines (~1 MB), with a generated sequence of about 2,000 to 3,000 keystroke-like edits per file; criterion benchmarks of whole-file parsing, incremental reparsing, text loading, text writes and lexing. |
| **Metric** | time |
| **Toolchain** | criterion; nom 8.0.0, tree-sitter 0.25, no PGO |
| **Measured** | 2025-08-03 |
| **Last commit** | 2026-02-11 |
| **Platforms** | Any Rust target (library) |
| **Install** | cargo add lady-deirdre |
| **Links** | [repository](https://github.com/Eliah-Lakhin/lady-deirdre) · [documentation](https://docs.rs/lady-deirdre) · [benchmark](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md) |

## Verdict

The author's criterion benchmarks on generated JSON show Lady Deirdre parsing a whole file about 3x faster than Tree-sitter and replaying ~2,000 keystroke edits on a 2,000-line file 2.14x faster, but on a 40,000-line file Tree-sitter reparsed the same edits 7.53x faster. Against the specialised references it is slower throughout: nom parses 1.64x to 1.84x faster than the mutable document, Ropey loads text 8x to 10x faster and Logos lexes about 2.9x faster. The author presents it as acceptable general-purpose performance rather than a speed win, and the numbers support that reading.

**Why tier C:** First-party; the benchmark crate, inputs and reference setups are public and the dependency versions are pinned, but the hardware and compiler settings are not stated, and only one simple grammar (JSON) is measured.

## Use it when

- Building a language server for typical-size source files, where it reparses keystrokes faster than Tree-sitter and keeps text, tokens and tree together

## Skip it when

- Editors that must handle very large files, where Tree-sitter reparsed edits 7.53x faster
- One-shot parsing, where nom was faster
- Projects that need an open-source license

## How it is fast

A recursive-descent parser generated from a derive macro, with token and syntax-tree caches inside the Document so an edit relexes and reparses only the affected fragment and patches the existing tree; an immutable Document skips the bookkeeping for one-shot compiler use.

## What it costs

- Not open source: a proprietary EULA caps commercial use by revenue

## Problems with the evidence

- Only a JSON grammar was benchmarked
- Hardware and compiler flags are not stated
- Tree-sitter timings exclude text management, which Lady Deirdre includes

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | **`Small File`** | `714.61 us` (✅ **1.00x**) | `518.64 us` (✅ **1.38x faster**) | `434.73 us` (✅ **1.64x faster**) | `2.21 ms` (❌ *3.10x slower*) | | **`Large File`** | `18.39 ms` (✅ **1.00x**) | `12.90 ms` (✅ **1.43x faster**) | `9.98 ms` (🚀 **1.84x faster**) | `54.75 ms` (❌ *2.98x slower*) |
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> | **`Small File`** | `21.22 ms` (✅ **1.00x**) | `45.49 ms` (❌ *2.14x slower*) | | **`Large File`** | `376.75 ms` (✅ **1.00x**) | `50.07 ms` (🚀 **7.53x faster**) |
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> | **`Small File`** | `174.53 us` (✅ **1.00x**) | `208.19 us` (❌ *1.19x slower*) | `16.41 us` (🚀 **10.63x faster**) | | **`Large File`** | `4.92 ms` (✅ **1.00x**) | `5.93 ms` (❌ *1.21x slower*) | `581.09 us` (🚀 **8.46x faster**) |
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> | **`Small File`** | `246.80 us` (✅ **1.00x**) | `89.89 us` (🚀 **2.75x faster**) | | **`Large File`** | `6.83 ms` (✅ **1.00x**) | `2.31 ms` (🚀 **2.95x faster**) |
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> **Small File** contains about 2,000 lines of code (~64 Kbs).
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> **Large File** contains about 40,000 lines of code (~1 Mb).
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> There are about 2000-3000 individual write operations per file, including insertions and deletions grouped together.
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> Lady Deirdre performs notably faster than Tree-Sitter, the incremental parser, when parsing the entire file, and is faster than Tree-Sitter on incremental reparsing of edits in the test data of typical size. However, Tree-Sitter outperforms Lady Deirdre when managing text edits in files of large size.
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> These benchmark tests were not optimized using Profile-Guided Optimization techniques.
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/work/crates/tests/readme.md)

> The agreement grants a Basic Commercial License, allowing you to use   this work in non-commercial and limited commercial products with a total   gross revenue cap.
>
> — [github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d88…](https://github.com/Eliah-Lakhin/lady-deirdre/blob/c5be089b01b3696445b617d8882df559048de8f2/README.md)

</details>
