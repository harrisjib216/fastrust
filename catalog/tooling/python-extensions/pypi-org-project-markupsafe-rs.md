# markupsafe-rs (Rust reimplementation of MarkupSafe, from the 'Rusputyn' batch of PyPI packages)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3)` · `BSD-3-Clause` · ⚪ unknown

> Rust MarkupSafe clone from a batch of same-day 'Rusputyn' PyPI uploads whose 10-30x table is labelled 'expected' in its own sdist and ignores MarkupSafe's C extension.

| | |
|---|---|
| **Beats** | MarkupSafe, which on CPython already escapes through its C extension (markupsafe._speedups); the README compares against 'pure Python' |
| **Claimed result** | README, ops/s, 'Python' vs 'Rust': escape simple string 250K vs 2.5M (10x); HTML chars 180K vs 3.6M (20x); 1KB text 45K vs 1.1M (24x); unicode 160K vs 3.2M (20x); Markup concatenation 400K vs 6.4M (16x); string methods 350K vs 3.5M (10x); template rendering 80K vs 2.4M (30x); headline '15-35x faster than pure Python' |
| **Workload** | Not published beyond the row labels |
| **Metric** | operations per second |
| **Toolchain** | PyO3 0.20 (from the sdist) |
| **Platforms** | CPython 3.8-3.14 wheels for some Linux, macOS arm64 and Windows targets |
| **Install** | pip install markupsafe-rs |
| **Links** | [documentation](https://pypi.org/project/markupsafe-rs/) · [benchmark](https://pypi.org/pypi/markupsafe-rs/json) |

## Verdict

The README's table looks generated rather than measured: the published sdist's IMPLEMENTATION_SUMMARY.md lists the same ranges as 'Expected Speedup' and still has 'Execute benchmarks' under next steps, the README says 'PyPI publishing (planned)' and points to a placeholder github.com/youruser repository, and no hardware, versions or raw results exist. The baseline is described as pure Python although MarkupSafe imports its C speedups module by default on CPython.

**Why tier D:** Round numbers in a README with no benchmark output, hardware or versions; the package's own sdist calls the speedups expected.

## Use it when

- Not recommended: no measured advantage over MarkupSafe's C speedups is published

## Skip it when

- Any production use: Jinja2 and Flask import markupsafe, not markupsafe_rs, and the package has no repository or issue tracker

## How it is fast

escape() checks for special characters, pre-allocates the output and builds the escaped string in Rust; MarkupSafe already does the same work in C on CPython.

## What it costs

- Different import name (markupsafe_rs), so frameworks that import markupsafe do not use it

## Problems with the evidence

- The sdist (markupsafe_rs-0.1.0.tar.gz) contains IMPLEMENTATION_SUMMARY.md with an 'Expected Performance' table and 'Execute benchmarks' as a next step
- Repository links are the placeholder github.com/youruser/markupsafe-rs
- Seven sibling packages uploaded the same day under the author name 'Rusputyn Contributors' (charset-normalizer-rs, packaging-rs, dateutil-rs, colorama-rs, tabulate-rs, humanize-rs, validators-rs) publish no numbers at all on PyPI
- MarkupSafe's own default on CPython is its C extension, not pure Python

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **408 million downloads/month** on PyPI • **15-35x faster** than pure Python
>
> — [pypi.org/pypi/markupsafe-rs/json](https://pypi.org/pypi/markupsafe-rs/json)

> | Escape simple string | 250K ops/s | 2.5M ops/s | **10x** | | Escape HTML chars | 180K ops/s | 3.6M ops/s | **20x** | | Escape long text (1KB) | 45K ops/s | 1.1M ops/s | **24x** | | Escape unicode | 160K ops/s | 3.2M ops/s | **20x** | | Markup concatenation | 400K ops/s | 6.4M ops/s | **16x** | | String methods | 350K ops/s | 3.5M ops/s | **10x** | | Template rendering | 80K ops/s | 2.4M ops/s | …
>
> — [pypi.org/pypi/markupsafe-rs/json](https://pypi.org/pypi/markupsafe-rs/json)

> git clone https://github.com/youruser/markupsafe-rs
>
> — [pypi.org/pypi/markupsafe-rs/json](https://pypi.org/pypi/markupsafe-rs/json)

> - 🚧 PyPI publishing (planned)
>
> — [pypi.org/pypi/markupsafe-rs/json](https://pypi.org/pypi/markupsafe-rs/json)

> The original MarkupSafe is already fast (with optional C extension), but markupsafe-rs takes it further:
>
> — [pypi.org/pypi/markupsafe-rs/json](https://pypi.org/pypi/markupsafe-rs/json)

>     from ._speedups import _escape_inner
>
> — [github.com/pallets/markupsafe/blob/4e111271b1494995708a9e878a10829b…](https://github.com/pallets/markupsafe/blob/4e111271b1494995708a9e878a10829b5e10c7ba/src/markupsafe/__init__.py)

</details>
