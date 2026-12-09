# toml-rs (TOML 1.0/1.1 parser and writer, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3, toml crate) with a Python API` · `Unlicense` · 🟢 active

> TOML 1.0/1.1 for Python in Rust; parses 19.7x faster than stdlib tomllib on Linux (10.8x on macOS) and ahead of rtoml, though rtoml writes about 2x faster.

| | |
|---|---|
| **Beats** | tomllib (standard library since Python 3.11) and tomli-w for writing; also tomli, toml, tomlkit, and the compiled rtoml, pytomlpp and tomledit |
| **Claimed result** | Linux, seconds for 500 loads (slowdown vs fastest): toml_rs 0.0089 (x1.00), tomledit 0.0123 (x1.38), rtoml 0.0220 (x2.47), tomli 0.0700 (x7.85), tomllib 0.1758 (x19.73), tomlkit 1.2125 (x136.09). macOS loads: toml_rs 0.0157, tomllib 0.1690 (x10.80). Linux dumps: rtoml 0.0082 (x1.00), toml_rs 0.0166 (x2.03), tomli-w 0.0654 (x8.02) |
| **Workload** | Parse a sample TOML document (tests/data/example.toml) 500 times with each library's loads, and serialize the resulting dict 500 times with each library's dumps. |
| **Metric** | time |
| **Hardware** | AMD EPYC 9V45 (Linux runner); Apple M1 virtual machine (macOS runner) |
| **OS** | Linux 7.0.0-1020-azure; macOS (Darwin) |
| **Toolchain** | Python 3.14.10; toml_rs 0.4.4, rtoml 0.14.0, tomli 2.5.0, tomlkit 0.15.3 |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install toml-rs |
| **Links** | [repository](https://github.com/lava-sh/toml-rs) · [documentation](https://pypi.org/project/toml-rs/) · [benchmark](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg) |

## Verdict

In the project's daily benchmark on Python 3.14.10, toml_rs.loads is the fastest parser: 0.0089 s against 0.1758 s for tomllib on Linux (19.7x) and 10.8x on macOS, and ahead of the other compiled parsers (tomledit 1.38x, rtoml 2.47x slower). 'Fastest TOML parser' holds for parsing. Writing is less clear-cut: on Linux rtoml dumps about 2x faster than toml-rs, which is still about 4x faster than tomli-w.

**Why tier A:** First-party, but the benchmark script is in the repository and each chart states the Python version, OS and CPU plus every library's version; results are regenerated daily in a public repository.

## Use it when

- You parse many or large TOML files (config loading in CLIs, lockfiles, pyproject scanning)
- You need TOML 1.1 support

## Skip it when

- You parse one small config at startup, where tomllib needs no dependency
- Writing speed matters most: rtoml dumped about 2x faster in the same benchmark

## How it is fast

The document is tokenized and parsed by the Rust toml crate and the Python dict is built directly from the parsed table in one call; tomllib and tomli parse character by character with Python string operations and regular expressions.

## What it costs

- A compiled dependency in place of the standard library
- Not format-preserving (tomlkit is, at about 136x the parse time)

## Problems with the evidence

- First-party benchmark on CI runners and one sample document
- The charts are regenerated daily; the figures cited are from the 2026-12-08 commit

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> * The fastest TOML parser in Python (see [benchmarks](https://github.com/lava-sh/toml-rs/tree/main/benchmark))
>
> — [github.com/lava-sh/toml-rs/blob/775f903c8a9f2d69ea498ec89c220d96f6b…](https://github.com/lava-sh/toml-rs/blob/775f903c8a9f2d69ea498ec89c220d96f6b769ea/README.md)

> Python: 3.14.10 (Linux 7.0.0-1020-azure) | CPU: AMD EPYC 9V45 96-Core Processor
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg)

> Parser: toml_rs 0.4.4; Execution Time (seconds, lower=better): 0.008909275; parser: toml_rs; label: 0.0089s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg)

> Parser: tomledit 1.2.11; Execution Time (seconds, lower=better): 0.012263332; parser: tomledit; label: 0.0123s (x1.38)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg)

> Parser: rtoml 0.14.0; Execution Time (seconds, lower=better): 0.022031905; parser: rtoml; label: 0.0220s (x2.47)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg)

> Parser: tomli 2.5.0; Execution Time (seconds, lower=better): 0.069968882; parser: tomli; label: 0.0700s (x7.85)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg)

> Parser: tomllib built-in; Execution Time (seconds, lower=better): 0.175774594; parser: tomllib; label: 0.1758s (x19.73)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg)

> Parser: tomlkit 0.15.3; Execution Time (seconds, lower=better): 1.212481751; parser: tomlkit; label: 1.2125s (x136.09)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-loads.svg)

> Parser: toml_rs 0.4.4; Execution Time (seconds, lower=better): 0.015655208; parser: toml_rs; label: 0.0157s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/macos-loads.svg)

> Parser: tomllib built-in; Execution Time (seconds, lower=better): 0.169042917; parser: tomllib; label: 0.1690s (x10.80)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/macos-loads.svg)

> Parser: rtoml 0.14.0; Execution Time (seconds, lower=better): 0.00816538500001; parser: rtoml; label: 0.0082s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-dumps.svg)

> Parser: toml_rs 0.4.4; Execution Time (seconds, lower=better): 0.016583453; parser: toml_rs; label: 0.0166s (x2.03)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-dumps.svg)

> Parser: tomli-w 1.2.0; Execution Time (seconds, lower=better): 0.065448209; parser: tomli-w; label: 0.0654s (x8.02)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/toml-rs/ubuntu-dumps.svg)

> N = 500
>
> — [github.com/lava-sh/toml-rs/blob/775f903c8a9f2d69ea498ec89c220d96f6b…](https://github.com/lava-sh/toml-rs/blob/775f903c8a9f2d69ea498ec89c220d96f6b769ea/benchmark/run.py)

> "tomllib": lambda: tomllib.loads(data),
>
> — [github.com/lava-sh/toml-rs/blob/775f903c8a9f2d69ea498ec89c220d96f6b…](https://github.com/lava-sh/toml-rs/blob/775f903c8a9f2d69ea498ec89c220d96f6b769ea/benchmark/run.py)

</details>
