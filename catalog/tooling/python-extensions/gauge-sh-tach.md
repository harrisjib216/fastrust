# Tach (Rust-backed import and AST analysis for Python dependency checks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 extension, parsing with ruff_python_parser) with a Python CLI` · `MIT` · 🟢 active

> Python dependency/interface checker whose AST work runs in a Rust extension; its authors measured 8.7 s to 530 ms (16x) against their ast.parse-based Python version.

| | |
|---|---|
| **Beats** | Tach's earlier Python implementation, which called CPython's ast.parse (the C parser, which converts every AST node into a Python object) and walked the result in Python |
| **Claimed result** | Cumulative runtime of the AST-dependent code on a codebase of about 500k LoC: 8.7s before, 530ms after, "a 16x speedup"; ast.parse calls alone had taken around 8 seconds. malloc calls fell from almost 60M to ~7M and garbage collection, previously 35% of cycles, disappeared. The headline listed in This Week in Rust said 20x. |
| **Workload** | Tach's dependency/interface checks over a Python codebase of about 500,000 lines: parsing every file and running the AST-dependent analysis |
| **Metric** | time (cumulative runtime of the AST-dependent code), plus malloc call counts from Valgrind |
| **Measured** | 2025-02 |
| **Last commit** | 2026-10-30 |
| **Platforms** | Python wheels from PyPI for Linux, macOS and Windows |
| **Install** | pip install tach |
| **Links** | [repository](https://github.com/gauge-sh/tach) · [documentation](https://docs.gauge.sh) · [benchmark](https://www.gauge.sh/blog/python-extensions-should-be-lazy) |

## Verdict

The post was listed in This Week in Rust as "Parsing Python ASTs 20x Faster with Rust", but the page now (retitled "Python extensions should be lazy") reports 8.7 s to 530 ms, a 16x speedup, for the cumulative AST-dependent code on one ~500k-line codebase. The gain is real but comes from not materializing a Python AST at all rather than from a faster parser, and it is a single first-party measurement.

**Why tier C:** First-party blog post by Gauge's CTO with one before/after timing and Valgrind counts; no benchmark code, hardware, Python or rustc version is given.

## Use it when

- You enforce import boundaries or module interfaces in a large Python monorepo and want checks fast enough for pre-commit or CI
- As a pattern: Python tooling that parses many files and only needs summary results back benefits from keeping the AST on the Rust side

## Skip it when

- Your tool needs to hand the full AST back to Python code, which reintroduces the object-creation cost
- Small codebases, where ast.parse time is already negligible

## How it is fast

CPython's ast.parse is C, but it converts the whole tree into Python objects (PyAST_mod2obj), which on 500k lines meant about 60 million mallocs and heavy garbage collection. Tach parses in Rust (now with ruff's parser), keeps the tree in compact Rust structs, runs the analysis there and returns only the results to Python.

## What it costs

- A compiled extension: platform wheels or a Rust toolchain are needed to install
- Analysis logic lives in Rust, so extending it needs Rust rather than Python

## Problems with the evidence

- The headline number changed: This Week in Rust (June 2024) listed the post as "Parsing Python ASTs 20x Faster with Rust"; the URL now redirects to a page dated Feb 4, 2025 that reports 16x
- One codebase and one before/after measurement; no hardware, Python version or variance reported
- The baseline is Tach's own earlier Python code (ast.parse plus Python-side traversal), not a tuned alternative such as a lazily converted AST

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> On a codebase with about 500k LoC, these calls alone took around 8 seconds!
>
> — [gauge.sh/blog/python-extensions-should-be-lazy](https://www.gauge.sh/blog/python-extensions-should-be-lazy)

> After the rewrite, the cumulative runtime of the relevant code went from 8.7s to 530ms (a 16x speedup).
>
> — [gauge.sh/blog/python-extensions-should-be-lazy](https://www.gauge.sh/blog/python-extensions-should-be-lazy)

> While the original version made almost 60M malloc calls and spent 35% of its cycles on garbage collection, the new implementation shows no significant GC activity and makes only ~7M malloc calls.
>
> — [gauge.sh/blog/python-extensions-should-be-lazy](https://www.gauge.sh/blog/python-extensions-should-be-lazy)

> I moved all of the AST-dependent operations into a Rust extension. This avoided the need to build a Python-compatible AST entirely, and instead kept all the data in compact Rust structs.
>
> — [gauge.sh/blog/python-extensions-should-be-lazy](https://www.gauge.sh/blog/python-extensions-should-be-lazy)

> PyAST_mod2obj translates the entire AST immediately
>
> — [gauge.sh/blog/python-extensions-should-be-lazy](https://www.gauge.sh/blog/python-extensions-should-be-lazy)

> Feb 4, 2025
>
> — [gauge.sh/blog/python-extensions-should-be-lazy](https://www.gauge.sh/blog/python-extensions-should-be-lazy)

> [Parsing Python ASTs 20x Faster with Rust](https://www.gauge.sh/blog/parsing-python-asts-20x-faster-with-rust)
>
> — [github.com/rust-lang/this-week-in-rust/blob/5f43d653794949a41bfee4a…](https://github.com/rust-lang/this-week-in-rust/blob/5f43d653794949a41bfee4aa247fcd6f9068547b/content/2024-06-19-this-week-in-rust.md)

> Tach is a Python tool to enforce dependencies and interfaces, written in Rust.
>
> — [github.com/gauge-sh/tach/blob/7c27c8162f42e13cd961706abadab879be8e4…](https://github.com/gauge-sh/tach/blob/7c27c8162f42e13cd961706abadab879be8e498a/README.md)

> ruff_python_parser = { git = "https://github.com/astral-sh/ruff.git", package = "ruff_python_parser", tag = "0.16.7" }
>
> — [github.com/gauge-sh/tach/blob/7c27c8162f42e13cd961706abadab879be8e4…](https://github.com/gauge-sh/tach/blob/7c27c8162f42e13cd961706abadab879be8e498a/Cargo.toml)

</details>
