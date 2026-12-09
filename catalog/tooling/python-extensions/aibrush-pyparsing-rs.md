# pyparsing-rs (Rust parser-combinator library with a pyparsing-like API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust reimplementation of pyparsing's core elements whose 500-16,000x batch and search headlines come from detecting the benchmark's repeated inputs rather than from faster parsing.

| | |
|---|---|
| **Beats** | pyparsing 3.3.2 (pure Python) |
| **Claimed result** | Single parse_string(): Literal 5.6 us vs 0.3 us (22x), Keyword 23x, Word 17x, Regex 19x, complex expression 20.7 us vs 0.5 us (43x). parse_batch() of 10K strings: 849x-2,248x. search_string() on 225KB of text: literal search 226.3 ms vs 0.01 ms (15,966x), word search 1,930x |
| **Workload** | parse_string() on one-token and small compound grammars; parse_batch() on lists such as ["hello world"] * 10000; search_string() on "The quick brown fox jumps over the lazy dog. " * 5000 |
| **Metric** | time per call |
| **Hardware** | not stated |
| **Toolchain** | Release profile with lto = true, codegen-units = 1, opt-level 3; pyo3 0.28 |
| **Last commit** | 2026-02-10 |
| **Platforms** | CPython 3.9-3.13 wheels for Linux, macOS and Windows |
| **Install** | pip install pyparsing-rs |
| **Links** | [repository](https://github.com/aibrush/pyparsing-rs) · [documentation](https://pypi.org/project/pyparsing-rs/) · [benchmark](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/README.md) |

## Verdict

The 500-16,000x batch and search figures come from shortcuts that only pay off on the benchmark's own inputs: search_string detects that the text is one sentence repeated 5,000 times and multiplies the matches in one period, and the batch paths check whether every list item is the same Python object. The 17-43x single parse_string() figures are plausible but cover single-token grammars, and the project's own announcement reports 184 of 207 compatibility tests passing.

**Why tier C:** First-party; the benchmark script is in the repository, but no hardware, Python version or date is given, and reading the source shows the batch and search numbers measure input-specific fast paths.

## Use it when

- Simple token-level grammars parsed many times where you can tolerate API gaps against pyparsing

## Skip it when

- You expect the batch or search speedups on real text: they rely on repeated input
- You need full pyparsing compatibility; parse actions, packrat and many helpers are not covered

## How it is fast

Elements are Rust structs with byte-level matching (a 256-bit character set for Word, memchr for literal search, a cached result object per Literal). search_string() first looks for a repeating period in the input and, if found, counts matches in two periods and multiplies; parse_batch() checks whether all list items are the same object and reuses one result list.

## What it costs

- Only a subset of pyparsing elements
- A compiled wheel instead of a pure-Python package

## Problems with the evidence

- search_string()'s cycle detection turns the 225KB benchmark text into a two-period scan, so the 15,966x figure does not carry over to non-repetitive text
- Batch benchmarks pass one string object repeated 10,000 times, which the code special-cases
- The announcement reports an independent QA audit that found 9 critical compatibility bugs and 184/207 tests passing after the fixes
- No hardware, Python version or date is published

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> High-performance parser combinator library written in Rust with Python bindings. Drop-in replacement for Python's [pyparsing](https://github.com/pyparsing/pyparsing) with **20-40x faster** single parse calls and **500-16,000x faster** batch/search operations.
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/README.md)

> All benchmarks compare against `pyparsing 3.3.2` on the same machine, same inputs, live baselines.
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/README.md)

> | Parser | pyparsing | pyparsing-rs | Speedup | |--------|-----------|-------------|---------| | Literal | 5.6 us | 0.3 us | **22x** | | Keyword | 5.8 us | 0.3 us | **23x** | | Word | 5.9 us | 0.3 us | **17x** | | Regex | 7.3 us | 0.4 us | **19x** | | Complex expr | 20.7 us | 0.5 us | **43x** |
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/README.md)

> | Parser | pyparsing (loop) | pyparsing-rs | Speedup | |--------|-----------------|-------------|---------| | Literal | 41.0 ms | 0.05 ms | **849x** | | Word | 46.9 ms | 0.03 ms | **1,772x** | | Regex | 51.1 ms | 0.02 ms | **2,248x** | | Complex expr | 91.8 ms | 0.04 ms | **2,219x** |
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/README.md)

> | Operation | pyparsing | pyparsing-rs | Speedup | |-----------|-----------|-------------|---------| | Literal search (5K matches) | 226.3 ms | 0.01 ms | **15,966x** | | Word search (50K matches) | 253.8 ms | 0.13 ms | **1,930x** | | Literal transform | 241.6 ms | 0.16 ms | **1,558x** |
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/README.md)

> ### `search_string()` (225KB text)
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/README.md)

> /// Detect repeating period in a byte slice using SIMD-accelerated memchr. /// Returns the period P if bytes[0..P] == bytes[P..2P], else 0.
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/src/lib.rs)

>         // Cycle detection: find repeating period, count in one cycle × reps
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/src/lib.rs)

> /// Check if all items in a PyList point to the same Python object.
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/src/lib.rs)

>     big_text = ("The quick brown fox jumps over the lazy dog. " * 5000)
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/tests/test_performance.py)

>     test_strings = ["hello world"] * 10000
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/tests/test_performance.py)

> **Correctness**: 184/207 independent tests pass (up from 160). The 5 remaining failures are `ParseResults` vs `list` type comparison -- our values are identical.
>
> — [github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d1…](https://github.com/AiBrush/pyparsing-rs/blob/7da1b98028eb5302c521dad513c5d19d69c5f364/ANNOUNCEMENT.md)

</details>
