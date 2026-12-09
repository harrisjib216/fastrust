# pyromark (Markdown to HTML, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3, pulldown-cmark) with a Python API` · `MIT` · 🟢 active

> pulldown-cmark for Python; renders Markdown to HTML 86-367x faster than the pure-Python parsers (mistune, markdown-it-py, Markdown) and 2.6x faster than cmarkgfm.

| | |
|---|---|
| **Beats** | Pure-Python Markdown renderers: mistune 3.3.4, markdown-it-py 4.2.0, Markdown 3.11.1, mistletoe 1.6.0, markdown2 2.5.5, marko 2.2.4; also cmarkgfm (C) and comrak (Rust) |
| **Claimed result** | Seconds to render Rust's INSTALL.md 1000 times (times slower than pyromark): marko 12.675 (367), markdown2 6.050 (175), mistletoe 3.928 (114), markdown 3.925 (114), markdown-it-py 3.356 (99), mistune 2.951 (86), cmarkgfm 0.090 (2.6), comrak 0.088 (2.6), pyromark 0.034 |
| **Workload** | Convert one real Markdown file (Rust 1.82.0's INSTALL.md) to HTML 1,000 times per round, 30 rounds in random library order; medians reported. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 9900X |
| **Toolchain** | CPython 3.14; pyromark 0.10.0 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install pyromark |
| **Links** | [repository](https://github.com/monosans/pyromark) · [documentation](https://monosans.github.io/pyromark/) · [benchmark](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md) |

## Verdict

The published table matches the README: rendering Rust's INSTALL.md 1,000 times takes 0.034 s with pyromark against 2.951 s for mistune (86x) up to 12.675 s for marko (367x), and markdown-it-py and Markdown are 99x and 114x slower. Against compiled alternatives the margin is 2.6x (cmarkgfm, comrak). The benchmark script is on the same page, so it can be rerun.

**Why tier A:** First-party, but the full benchmark script, library versions, CPU and Python version are published, and the method (30 randomized rounds, medians of per-round ratios) is described.

## Use it when

- You render CommonMark (with GFM-style extensions) to HTML in bulk or per request from Python
- You render from several threads: html and write_html release the GIL

## Skip it when

- You depend on Python-level extension APIs (Markdown's extensions, mistune or markdown-it-py plugins) that a compiled parser cannot load
- You render untrusted Markdown and rely on the renderer to sanitize: pyromark's output is not sanitized

## How it is fast

pulldown-cmark is a pull parser that streams events into an HTML writer without building a document tree, all in Rust; pyromark makes one call per document and releases the GIL while rendering, while the pure-Python libraries tokenize with regular expressions and build token or node objects in the interpreter.

## What it costs

- No plugin system in Python; options are the fixed pulldown-cmark flags
- A compiled dependency

## Problems with the evidence

- First-party benchmark on a single document and machine
- The comparison is CommonMark rendering; libraries with different dialects (Markdown, markdown2) produce different HTML

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> 2.6x faster than [cmarkgfm](https://pypi.org/project/cmarkgfm/) (C) and [comrak](https://pypi.org/project/comrak/) (Rust). 86x to 367x faster than pure Python parsers:
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/README.md)

> Time to render [Rust's INSTALL.md](https://raw.githubusercontent.com/rust-lang/rust/refs/tags/1.82.0/INSTALL.md) to HTML 1000 times, on Python 3.14 and an AMD Ryzen 9 9900X:
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | marko          | 2.2.4      | Python     | 12.675  | 367                        |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | markdown2      | 2.5.5      | Python     | 6.050   | 175                        |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | mistletoe      | 1.6.0      | Python     | 3.928   | 114                        |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | markdown       | 3.11.1     | Python     | 3.925   | 114                        |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | markdown-it-py | 4.2.0      | Python     | 3.356   | 99                         |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | mistune        | 3.3.4      | Python     | 2.951   | 86                         |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | cmarkgfm       | 2025.10.22 | C          | 0.090   | 2.6                        |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | comrak         | 0.0.16     | Rust       | 0.088   | 2.6                        |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> | pyromark       | 0.10.0     | Rust       | 0.034   | 1                          |
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

> Each library ran once per round, in random order, for 30 rounds. The table shows medians.
>
> — [github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04…](https://github.com/monosans/pyromark/blob/19fcf3fe8a32cf394f22e838bd87dcb04d79777d/docs/performance.md)

</details>
