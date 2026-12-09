# unref (Python dead-code finder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (built on Ruff's Python parser), distributed as a Python package` · `MIT` · 🟢 active

> Python dead-code finder in Rust on Ruff's parser: 0.45 s on all of CPython against 15.29 s for vulture.

| | |
|---|---|
| **Beats** | vulture 2.16, the established Python dead-code finder (pure Python) |
| **Claimed result** | Whole CPython v3.15.0 tree: unref 0.7.0 0.45s vs vulture 2.16 15.29s; deadcode 2.6.3 and skylos 5.6.0 over the 30s limit; README: "20x faster than vulture" (about 34x, derived from page data) |
| **Workload** | Run each dead-code finder once over the whole CPython v3.15.0 source tree (about 2,300 Python files), 5 runs each, 30 s limit. |
| **Metric** | wall time per run |
| **Toolchain** | unref 0.7.0 from PyPI (maturin-built wheel) |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any platform with PyPI wheels; pre-commit and GitHub Actions |
| **Install** | uvx unref (or pip install unref) |
| **Links** | [repository](https://github.com/apakottur/unref) · [documentation](https://unref.readthedocs.io/) · [benchmark](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/scripts/benchmark.py) |

## Verdict

Checking all of CPython 3.15.0, unref 0.7.0 took 0.45 s against 15.29 s for vulture 2.16, about 34x, so the README's "20x faster" is conservative; deadcode and skylos did not finish within the 30 s limit. The tools report different sets of findings, so this is time per run, not per identical result.

**Why tier C:** First-party; the benchmark script is public and pins every tool version and the CPython tag, but the machine is not stated and the numbers are only in a chart.

## Use it when

- Dead-code checks in pre-commit or CI on large Python codebases
- You want framework-aware rules (pytest, Django, Pydantic) without whitelists

## Skip it when

- You rely on vulture's confidence scores or whitelist files

## How it is fast

Parses Python with Ruff's Rust parser and resolves references in compiled code across all files, instead of vulture's Python AST walk.

## Problems with the evidence

- Numbers appear only in an SVG chart; machine not stated
- Tools find different sets of unused names

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> - **Fast**: 20x faster than [vulture](https://github.com/jendrikseipp/vulture), it checks all of CPython's Python code in
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/README.md)

> font-weight="bold">0.45s</text>
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/assets/benchmark.svg)

> <text x="80" y="63" text-anchor="end">vulture</text><rect class="bar" x="90" y="48" width="234.4" height="22" rx="3"/><text x="332.4" y="63">15.29s</text>
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/assets/benchmark.svg)

> <text x="558.0" y="99">>30s</text>
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/assets/benchmark.svg)

> _CPYTHON_TAG = "v3.15.0"
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/scripts/benchmark.py)

> "unref": ("unref==0.7.0", []),
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/scripts/benchmark.py)

> "vulture": ("vulture==2.16", ["."]),
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/scripts/benchmark.py)

> "deadcode": ("deadcode==2.6.3", ["."]),
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/scripts/benchmark.py)

> "skylos": ("skylos==5.6.0", [".", "--no-upload", "--no-cache"]),
>
> — [github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf5…](https://github.com/Apakottur/unref/blob/60dd2f17ea9b37c44b242a80ce8320e6cf54db2d/scripts/benchmark.py)

</details>
