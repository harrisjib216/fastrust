# undocx (Rust DOCX-to-Markdown converter with Python bindings, against pandoc and markitdown)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Documents, PDF and office formats](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust with PyO3 Python bindings` · `MIT` · 🟡 stale

> Rust DOCX-to-Markdown converter whose 16.5x-over-pandoc claim times pandoc process start-up per tiny file against an in-process call.

| | |
|---|---|
| **Beats** | pandoc (docx to markdown) and Microsoft's markitdown, the usual ways to turn Word files into Markdown for LLM pipelines |
| **Claimed result** | 39 DOCX files × 10 iterations, average ms per file: undocx 3.34, markitdown 18.25, pandoc 55.08 (README: 16.5x faster than pandoc and 5.5x faster than markitdown) |
| **Workload** | Converting pandoc's 39 DOCX test fixtures to Markdown, 10 passes each |
| **Metric** | wall time per file (average, median, min, max) measured from Python with perf_counter |
| **Last commit** | 2026-03-23 |
| **Platforms** | Rust crate and Python wheels (PyPI) |
| **Install** | pip install undocx (or cargo add undocx) |
| **Links** | [repository](https://github.com/KimSeogyu/undocx) · [documentation](https://docs.rs/undocx) · [benchmark](https://github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e766b21/README.md) |

## Verdict

Neither comparison isolates conversion. The script times pandoc as a fresh subprocess per file, so the 55 ms average is mostly process start-up against an in-process call to undocx's Python binding, and it builds a new MarkItDown() converter object inside every timed markitdown call. The inputs are pandoc's 39 tiny test fixtures (about 11 KB each), so per-call overhead dominates both baselines; no machine is stated.

**Why tier C:** First-party; the benchmark script and test files are in the repository, but no hardware, OS or tool versions are given.

## Use it when

- You convert many DOCX files to Markdown inside a Python process and want tables, footnotes, comments and track changes kept

## Skip it when

- You need pandoc's other output formats or its filter ecosystem
- You batch-convert with a long-running pandoc or markitdown instance, which the benchmark did not test

## How it is fast

Unzips and walks the DOCX XML in Rust and writes Markdown directly, called in-process from Python; pandoc pays Haskell process start-up and a full document AST per invocation, and markitdown goes through mammoth's HTML and then markdownify.

## What it costs

- Markdown output only
- Single-maintainer project

## Problems with the evidence

- pandoc is launched as a new process for every file
- markitdown's converter object is constructed inside each timed call
- Inputs are small pandoc test fixtures, not real-world documents; no hardware or versions given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **undocx** | **3.34** | **3.22** | **2.89** | **5.46** | | markitdown | 18.25 | 17.45 | 14.63 | 41.81 | | pandoc | 55.08 | 54.11 | 40.31 | 69.51 |
>
> — [github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e…](https://github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e766b21/README.md)

> **undocx is 16.5x faster than pandoc and 5.5x faster than markitdown.**
>
> — [github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e…](https://github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e766b21/README.md)

> Measured on 39 DOCX files × 10 iterations
>
> — [github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e…](https://github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e766b21/README.md)

> def run_pandoc(path: Path):     subprocess.run(         ["pandoc", str(path), "-t", "markdown", "-o", "/dev/null"],
>
> — [github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e…](https://github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e766b21/examples/benchmark_comparison.py)

> def run_markitdown(path: Path):     from markitdown import MarkItDown     md = MarkItDown()     md.convert(str(path))
>
> — [github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e…](https://github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e766b21/examples/benchmark_comparison.py)

>     docx_dir   = ./tests/pandoc
>
> — [github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e…](https://github.com/KimSeogyu/undocx/blob/6fc04c90a1d406d6300a99b7e4805e882e766b21/examples/benchmark_comparison.py)

</details>
