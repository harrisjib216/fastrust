# Zuban (Python type checker and language server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust (shipped as a Python wheel)` · `AGPL-3.0-only` · 🟢 active

> Mypy-compatible type checker in Rust by Jedi's author; it claims 20-200x over mypy, but two independent cross-checker runs measured 4x-17x.

| | |
|---|---|
| **Beats** | mypy, which Zuban's mypy-compatible mode replaces (run without its incremental cache in the measurements below) |
| **Claimed result** | README: 20–200× faster than Mypy, with roughly half the memory and CPU of Ty and Pyrefly. Astral's run (M3 Max, cold mypy 2.4.1 vs Zuban 0.11.1 in its mypy mode): home-assistant 50.099 s vs 7.403 s; pandas-stubs 4.577 s vs 270.6 ms; pytest 2.330 s vs 588.3 ms; PyTorch 25.290 s vs 3.475 s; on numpy Zuban's root preflight timed out after 600 seconds. Microsoft's weekly run (2026-12-06): pandas mypy 76.70s vs Zuban 4.77s, homeassistant 84.95s vs 12.98s, torch 78.63s vs 7.68s. That is 6.8x, 16.9x, 4.0x and 7.3x in Astral's run and 16.1x, 6.5x and 10.2x in Microsoft's (derived from page data) |
| **Workload** | Type checking whole open-source projects from the command line without a cache: 18 projects in Astral's run (Zuban configured in mypy mode with check_untyped_defs), nine in Microsoft's (zuban check) |
| **Metric** | wall time (hyperfine mean); peak RSS |
| **Hardware** | Astral: Apple M3 Max (16 cores), 128 GB. Microsoft: GitHub-hosted runners reporting 4 logical CPUs |
| **OS** | macOS (Astral); Linux 7.0.0-1020-azure (Microsoft) |
| **Toolchain** | Zuban 0.11.1 and mypy 2.4.1 in both runs; mypy without its cache (a cleared cache directory in Astral's run, --no-incremental in Microsoft's) |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | pip install zuban; zuban mypy (or zmypy) for mypy-compatible checking, zuban check for Pyright-like checking, zuban server for the language server |
| **Links** | [repository](https://github.com/zubanls/zuban) · [documentation](https://docs.zubanls.com) · [benchmark](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md) |

## Verdict

Zuban's README and website say it is 20-200x faster than mypy, but publish no benchmark. Two cross-checker runs that include it put the gap far lower: Astral's November 2026 run on an M3 Max had Zuban 0.11.1 between 3.96x (pytest) and 16.91x (pandas-stubs) faster than cold mypy 2.4.1 on 17 projects, and Microsoft's weekly Linux run 6.5x to 16.1x on eight (derived from page data). No measured project reached 20x. Zuban did use the least memory of the Rust checkers on most projects.

**Why tier A:** Astral's harness (scripts/ty_benchmark) is public and BENCHMARKS.md states the machine and every tool version with full hyperfine output; Microsoft's weekly benchmark is also public. Both are run by competitors of Zuban, and Zuban itself publishes no numbers to compare.

## Use it when

- You want mypy's behaviour, configuration and error messages with a 4x-17x shorter cold check
- Memory is tight: Zuban used 1,938 MiB on home-assistant against 3,300 MiB for ty and 4,187 MiB for mypy

## Skip it when

- You expect the advertised 20-200x: neither public cross-checker benchmark found more than about 17x
- Raw speed is the goal: ty and Pyrefly were 2x-12x faster than Zuban in Astral's run
- The AGPL-3.0 license is a problem for your organisation (a commercial license is offered)

## How it is fast

Zuban is native code that checks modules in parallel and reimplements mypy's semantics (same configuration, flags and messages) instead of running mypy's mypyc-compiled Python. It keeps memory low by design, which shows in the benchmarks as the smallest peak RSS among the Rust checkers on most projects.

## What it costs

- AGPL-3.0-only license, with a commercial license on request
- Two modes (mypy-compatible and Pyright-like) that report different diagnostics, so the choice of mode changes what is flagged

## Problems with the evidence

- Both measurements are run by competitors (Astral, which makes ty, and Microsoft, which makes Pyright), though both harnesses are public
- Zuban publishes no benchmark of its own, so the conditions behind 20-200x are unknown; it may refer to warm editor use or particular projects
- mypy is measured cold; with a warm cache mypy re-checks much faster and the gap would shrink further
- Zuban timed out on numpy in Astral's run, and its language server crashed on three of the incremental-edit benchmarks
- Microsoft's page is regenerated every week, so the quoted run (2026-12-06) will be replaced
- The CPU half of the claim does not hold on large projects: on home-assistant Zuban used 26.342 s of user CPU against 19.589 s for ty

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> Zuban is 20–200× faster than Mypy, while using roughly half the memory and CPU compared to Ty and Pyrefly.
>
> — [github.com/zubanls/zuban/blob/f3c6b6e3da9b893cdc4c07d7ec71084ab4f55…](https://github.com/zubanls/zuban/blob/f3c6b6e3da9b893cdc4c07d7ec71084ab4f55984/README.md)

> Extremely fast. Generally 20-200x faster than Mypy - and optimized for lower memory usage.
>
> — [zubanls.com](https://zubanls.com)

> All benchmarks were computed on macOS (Apple M3 Max 16, 128 GB) with the following tool versions:
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> - [mypy](https://pypi.org/project/mypy/) 2.4.1 - [ty](https://pypi.org/project/ty/) 0.0.114 - [Zuban](https://pypi.org/project/zuban/) 0.11.1
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 3: mypy   Time (mean ± σ):     50.099 s ±  0.160 s
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 5: Zuban   Time (mean ± σ):      7.403 s ±  0.047 s    [User: 26.342 s, System: 1.272 s]
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Time (mean ± σ):      1.624 s ±  0.051 s    [User: 19.589 s, System: 3.786 s]
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 3: mypy   Time (mean ± σ):      4.577 s ±  0.024 s
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 5: Zuban   Time (mean ± σ):     270.6 ms ±   2.6 ms
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 3: mypy   Time (mean ± σ):      2.330 s ±  0.015 s
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 5: Zuban   Time (mean ± σ):     588.3 ms ±   6.5 ms
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 3: mypy   Time (mean ± σ):     25.290 s ±  0.062 s
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 5: Zuban   Time (mean ± σ):      3.475 s ±  0.036 s
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 5: Zuban   Root preflight timed out after 600 seconds.
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Zuban's server crashed on the incremental edits in discord.py, NumPy, and PyTorch.
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Memory (peak RSS):  1,938 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Memory (peak RSS):  3,300 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Memory (peak RSS):  4,187 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> "mode": "mypy",
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/scripts/ty_benchmark/src/benchmark/tool.py)

> Generated 2026-12-06T06:25:03.549793+00:00 · Python 3.14.6 · Linux-7.0.0-1020-azure-x86_64-with-glibc2.43
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> homeassistant 143.88s 5988 MB 117.53s 261 MB 6.34s 890 MB 4.11s 1608 MB 84.95s 1873 MB 12.98s 872 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> pandas 143.70s 3509 MB 107.85s 119 MB 5.89s 381 MB 2.48s 837 MB 76.70s 930 MB 4.77s 444 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> torch 146.11s 4877 MB 113.86s 209 MB 5.21s 577 MB 3.61s 1288 MB 78.63s 1592 MB 7.68s 597 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> Checker Measured Failed Total time Median time Median RSS
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> return [*base_command, "check", *(relative_paths or ["."])], []
>
> — [github.com/microsoft/pyright/blob/8039885ed8b1bb93c12bb631968aa0e6d…](https://github.com/microsoft/pyright/blob/8039885ed8b1bb93c12bb631968aa0e6d6e4e9fb/build/benchmark/typecheck_benchmark.py)

</details>
