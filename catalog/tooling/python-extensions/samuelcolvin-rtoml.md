# rtoml (TOML for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust core (PyO3, built on the toml crate) with a Python API` · `MIT` · 🟢 active

> Rust-backed TOML library for Python; independently about 4x faster than the standard library's tomllib at loading, and the fastest dumper measured.

| | |
|---|---|
| **Beats** | tomllib from the Python 3.13 standard library for loading (it has no dumping); tomli 2.5.0 and tomli_w 1.2.0, the packages tomllib came from, for both directions |
| **Claimed result** | rtoml README: the fastest Python TOML libraries at the time of writing. toml-bench, 5000 iterations on rtoml's test document: loading rtoml 0.59s vs tomllib 2.72s and tomli 1.03s, dumping 0.15s vs tomli_w 1.06s; on tomli's benchmark document: loading 0.46s vs 1.86s and 0.72s, dumping 0.23s vs 0.67s. Ratios: loading 4.6x and 4.0x tomllib, 1.7x and 1.6x tomli; dumping 7.1x and 2.9x tomli_w (derived from page data) |
| **Workload** | Load a TOML document from a string and dump the loaded data back, 5000 times each, for two documents: rtoml's tests/data.toml and tomli's benchmark/data.toml. |
| **Metric** | time |
| **Toolchain** | Python 3.13.14; rtoml 0.13.0, tomli 2.5.0, tomli_w 1.2.0 |
| **Measured** | 2026-10-08 |
| **Last commit** | 2026-10-11 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install rtoml |
| **Links** | [repository](https://github.com/samuelcolvin/rtoml) · [documentation](https://pypi.org/project/rtoml/) · [benchmark](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md) |

## Verdict

rtoml says it is the fastest Python TOML library and points to toml-bench, an independent comparison. toml-bench's October 2026 report bears it out: rtoml loads 4.0x-4.6x faster than the standard library's tomllib and 1.6x-1.7x faster than tomli, and dumps 2.9x-7.1x faster than tomli_w, on both test documents (derived from page data). The margin over tomli is modest because current tomli wheels are compiled.

**Why tier B:** toml-bench is maintained by a third party, with public code and every library version and the Python version stated, but no hardware; it measured rtoml 0.13.0 rather than the current 0.14.0.

## Use it when

- You load or write many or large TOML files from Python, where tomllib's interpreter-speed parser shows
- You need to write TOML: tomllib only reads, and rtoml dumped 2.9x-7.1x faster than tomli_w

## Skip it when

- You read a config file once at startup: the standard library's tomllib needs no dependency and the time is negligible
- You need to round-trip comments and formatting: use tomlkit, which preserves them (and was the slowest loader measured)

## How it is fast

Parsing is done by the Rust toml crate and the result is converted straight into Python dicts, lists and datetimes, instead of a character-by-character parser running in the interpreter. Since 0.14.0 dumping writes TOML text directly from Python objects instead of going through serde.

## What it costs

- A compiled dependency, where tomllib ships with Python 3.11+
- Does not preserve comments or formatting on round-trip
- Its None handling (dumping None as a configurable string) differs from other TOML libraries, which reject None

## Problems with the evidence

- toml-bench measured rtoml 0.13.0 three days before 0.14.0 changed how it dumps, so the dumping numbers may not reflect the current release
- No hardware is stated, and the numbers are totals over 5000 iterations of two small documents
- In the same report rtoml 0.13.0 failed 7 of 187 valid toml-test v1.5.0 cases against tomllib's 5; the README's claim of passing every TOML 1.1 test refers to the current release
- tomllib was measured on Python 3.13; tomli's compiled wheels were faster than the standard library copy, so the margin over the fastest pure-Python-derived option is 1.6x-1.7x for loading

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> * Performance: see [github.com/pwwang/toml-bench](https://github.com/pwwang/toml-bench) -   rtoml is the fastest Python TOML libraries at the time of writing.
>
> — [github.com/samuelcolvin/rtoml/blob/01d4d46f2794f04cfc190dbbb4698797…](https://github.com/samuelcolvin/rtoml/blob/01d4d46f2794f04cfc190dbbb4698797c0de50c2/README.md)

> |<a target="_blank" href="https://github.com/hukkin/tomli">tomli/tomli_w</a>|2.5.0; **tomli_w**: 1.2.0|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://github.com/samuelcolvin/rtoml">rtoml</a>|0.13.0|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://docs.python.org/3/library/tomllib.html">tomllib</a>|(Python 3.13.14)|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> ### Running speed with data provided by `rtoml`  Test the speed of loading and dumping the loaded using data provided by `rtoml`
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://github.com/hukkin/tomli">tomli/tomli_w</a>|1.03s (5000 iterations)|1.06s (5000 iterations)|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://github.com/samuelcolvin/rtoml">rtoml</a>|0.59s (5000 iterations)|0.15s (5000 iterations)|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://docs.python.org/3/library/tomllib.html">tomllib</a>|2.72s (5000 iterations)|Dumping not supported|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> ### Running speed with data provided by `tomli`  Test the speed of loading and dumping the loaded using data provided by `tomli`
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://github.com/hukkin/tomli">tomli/tomli_w</a>|0.72s (5000 iterations)|0.67s (5000 iterations)|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://github.com/samuelcolvin/rtoml">rtoml</a>|0.46s (5000 iterations)|0.23s (5000 iterations)|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> |<a target="_blank" href="https://docs.python.org/3/library/tomllib.html">tomllib</a>|1.86s (5000 iterations)|Dumping not supported|
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> *180/187 (96.26%) passed*
>
> — [github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f…](https://github.com/pwwang/toml-bench/blob/f14a6011a286223a50837fcc413b9684f2ceb22e/README.md)

> it passes all the [standard TOML tests](https://github.com/toml-lang/toml-test) for TOML 1.1
>
> — [github.com/samuelcolvin/rtoml/blob/01d4d46f2794f04cfc190dbbb4698797…](https://github.com/samuelcolvin/rtoml/blob/01d4d46f2794f04cfc190dbbb4698797c0de50c2/README.md)

</details>
