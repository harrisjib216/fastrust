# Synalog (Rust rewrite of the Logica Datalog-to-SQL compiler for Python, against Python Logica)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3) with a Python API` · `Apache-2.0` · 🟢 active

> Rust rewrite of Google's Logica Datalog-to-SQL compiler for Python that parsed 52x and compiled 51x faster than Logica over its 4,769-program test suite in six SQL dialects.

| | |
|---|---|
| **Beats** | Google's Logica (Python package, 1.3.1415926535897 in the lock file), the Python Datalog-family language that Synalog forks, called in-process through its parser and compiler modules |
| **Claimed result** | 28,614 program-engine pairs: parse 230491 ms vs 4138 ms (52.1x geomean, 51.5x median); compile 1117664 ms vs 25664 ms (50.9x geomean, 48.8x median). Compile speedup by engine: sqlite 50.4x, duckdb 102.0x, psql 54.9x, bigquery 41.8x, trino 38.4x, presto 38.3x |
| **Workload** | Parsing and compiling every fixture of Synalog's compiler test suite (4,769 programs) for six SQL dialects (sqlite, duckdb, psql, bigquery, trino, presto), with the same @Engine-annotated source given to both implementations in one Python process |
| **Metric** | fastest of 3 runs after a warm-up per program; geometric mean and median of per-program speedups; summed wall time as context |
| **Toolchain** | synalog PyO3 extension vs logica 1.3.1415926535897 (Python) |
| **Measured** | 2026-10-24 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Python wheels (PyPI) |
| **Install** | pip install synalog |
| **Links** | [repository](https://github.com/synalinks/synalog) · [documentation](https://synalinks.github.io/synalog/) · [benchmark](https://github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e5b588db/docs/benchmark/summary.md) |

## Verdict

Over the compiler test suite (4,769 programs, each compiled for six SQL dialects), the PyO3 extension parsed programs 52.1x faster (geometric mean of per-program speedups; median 51.5x) and compiled them 50.9x faster (median 48.8x), with compile speedups per engine from 38.3x (presto) to 102.0x (duckdb). Summed times tell the same story: 230.5 s against 4.1 s to parse and 1,117.7 s against 25.7 s to compile. Only compilation is measured; the SQL then runs on the same database either way.

**Why tier C:** First-party; the script, raw per-program JSON and Logica version (lock file) are published and timings are the fastest of three runs after a warm-up, but the machine is not stated.

## Use it when

- An agent or service generates, validates and compiles Logica-style rules in a loop, where Logica's tens of milliseconds per program add up
- You want compile-time verification (safety, stratification, recursion checks) before queries reach the database

## Skip it when

- You compile a handful of programs once and the SQL's execution time dominates
- You depend on Logica features Synalog dropped, such as positional attributes

## How it is fast

The parser, type inference and SQL generator are compiled Rust instead of Logica's Python, which parses with hand-written recursive string scanning and builds SQL through dictionaries of Python objects; the extension is called in-process, so only the call boundary is paid on the Python side.

## What it costs

- A different language dialect from upstream Logica, so programs may need changes
- A compiled extension instead of a pure-Python package

## Problems with the evidence

- Compile time only; query execution happens in the target database and is unaffected
- Synalog is a fork with language differences (mandatory named attributes); some fixtures did not compile under Logica (27,325 of 28,614 pairs were compared for compilation)
- Machine not stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Parse | 230491 ms | 4138 ms | **52.1x** | 51.5x | | Compile | 1117664 ms | 25664 ms | **50.9x** | 48.8x |
>
> — [github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e…](https://github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e5b588db/docs/benchmark/summary.md)

> | sqlite | 4769 | 51.7x | 50.4x | 2055 ms | | duckdb | 4769 | 52.0x | 102.0x | 2010 ms | | psql | 4769 | 52.2x | 54.9x | 2011 ms | | bigquery | 4769 | 52.7x | 41.8x | 2017 ms | | trino | 4769 | 52.0x | 38.4x | 2012 ms | | presto | 4769 | 52.0x | 38.3x | 2026 ms |
>
> — [github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e…](https://github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e5b588db/docs/benchmark/summary.md)

> *Last run: 2026-10-24 21:00:49, 28614 programs from the compiler test suite. Each measurement is the fastest of 3 runs after a warm-up;
>
> — [github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e…](https://github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e5b588db/docs/benchmark/summary.md)

> The Rust core is benchmarked against the original Python Logica implementation on every program of the compiler test suite (28,614 programs across 6 engines).
>
> — [github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e…](https://github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e5b588db/README.md)

> "valid_compile_tests": 27325
>
> — [github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e…](https://github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e5b588db/docs/benchmark/results.json)

>     start = time.perf_counter()     parsed = logica_parse.ParseFile(source)['rule']     program = universe.LogicaProgram(parsed, user_flags={})
>
> — [github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e…](https://github.com/synalinks/synalog/blob/0b198769fc37027390ff8a24df1a06e9e5b588db/benchmark.py)

</details>
