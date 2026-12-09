# PyHeck (Python bindings to heck)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings to heck)` · `MIT` · 🔴 abandoned

> Python case-conversion functions backed by Rust's heck; 3.5-8.5x faster than inflection single-threaded in its own benchmark, unmaintained since 2022.

| | |
|---|---|
| **Beats** | inflection (pure-Python case conversion, inflection.underscore) |
| **Claimed result** | '5-10x performance benefits' over inflection; bench.json means: snake 1.11 µs vs underscore 9.46 µs on 'DeviceType' (8.5x), 1,000,000-character string 63.7 ms vs 223.5 ms (3.5x), 100,000 strings with parallel snake_many 23.0 ms vs 618.2 ms (27x) (derived from page data) |
| **Workload** | snake_case conversion of 'DeviceType', of 'DeviceType' repeated 100,000 times, and of a list of 100,000 copies, against inflection.underscore |
| **Metric** | Mean time per call (pytest-benchmark) |
| **Measured** | 2022-01 |
| **Last commit** | 2022-07-18 |
| **Platforms** | CPython 3.7+ (abi3 wheels) |
| **Install** | pip install pyheck |
| **Links** | [repository](https://github.com/kevinheavey/pyheck) · [documentation](https://kevinheavey.github.io/pyheck/) · [benchmark](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.json) |

## Verdict

The docs claim '5-10x performance benefits' over inflection. The committed pytest-benchmark means show 8.5x for a short string (1.11 µs vs 9.46 µs) but only 3.5x for a 1,000,000-character string (63.7 ms vs 223.5 ms); the 27x for 100,000 strings comes from snake_many running in parallel against a single-threaded list comprehension. The two libraries also give different results on some inputs, and PyHeck has not been updated since July 2022.

**Why tier C:** First-party pytest-benchmark script and saved results in the repository, but no hardware, Python version or run date beyond the commit.

## Use it when

- Converting large batches of identifiers between snake_case, camelCase and similar in Python

## Skip it when

- You depend on inflection's exact output or its pluralisation helpers
- Long-term projects that need a maintained dependency

## How it is fast

Each call crosses into compiled Rust (heck) instead of running inflection's regex substitutions in Python; the _many variants convert a list in parallel with rayon.

## What it costs

- Binary wheel dependency
- Different function set from inflection

## Problems with the evidence

- Long-string speedup (3.5x) is below the claimed 5-10x
- The 27x batch figure compares parallel Rust with single-threaded Python
- Output can differ from inflection on edge cases, as the docs warn

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> PyHeck offers `5-10x performance benefits <https://gist.github.com/kevinheavey/eb97728437ebd0fc9bdbd94da61347f5>`_ over the established case conversion library, `inflection <https://github.com/jpvanhal/inflection>`_.
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/docs/index.rst)

> So be careful to check edge cases in whichever library you choose.
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/docs/index.rst)

> "name": "test_snake",     "mean": 1.1085157303173396e-06
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.json)

> "name": "test_inflection_underscore",     "mean": 9.456906456645944e-06
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.json)

> "name": "test_snake_long_sentence",     "mean": 0.0636802000004132
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.json)

> "name": "test_inflection_underscore_long_sentence",     "mean": 0.22349539999995613
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.json)

> "name": "test_snake_many",     "mean": 0.022970002631106917
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.json)

> "name": "test_inflection_underscore_many",     "mean": 0.6182396799995331
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.json)

> val = "DeviceType" * 100_000
>
> — [github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f1…](https://github.com/kevinheavey/pyheck/blob/3d1add480812d95851972aa0e08dc0f11479fb7a/bench.py)

</details>
