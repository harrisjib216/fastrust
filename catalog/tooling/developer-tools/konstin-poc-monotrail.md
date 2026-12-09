# monotrail (proof-of-concept venv-less Python installer, install-wheel-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with PyO3 bindings` · `MIT OR Apache-2.0` · 🟡 stale

> Proof-of-concept Rust installer that runs Python without virtualenvs; installs 1.3-2.75x faster than pip 22 but launches scripts up to 12.65x slower, and uv has since replaced it.

| | |
|---|---|
| **Beats** | pip 22 (pip install -r requirements / pip install --no-deps of a wheel) and Poetry 1.1-1.2 on Python 3.8 |
| **Claimed result** | Installing the plotly 5.5.0 wheel: 5.797 s vs pip 7.658 s (1.32x); data-science stack 5.283 s vs pip 11.061 s (2.09x) and Poetry 16.234 s (3.07x); Django project 10.714 s vs pip 29.481 s (2.75x) and Poetry 70.291 s (6.56x); startup: plain python 12.65x faster for hello world (17.3 ms vs 218.4 ms) and 2.86x faster importing numpy (99.8 ms vs 285.9 ms) |
| **Workload** | Installing one large wheel, a numpy/pandas/matplotlib stack and a mid-sized Django project from a lockfile; starting a script through monotrail run |
| **Metric** | Wall-clock time (hyperfine mean) |
| **OS** | Linux |
| **Toolchain** | pip 22.0.4 / 22.2.2, Poetry 1.1.13 / 1.2.0, Python 3.8 |
| **Measured** | 2022 |
| **Last commit** | 2024-04-18 |
| **Platforms** | Linux (other platforms lightly tested) |
| **Install** | pip install monotrail |
| **Links** | [repository](https://github.com/konstin/poc-monotrail) · [documentation](https://pypi.org/project/monotrail/) · [benchmark](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md) |

## Verdict

The hyperfine runs are real and show monotrail installing 1.3-2.75x faster than pip 22 and 3-6.6x faster than Poetry, but the same README shows it starting Python 12.65x slower than plain python for hello world (218 ms vs 17 ms) and 2.86x slower for an import of numpy. It is an unmaintained proof of concept from 2022 measured against pip 22 and Poetry 1.x; uv, from the same author, now covers the same ground.

**Why tier C:** First-party hyperfine output with the commands and pip/Poetry versions; no CPU or rustc version.

## Use it when

- Studying the design that led to uv (global package store, Rust wheel installer)

## Skip it when

- Any real project: the README says most features are missing, and uv covers the same ground
- Short-lived scripts, where its startup cost outweighs install savings

## How it is fast

Wheel unpacking and installation are reimplemented in Rust (install-wheel-rs) and run in parallel, and each package version is installed once into a global store that later runs reuse instead of re-installing into a venv.

## What it costs

- Slow startup: a custom import finder is injected on every run
- Only PyPI is supported

## Problems with the evidence

- Proof of concept by its own description
- Baselines are pip 22 and Poetry 1.x on Python 3.8 (2022)
- No hardware stated
- Benchmark date inferred from the pip and Poetry versions shown (2022 releases)

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> Time (mean ± σ):      5.797 s ±  0.069 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):      7.658 s ±  0.061 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> 1.32 ± 0.02 times faster than '.venv-benchmark/bin/pip install --no-deps test-data/popular-wheels/plotly-5.5.0-py2.py3-none-any.whl'
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> pip 22.2.2 from /home/konsti/monotrail/.venv-b/lib/python3.8/site-packages/pip (python 3.8) Poetry (version 1.2.0)
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):     11.061 s ±  0.179 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):     16.234 s ±  2.434 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):      5.283 s ±  0.189 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> 2.09 ± 0.08 times faster than '.venv/bin/pip install -q -r requirements-benchmark.txt'     3.07 ± 0.47 times faster than 'poetry install -q --no-root --only main -E tqdm_feature'
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> pip 22.0.4 from /home/konsti/monotrail/.venv-b/lib/python3.8/site-packages/pip (python 3.8) Poetry version 1.1.13
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):     29.481 s ±  0.186 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):     70.291 s ±  1.366 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):     10.714 s ±  1.423 s
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> 2.75 ± 0.37 times faster than '.venv/bin/pip install -q -r requirements-benchmark.txt'     6.56 ± 0.88 times faster than 'poetry install -q --no-root -E import-json'
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):      17.3 ms ±   0.8 ms
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):     218.4 ms ±   5.4 ms
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> 12.65 ± 0.64 times faster than '../target/release/monotrail run python hello.py'
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):      99.8 ms ±   1.2 ms
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> Time (mean ± σ):     285.9 ms ±   1.8 ms
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> 2.86 ± 0.04 times faster than '../target/release/monotrail run python numpy_version.py'
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

> This is a proof of concept, so only **most features are missing** and will crash or produce nonsense.
>
> — [github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3fff…](https://github.com/konstin/poc-monotrail/blob/433af5aed90921e2c3f4b426b3ffffd83f04d3ff/Readme.md)

</details>
