# psqlparse-rs (drop-in sqlparse replacement with a Rust lexer and splitter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) lexer and splitter with SIMD dispatch; grouping, filters and formatter in Python` · `BSD-3-Clause` · 🟢 active

> A sqlparse-compatible package whose Rust lexer and splitter make split about 80-97x and tokenize about 17-26x faster; parse and format gain about 2x.

| | |
|---|---|
| **Beats** | sqlparse 0.6.1 (pure Python) |
| **Claimed result** | split (simple) 266.21 µs vs 2.74 µs (97.1x) x86-64, 81.5x M4; split 200 statements 76.6x / 83.3x; tokenize 24.8x / 25.6x simple, 18.8x / 17.2x batch; parse 2.4x / 2.5x; format 1.9x / 2.0x |
| **Workload** | One 4-line SELECT with a JOIN, and a batch of 200 SELECT statements, through split, tokenize, parse and format (upper-case keywords, reindent) |
| **Metric** | median of 5 batches of mean per-call time in µs, after 5 warm-up calls |
| **Hardware** | Unnamed x86-64 machine and an Apple M4 |
| **Toolchain** | sqlparse 0.6.1 |
| **Last commit** | 2026-11-28 |
| **Platforms** | cp39-abi3 wheels for Linux, macOS and Windows; free-threaded Python ready |
| **Install** | pip install psqlparse-rs |
| **Links** | [repository](https://github.com/gatewaytofredom/psqlparse-rs) · [documentation](https://pypi.org/project/psqlparse-rs/) · [benchmark](https://github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b38e2cdd277d60c889f6/README.md) |

## Verdict

The committed benchmarks/bench.py is like for like: the same SQL strings and the same API calls, a warm-up, a median of 5 batches, single-threaded, and no caching in the source. The big numbers are for the paths done in Rust: split 266.21 µs vs 2.74 µs (97.1x) on x86-64 and 81.5x on an Apple M4, 200-statement split 76.6x / 83.3x, tokenize 17.2x to 25.6x. parse and format still run sqlparse-style grouping and filters in Python, so they gain only 1.9x to 2.5x. The '97x' headline is the best single row (one short statement); the CPU model and the Python and Rust versions are not given.

**Why tier C:** First-party with a runnable script; hardware given only as 'x86-64' and 'Apple M4', no toolchain versions.

## Use it when

- You call sqlparse.split or tokenize in a hot path (migrations, linters, log processing)

## Skip it when

- Your work is mostly parse/format, where the gain is only about 2x

## How it is fast

Lexing and statement splitting run in Rust with SIMD byte scanning; only the resulting strings or tokens cross back into Python.

## What it costs

- Grouping and formatting are still in Python, which limits parse/format speedups

## Problems with the evidence

- 97x is the best row (split of one short statement)
- CPU model and Python/Rust versions not stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | `split` (simple) | 266.21 µs | **2.74 µs** (97.1x) | 189.65 µs | **2.33 µs** (81.5x) | | `split` (200 statements) | 24,106.30 µs | **314.64 µs** (76.6x) | 17,675.32 µs | **212.17 µs** (83.3x) | | `tokenize` (simple) | 152.38 µs | **6.16 µs** (24.8x) | 133.18 µs | **5.21 µs** (25.6x) | | `tokenize` (200 statements) | 16,515.92 µs | **878.75 µs** (18.8x) | 13,127.40 µs | **761.33 µs** (17.2x) | | …
>
> — [github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b3…](https://github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b38e2cdd277d60c889f6/README.md)

> Measured against `sqlparse` 0.6.1 (`benchmarks/bench.py`):
>
> — [github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b3…](https://github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b38e2cdd277d60c889f6/README.md)

> | Workload | `sqlparse` (x86-64) | `psqlparse` (x86-64) | `sqlparse` (Apple M4) | `psqlparse` (Apple M4) |
>
> — [github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b3…](https://github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b38e2cdd277d60c889f6/README.md)

>     for _ in range(5):         fn()     times = []     for _ in range(5):
>
> — [github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b3…](https://github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b38e2cdd277d60c889f6/benchmarks/bench.py)

>     f"SELECT id, name, 'val_{i}' FROM tbl_{i % 10} WHERE active = 1 AND score > {i * 1.5};" for i in range(200)
>
> — [github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b3…](https://github.com/gatewaytofredom/psqlparse-rs/blob/faa99d13d2cfb0fce021b38e2cdd277d60c889f6/benchmarks/bench.py)

</details>
