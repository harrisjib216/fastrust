# markdown-it-pyrs (Markdown parsing, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core (PyO3, markdown-it.rs) with a Python API` · `Apache-2.0` · 🟡 stale

> A Python interface to markdown-it.rs; about 20x faster than markdown-it-py on the CommonMark spec, but beta, with wheels only up to CPython 3.12.

| | |
|---|---|
| **Beats** | markdown-it-py, the pure-Python markdown-it port it mirrors |
| **Claimed result** | Parsing the CommonMark Spec file, markdown-it-pyrs is 20x faster than markdown-it-py: mean 5.968 ms vs 131.431 ms (min 5.217 vs 122.696 ms) |
| **Workload** | Parse and render the CommonMark specification document with markdown-it-pyrs and markdown-it-py (pytest-benchmark). |
| **Metric** | latency |
| **Last commit** | 2024-10-22 |
| **Platforms** | CPython 3.9-3.12 and PyPy 3.10 wheels (0.4.0); none for 3.13 or later |
| **Install** | pip install markdown-it-pyrs |
| **Links** | [repository](https://github.com/chrisjsewell/markdown-it-pyrs) · [documentation](https://pypi.org/project/markdown-it-pyrs/) · [benchmark](https://github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf03c0095a48c10a9f597/README.md) |

## Verdict

The README's 20x over markdown-it-py on the CommonMark spec file is consistent with its table (5.968 ms vs 131.431 ms mean, 22x). But the package has not had a release since 0.4.0 in October 2024, ships wheels only for CPython 3.9-3.12, and a third-party benchmark (pyromark's) left it out because it has no wheels for Python 3.13 and newer and crashes when built from source on 3.14. The speedup is real for the interpreters it supports and unavailable on current ones.

**Why tier C:** First-party pytest-benchmark table with no hardware, OS or versions; the beta status and the stale wheels are confirmed from PyPI and a third-party page.

## Use it when

- You are on CPython 3.12 or earlier and need markdown-it-compatible output faster than markdown-it-py

## Skip it when

- You run CPython 3.13 or newer: there are no wheels, and pyromark reports a source build crashing on 3.14
- You write markdown-it-py plugins in Python; parser plugins cannot be added from Python
- You need a token stream: markdown-it.rs produces a node tree instead

## How it is fast

markdown-it.rs parses directly into a Rust node tree and renders it in Rust, so the per-token rule dispatch and Token objects that markdown-it-py runs in the interpreter are skipped; only the final HTML or tree crosses into Python.

## What it costs

- Plugins only from the Rust side
- A different output model (node tree, not tokens) from markdown-it-py

## Problems with the evidence

- No hardware, OS or library versions for the table
- Marked beta; last release 0.4.0 in October 2024, with no commits since
- No wheels for CPython 3.13+, and a third party reports the source build crashing on 3.14

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> For example, benchmarking the two libraries when parsing the CommonMark Spec file, markdown-it-pyrs is **20x faster than markdown-it-py**.
>
> — [github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf…](https://github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf03c0095a48c10a9f597/README.md)

> markdown-it-pyrs | 5.217   | 7.969   | 5.968   | 85
>
> — [github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf…](https://github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf03c0095a48c10a9f597/README.md)

> markdown-it-py   | 122.696 | 143.246 | 131.431 | 7
>
> — [github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf…](https://github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf03c0095a48c10a9f597/README.md)

> **Currently in Beta, feedback welcome!**
>
> — [github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf…](https://github.com/chrisjsewell/markdown-it-pyrs/blob/86cf6f4c87bdbc7eac9cf03c0095a48c10a9f597/README.md)

> markdown-it-pyrs is left out: it has no wheels for Python 3.13 and newer, and a build from source crashes on 3.14.
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

</details>
