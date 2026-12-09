# fast-walk (Rust reimplementation of Python's ast.walk)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Drop-in replacements for ast.walk that return the same node set hundreds of times faster, plus frontier walks for NodeVisitor-style code.

| | |
|---|---|
| **Beats** | ast.walk from the Python standard library (CPython 3.13) |
| **Claimed result** | AST of difflib.py (~2000 lines, ~4300 nodes) on CPython 3.13: ast.walk ~1.9 ms; pure-Python equivalent ~400 µs (~5×); fast_walk.walk_dfs ~5.6 µs (~340×); walk_unordered ~4.3 µs (~440×) |
| **Workload** | Collecting every node of the parsed AST of the stdlib difflib.py module, repeated on the same tree |
| **Metric** | minimum time per walk |
| **Hardware** | Not stated (single pinned CPU, performance governor) |
| **OS** | Linux |
| **Toolchain** | CPython 3.13; release profile opt-level 3, lto = true, codegen-units = 1 |
| **Last commit** | 2026-11-20 |
| **Platforms** | CPython 3.13+ |
| **Install** | pip install fast-walk |
| **Links** | [repository](https://github.com/reflex-dev/fast-walk) · [documentation](https://pypi.org/project/fast-walk/) · [benchmark](https://github.com/reflex-dev/fast-walk/blob/e3f8a0e269d4a6452e5a3f01db9dbca7d3e0b1b4/README.md#performance) |

## Verdict

Walking the AST of difflib.py (about 4,300 nodes) takes about 5.6 µs with walk_dfs and 4.3 µs with walk_unordered, against about 1.9 ms for list(ast.walk(...)), roughly 340x and 440x; the stdlib generator is itself about 5x slower than a plain recursive Python walk, so much of the gap is ast.walk's own overhead.

**Why tier C:** First-party; the harness (pytest-codspeed) and the input are public and the run was pinned to one CPU with the performance governor, but the CPU is not named and the times are rounded approximations.

## Use it when

- Linters, code generators or analysis tools that call ast.walk many times over large trees

## Skip it when

- You need a defined visit order with walk_unordered, or trees built by transformers with keyword arguments in other orders (use the frontier helpers instead)
- Python older than 3.13

## How it is fast

The walk reads child fields by position from each node's instance dict with per-type field tables cached per thread and batched prefetching of dict metadata, building the result list in Rust instead of ast.walk's generator calling iter_child_nodes and getattr for every field.

## What it costs

- Depends on CPython object layout, hence the 3.13+ floor

## Problems with the evidence

- The stdlib baseline is a generator; even a pure-Python recursive walk is about 5x faster, so the gain over well-written Python is about 70-90x (derived from page data)
- CPU not named; one small tree that fits in cache

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Benchmark on CPython 3.13, walking the AST of `difflib.py` (~2000 lines, ~4300 unique AST nodes), best-of-N run pinned to a single CPU with the `performance` governor:
>
> — [github.com/reflex-dev/fast-walk/blob/e3f8a0e269d4a6452e5a3f01db9dbc…](https://github.com/reflex-dev/fast-walk/blob/e3f8a0e269d4a6452e5a3f01db9dbca7d3e0b1b4/README.md)

> | `ast.walk` (stdlib)        | ~1.9 ms  | 1×       | | pure-Python equivalent     | ~400 µs  | ~5×      | | `fast_walk.walk_dfs`       | ~5.6 µs  | ~340×    | | `fast_walk.walk_unordered` | ~4.3 µs  | ~440×    |
>
> — [github.com/reflex-dev/fast-walk/blob/e3f8a0e269d4a6452e5a3f01db9dbc…](https://github.com/reflex-dev/fast-walk/blob/e3f8a0e269d4a6452e5a3f01db9dbca7d3e0b1b4/README.md)

> Both `fast_walk` entry points are semantically equivalent to `list(ast.walk(node))` — they return the same set of AST nodes.
>
> — [github.com/reflex-dev/fast-walk/blob/e3f8a0e269d4a6452e5a3f01db9dbc…](https://github.com/reflex-dev/fast-walk/blob/e3f8a0e269d4a6452e5a3f01db9dbca7d3e0b1b4/README.md)

</details>
