# ruff_python_parser (hand-written Python parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Ruff's hand-written recursive descent Python parser; 2.2x-2.4x faster than the LALRPOP parser derived from RustPython's that it replaced, and now used by RustPython too.

| | |
|---|---|
| **Beats** | The LALRPOP-generated Python parser Ruff used up to v0.3, a fork of RustPython's parser (the rustpython-parser crate) that Ruff maintained separately |
| **Claimed result** | Parse time, LALRPOP parser vs hand-written parser: large/dataset.py 63.6 ms vs 26.6 ms (×2.4), numpy/ctypeslib.py 10.8 ms vs 5 ms (×2.2), numpy/globals.py 964.6 µs vs 424.9 µs (×2.3), pydantic/types.py 24.4 ms vs 10.9 ms (×2.2), unicode/pypinyin.py 3.8 ms vs 1.7 ms (×2.2). Whole-repository runs, v0.3 vs v0.4: linting home-assistant/core 449.9 ms vs 364.1 ms, pytorch/pytorch 328.7 vs 251.8, python/cpython 134.6 vs 94.4, huggingface/transformers 198.5 vs 143.6; formatting 381.9 vs 307.8, 351.1 vs 274.9, 180.2 vs 138.3, 239.0 vs 184.1. The post summarises this as >2x faster parsing and a 20-40% speedup for all linting and formatting invocations |
| **Workload** | Parsing five Python files (from a 63.6 ms dataset file down to a sub-millisecond module) into Ruff's AST and visiting it, as criterion micro-benchmarks; and running ruff check and ruff format over four large repositories |
| **Metric** | time |
| **Toolchain** | Ruff v0.4.0 (rust-toolchain 1.77 at the release tag) |
| **Measured** | 2024-04-18 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ruff_python_parser (published as an internal component crate at 0.0.x; most users depend on a git revision of astral-sh/ruff) |
| **Links** | [repository](https://github.com/astral-sh/ruff) · [documentation](https://docs.rs/ruff_python_parser) · [benchmark](https://astral.sh/blog/ruff-v0.4.0) |

## Verdict

Ruff's v0.4.0 announcement measured its new hand-written recursive descent parser at 2.2x to 2.4x the speed of the LALRPOP parser it replaced on five files, and end-to-end lint and format runs on four large repositories took 19% to 30% less time (derived from page data). The numbers are first-party and from April 2024, but the parser has since become the default beyond Ruff: RustPython itself now parses with a fork of it.

**Why tier C:** First-party: criterion micro-benchmarks whose code is in Ruff's repository (ruff_benchmark), but the blog post gives no machine, and the end-to-end table names no hardware either.

## Use it when

- Building Python analysis tools in Rust (linters, formatters, type checkers, interpreters) that parse a lot of code
- You need error recovery and useful syntax errors, which the hand-written parser added and the generated one lacked

## Skip it when

- You need a semver-stable API: the crate is published as an internal component of Ruff at 0.0.x, so pin a version or git revision
- You need the exact AST of CPython's ast module; Ruff's AST differs and RustPython maintains a fork to expose _ast metadata

## How it is fast

LALRPOP generates a table-driven LR parser from a grammar file, and the post says that left 'few opportunities to take advantage of domain-specific knowledge around hot paths and cold paths'. A hand-written recursive descent parser is ordinary Rust code that pulls tokens from Ruff's hand-written lexer and builds AST nodes directly, so it can be profiled and tuned like any other code.

## What it costs

- No published stability guarantees; APIs move with Ruff's needs
- A hand-written parser is more code to maintain than a grammar file, which the post accepts for control over error handling

## Problems with the evidence

- First-party numbers from April 2024 on an unstated machine; the baseline is Ruff's own fork of the RustPython LALRPOP grammar, not the rustpython-parser crate as published
- The micro-benchmark includes a visitor pass over the parsed body, not parsing alone
- The end-to-end table compares the v0.3 and v0.4 releases, so it includes every other change between them, not only the parser

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> parser[large/dataset.py] 63.6 ms 26.6 ms ×2.4 ⚡ parser[numpy/ctypeslib.py] 10.8 ms 5 ms ×2.2 ⚡ parser[numpy/globals.py] 964.6 µs 424.9 µs ×2.3 ⚡ parser[pydantic/types.py] 24.4 ms 10.9 ms ×2.2 ⚡ parser[unicode/pypinyin.py] 3.8 ms 1.7 ms ×2.2
>
> — [astral.sh/blog/ruff-v0.4.0](https://astral.sh/blog/ruff-v0.4.0)

> Repository Linter (v0.3) Linter (v0.4) Formatter (v0.3) Formatter (v0.4) home-assistant/core 449.9 364.1 381.9 307.8 pytorch/pytorch 328.7 251.8 351.1 274.9 python/cpython 134.6 94.4 180.2 138.3 huggingface/transformers 198.5 143.6 239.0 184.1 Time in milliseconds to lint and format popular repositories.
>
> — [astral.sh/blog/ruff-v0.4.0](https://astral.sh/blog/ruff-v0.4.0)

> Ruff's hand-written parser is >2x faster than the generated parser, which translates to a 20-40% speedup for all linting and formatting invocations.
>
> — [astral.sh/blog/ruff-v0.4.0](https://astral.sh/blog/ruff-v0.4.0)

> Ultimately, we pulled the parser into Ruff and maintained it separately as we evolved our AST structure.
>
> — [astral.sh/blog/ruff-v0.4.0](https://astral.sh/blog/ruff-v0.4.0)

> few opportunities to take advantage of domain-specific knowledge around hot paths and cold paths
>
> — [astral.sh/blog/ruff-v0.4.0](https://astral.sh/blog/ruff-v0.4.0)

> April 18, 2024
>
> — [astral.sh/blog/ruff-v0.4.0](https://astral.sh/blog/ruff-v0.4.0)

> let parsed = parse_suite(case.code()).unwrap();
>
> — [github.com/astral-sh/ruff/blob/e751b4ea8260ff83723345d1c7d39d5c776c…](https://github.com/astral-sh/ruff/blob/e751b4ea8260ff83723345d1c7d39d5c776cc8ff/crates/ruff_benchmark/benches/parser.rs)

> channel = "1.77"
>
> — [github.com/astral-sh/ruff/blob/e751b4ea8260ff83723345d1c7d39d5c776c…](https://github.com/astral-sh/ruff/blob/e751b4ea8260ff83723345d1c7d39d5c776cc8ff/rust-toolchain.toml)

> # Use the RustPython Ruff fork for RustPython public `_ast` metadata.
>
> — [github.com/RustPython/RustPython/blob/05770033cf56e172caa3c4f7634fe…](https://github.com/RustPython/RustPython/blob/05770033cf56e172caa3c4f7634fef99a50b7789/Cargo.toml)

> ruff_python_parser = { package = "rustpython-ruff_python_parser", version = "=0.17.5"
>
> — [github.com/RustPython/RustPython/blob/05770033cf56e172caa3c4f7634fe…](https://github.com/RustPython/RustPython/blob/05770033cf56e172caa3c4f7634fef99a50b7789/Cargo.toml)

</details>
