# Rsgments (Rust state-machine engine for Pygments lexers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Syntax highlighting](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟢 active

> Compiles Pygments RegexLexer rules into native Rust state machines, producing the same token stream about 12x faster for the Python lexer.

| | |
|---|---|
| **Beats** | Pygments' own RegexLexer engine (Pygments 2.21.0 lexers) |
| **Claimed result** | PythonLexer, ~5,995 lines / 81,750 tokens: Pygments 653.34 ms vs Rsgments get_tokens 52.46 ms (12.50x), lex_flat_spans 39.57 ms (16.50x). Adversarial lexer with 10 Python-only rules at the top: 47.73 ms vs 30.64 ms (1.56x) |
| **Workload** | Lexing a ~6,000-line Python file with Pygments' PythonLexer through the standard token stream and through span APIs, plus synthetic stress lexers that force Python fallbacks |
| **Metric** | trimmed mean of 14 runs (fastest and slowest discarded) |
| **Toolchain** | Pygments 2.21.0 lexers |
| **Last commit** | 2026-11-20 |
| **Platforms** | CPython 3.9-3.14 and free-threaded 3.13t/3.14t wheels for Linux, macOS and Windows |
| **Install** | pip install rsgments |
| **Links** | [repository](https://github.com/memeviber/Rsgments) · [documentation](https://pypi.org/project/rsgments/) · [benchmark](https://github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d43c076c08/README.md#standard-pythonlexer-benchmark) |

## Verdict

Tokenizing about 6,000 lines of Python with the standard PythonLexer takes 52.46 ms through Rsgments' get_tokens against 653.34 ms in Pygments (12.5x), 16.5x with its flat-span API. The README's own adversarial suite shows where it falls off: when lexer rules must fall back to Python regex callbacks the gain drops to 1.56x.

**Why tier C:** First-party; trimmed means of 14 runs from committed bench.py and bench_adversarial.py, but no hardware, Python version or date.

## Use it when

- Highlighting large files or many documents with Pygments lexers, for example in documentation builds or editors

## Skip it when

- Lexers dominated by Python callbacks or features the native engine does not support, where the speedup drops toward 1.5x

## How it is fast

Lexer rules are compiled at runtime into a Rust hybrid DFA and regex engine, so the hot loop of matching rules and emitting tokens runs natively; only rules with Python callbacks or unsupported regex features fall back to Python.

## What it costs

- Adds a native dependency alongside Pygments

## Problems with the evidence

- No hardware or Python version stated
- Gains vary by lexer; only the PythonLexer is shown as a real-world case

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> The following results are trimmed means of 14 runs. The fastest and slowest runs were discarded, and the remaining 12 were averaged.
>
> — [github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d4…](https://github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d43c076c08/README.md)

> The benchmark processes approximately 5,995 lines and 81,750 tokens.
>
> — [github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d4…](https://github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d43c076c08/README.md)

> | Original Pygments | 653.34 ms | 1.00x | | Rsgments (`get_tokens`) | 52.46 ms | 12.50x |
>
> — [github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d4…](https://github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d43c076c08/README.md)

> | Rsgments (`lex_flat_spans`) | 39.57 ms | 16.50x |
>
> — [github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d4…](https://github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d43c076c08/README.md)

> | **3B. PyOnly-top** (10 `PyOnly` rules at the top, 50% hit rate) | 16,000 | 47.73 ms | 30.64 ms (1.56x) |
>
> — [github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d4…](https://github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d43c076c08/README.md)

> Rsgments has been tested against the full Pygments 2.21.0 lexer ecosystem, successfully compiling all 427 compatible `RegexLexer` classes.
>
> — [github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d4…](https://github.com/memeviber/Rsgments/blob/3d0f006433b7e6d9f371185f1077a6d43c076c08/README.md)

</details>
