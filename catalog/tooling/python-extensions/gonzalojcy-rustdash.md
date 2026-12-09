# rustdash (Rust-backed lodash-style helpers for Python, against pydash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Lodash-style helper functions for Python implemented in Rust that beat pydash by 1.1-46x but lose to plain Python builtins on sum, mean, unique and camel_case.

| | |
|---|---|
| **Beats** | pydash (pure-Python lodash port) and plain Python (builtins such as sum, max, list comprehensions) |
| **Claimed result** | 10 iterations; rustdash vs plain Python vs pydash: camel_case (10k) 2230 ms vs 462 ms vs 2708 ms (0.2x / 1.2x); snake_case 2049 vs 2514 vs 2290 ms (1.2x / 1.1x); sum (100k ints) 14 vs 7 vs 629 ms (0.5x / 46x); mean 17 vs 8 vs 623 ms (0.4x / 37x); max 12 vs 13 vs 187 ms (1.1x / 15x); flatten_deep (10k nested) 15 vs 139 vs 173 ms (9.6x / 12x); unique (50k) 17 vs 16 vs 22 ms (0.9x / 1.3x); get (deep path) 0.02 vs 0.05 vs 0.1 ms (2.5x / 9x); omit (1k keys) 1.3 vs 1.4 vs 18 ms (1.1x / 14x). README summary: 'rustdash wins 7/17', 'Average speedup vs pydash: 31x'; mean of the 11 listed pydash ratios is 13x (derived from page data) |
| **Workload** | String case conversion over 10k strings, sum/mean/max over 100k numbers, array helpers over 10k-80k elements and object helpers on small dicts, each run 10 times |
| **Metric** | total time for 10 iterations (lower is better) |
| **Toolchain** | PyO3 0.23, maturin |
| **Last commit** | 2026-02-03 |
| **Platforms** | CPython wheels built with maturin |
| **Install** | pip install rustdash |
| **Links** | [repository](https://github.com/gonzalojcy/rustdash) · [documentation](https://pypi.org/project/rustdash/) · [benchmark](https://github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1f9103cf2b/README.md) |

## Verdict

Against pydash most rows hold (12-46x on numeric and nested-list helpers), but against plain Python, the real default for sum, mean, max or camel-casing, rustdash is slower on 4 of the 11 published rows, camel_case taking 2230 ms against 462 ms. The summary lines do not match the table: it claims 7/17 wins over 11 rows, and the stated 31x average speedup over pydash is about 13x when computed from the table.

**Why tier C:** First-party table with no hardware, Python or pydash version; the benchmark script is not in the repository.

## Use it when

- You already call pydash on large lists or nested structures (flatten_deep, deep get/omit) in a hot loop

## Skip it when

- Plain Python or the standard library already does the job: sum, statistics.mean, max, set-based dedupe and str methods were as fast or faster in the project's own table
- You need pydash's full API; rustdash covers a subset

## How it is fast

Helpers convert Python lists and dicts into Rust values, do the work in compiled code and convert back. That wins over pydash's generic, heavily layered pure-Python implementations, but the conversion costs more than CPython's C builtins (sum, max) spend on the whole job.

## What it costs

- Compiled wheel instead of a pure-Python package
- Every call copies data across the Python/Rust boundary

## Problems with the evidence

- No hardware, Python version or pydash version given, and no benchmark script in the repository
- README summary figures (7/17 wins, 31x average) do not match the 11-row table
- camel_case is about five times slower than the plain-Python version in the same table

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Comparison against pure Python and [pydash](https://github.com/dgilland/pydash) (10 iterations, 100k elements for numbers, 10k-80k for arrays):
>
> — [github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1…](https://github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1f9103cf2b/README.md)

> | Strings | `camel_case` (10k) | 2230 ms | 462 ms | 2708 ms | 0.2x | 1.2x | | Strings | `snake_case` (10k) | 2049 ms | 2514 ms | 2290 ms | **1.2x** | 1.1x | | Numbers | `sum` (100k ints) | 14 ms | 7 ms | 629 ms | 0.5x | **46x** | | Numbers | `mean` (100k) | 17 ms | 8 ms | 623 ms | 0.4x | **37x** | | Numbers | `max` (100k) | 12 ms | 13 ms | 187 ms | **1.1x** | **15x** | | Arrays | `flatten_deep` (1…
>
> — [github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1…](https://github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1f9103cf2b/README.md)

> - **rustdash wins 7/17** benchmarks against pure Python - **Average speedup vs pydash: 31x**
>
> — [github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1…](https://github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1f9103cf2b/README.md)

> pyo3 = { version = "0.23", features = ["extension-module", "generate-import-lib"] }
>
> — [github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1…](https://github.com/GonzaloJCY/rustdash/blob/2b6e7733ac608fe1534262b3068afc1f9103cf2b/Cargo.toml)

</details>
