# lark-rust (Rust plugin for lark's LALR lexer and parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3) with Python glue` · `MIT` · 🟢 active

> A Rust plugin for lark's LALR mode, in the style of lark-cython, that parses 2.4-2.7x faster than pure-Python lark and 1.4-1.7x faster than lark-cython.

| | |
|---|---|
| **Beats** | lark (pure Python, parser='lalr'); lark-cython, the existing compiled plugin, as a second reference |
| **Claimed result** | JSON (3 KB nested) 4.16 ms vs 1.73 ms (2.4x; lark-cython 2.45 ms, 1.4x); arithmetic (deep) 3.08 ms vs 1.18 ms (2.6x; 1.7x vs lark-cython); lexer (10k words) 28.41 ms vs 10.61 ms (2.7x; 1.6x vs lark-cython) |
| **Workload** | Parsing a 3 KB nested JSON document, a deep arithmetic expression and lexing 10k words with lark's LALR parser, with and without the plugins |
| **Metric** | median parse time |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS |
| **Toolchain** | Python 3.13; release profile lto = true, codegen-units = 1, opt-level 3; pyo3 0.25 |
| **Last commit** | 2026-11-20 |
| **Platforms** | CPython wheels (PyPI) |
| **Install** | pip install lark-rust, then Lark(..., parser='lalr', _plugins=lark_rust.plugins) |
| **Links** | [repository](https://github.com/robertozimek/lark-rust) · [documentation](https://pypi.org/project/lark-rust/) · [benchmark](https://github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977cedebdb18acfe/README.md) |

## Verdict

A three-way table on stated hardware shows 2.4-2.7x over lark and 1.4-1.7x over lark-cython on JSON, arithmetic and lexer workloads, with the script in the repository; the gains are modest because tree building stays in Python.

**Why tier A:** First-party, but the benchmark script is committed, the README states the CPU (Apple M4 Pro), Python 3.13 and median of 20 runs, and the release profile (LTO, codegen-units = 1) is in Cargo.toml.

## Use it when

- You parse a lot of input with lark in LALR mode and want a drop-in speedup through the plugin hook
- You already use lark-cython and want a faster replacement

## Skip it when

- You use lark's Earley parser, which this does not accelerate
- Parsing is not a measurable part of your runtime

## How it is fast

The LALR state machine's feed_token loop, Token objects, the regex scanner (fancy-regex), the basic lexer and line counting run in Rust with a precompiled parse table; tree building, traversal and error recovery stay in Python for compatibility, which caps the overall gain.

## What it costs

- A compiled wheel alongside lark
- Tree construction remains Python-speed

## Problems with the evidence

- Only three workloads; grammars that spend more time in tree building will see less
- Regex matching moves from Python re to fancy-regex, so exotic patterns may behave differently

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Measured on Apple M4 Pro, Python 3.13, median of 20 iterations:
>
> — [github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977c…](https://github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977cedebdb18acfe/README.md)

> | Workload | lark | lark-cython | lark-rust | vs lark | vs cython | |---|---|---|---|---|---| | JSON (3 KB nested) | 4.16 ms | 2.45 ms | **1.73 ms** | 2.4x | 1.4x | | Arithmetic (deep) | 3.08 ms | 2.00 ms | **1.18 ms** | 2.6x | 1.7x | | Lexer (10k words) | 28.41 ms | 16.89 ms | **10.61 ms** | 2.7x | 1.6x |
>
> — [github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977c…](https://github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977cedebdb18acfe/README.md)

> The tree builder, tree traversal, and error recovery are implemented in Python with full lark compatibility:
>
> — [github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977c…](https://github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977cedebdb18acfe/README.md)

> [profile.release] lto = true codegen-units = 1 opt-level = 3
>
> — [github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977c…](https://github.com/robertozimek/lark-rust/blob/ae1a2fcff70786cf6cf40c6c977cedebdb18acfe/Cargo.toml)

</details>
