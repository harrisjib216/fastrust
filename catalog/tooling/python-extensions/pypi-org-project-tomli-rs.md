# tomli-rs (Rust toml-crate wrapper with tomli's API, from the 'Rusputyn' batch of PyPI packages)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3, toml crate)` · `MIT` · ⚪ unknown

> Thin PyO3 wrapper over the toml crate with tomli's API, from a batch of same-day 'Rusputyn' PyPI uploads, whose 5-8x table is labelled 'expected' in its own sdist.

| | |
|---|---|
| **Beats** | tomli, the pure-Python parser that became the standard library's tomllib in Python 3.11 |
| **Claimed result** | README, ops/s, tomli vs tomli-rs: simple config (30B) 300K vs 1.5M (5x); medium config (500B) 80K vs 480K (6x); large config (2KB) 25K vs 200K (8x); mixed data types 150K vs 750K (5x); pyproject.toml 20K vs 140K (7x); headline 3-10x; tomllib listed at ~1x and rtoml at ~8x |
| **Workload** | Parsing TOML strings of 30 B to 2 KB and a pyproject.toml (files not published) |
| **Metric** | operations per second |
| **Toolchain** | PyO3 0.20, toml crate 0.8 (from the sdist) |
| **Platforms** | CPython 3.8-3.14 wheels for some Linux, macOS arm64 and Windows targets |
| **Install** | pip install tomli-rs |
| **Links** | [documentation](https://pypi.org/project/tomli-rs/) · [benchmark](https://pypi.org/pypi/tomli-rs/json) |

## Verdict

The 5-8x table has no measured basis that can be found: the package's own sdist lists the same ranges as 'Expected Performance', the README still says 'PyPI publishing (planned)' and its repository link is a 'youruser' placeholder, and no hardware, versions or results are given. A real speedup over tomllib is plausible (rtoml, which the README itself puts at about 8x, wraps the same toml crate), but this package's numbers are not evidence of it.

**Why tier D:** Round numbers in a README with no benchmark output, hardware or versions; the package's own sdist calls them expected.

## Use it when

- Not recommended over tomllib or an established alternative: no measured results are published

## Skip it when

- You want a faster TOML parser with a track record: rtoml wraps the same crate and has public benchmarks
- TOML loading happens a few times per process, where tomllib's cost is negligible

## How it is fast

The toml crate parses the document in Rust and the result is converted to Python dicts, lists and datetimes in one pass, instead of tomli's character-by-character pure-Python parser.

## What it costs

- toml crate semantics and error messages instead of tomli's
- Compiled wheel and an extra dependency for something the standard library provides

## Problems with the evidence

- The sdist (tomli_rs-0.1.0.tar.gz) contains IMPLEMENTATION_SUMMARY.md with an 'Expected Performance' table
- Repository links are the placeholder github.com/youruser/tomli-rs
- The README's own comparison puts tomllib at ~1x tomli, so the standard library gains nothing from the baseline difference
- The FAQ notes extended datetime handling is still in progress

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **256 million downloads/month** • **3-10x faster** than pure Python • **Python 3.11+ compatible**
>
> — [pypi.org/pypi/tomli-rs/json](https://pypi.org/pypi/tomli-rs/json)

> | Simple config (30B) | 300K ops/s | 1.5M ops/s | **5x** | | Medium config (500B) | 80K ops/s | 480K ops/s | **6x** | | Large config (2KB) | 25K ops/s | 200K ops/s | **8x** | | Mixed data types | 150K ops/s | 750K ops/s | **5x** | | pyproject.toml | 20K ops/s | 140K ops/s | **7x** |
>
> — [pypi.org/pypi/tomli-rs/json](https://pypi.org/pypi/tomli-rs/json)

> | **tomllib** (stdlib 3.11+) | ~1x | ✅ Stable | ✅ Standard | | **rtoml** | ~8x | ⚠️ Different API | ❌ Incompatible |
>
> — [pypi.org/pypi/tomli-rs/json](https://pypi.org/pypi/tomli-rs/json)

> git clone https://github.com/youruser/tomli-rs
>
> — [pypi.org/pypi/tomli-rs/json](https://pypi.org/pypi/tomli-rs/json)

> - 🚧 PyPI publishing (planned)
>
> — [pypi.org/pypi/tomli-rs/json](https://pypi.org/pypi/tomli-rs/json)

> - **Core:** Rust's `toml` crate for robust parsing
>
> — [pypi.org/pypi/tomli-rs/json](https://pypi.org/pypi/tomli-rs/json)

</details>
