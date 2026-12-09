# ty (Python type checker and language server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (the code lives in astral-sh/ruff; shipped as a standalone binary and a Python wheel)` · `MIT` · 🟢 active

> Rust Python type checker and language server from Astral; 8.6x-569x faster than cold mypy and 19x-148x faster than Pyright in Astral's run, about 15x-58x in Microsoft's independent one.

| | |
|---|---|
| **Beats** | mypy (run without its incremental cache) and Pyright, the two established Python type checkers |
| **Claimed result** | README: 10x - 100x faster than mypy and Pyright. Astral, M3 Max, ty 0.0.114 vs mypy 2.4.1 and Pyright 1.1.414 (cold, mean): home-assistant 30.84 ± 0.97 times faster than mypy and 76.17 ± 4.43 times faster than Pyright; isort 8.56 ± 0.22 and 31.72 ± 0.80; httpx 17.00 ± 0.38 and 18.61 ± 0.42; numpy 568.56 ± 15.22 and 148.22 ± 3.95; PyTorch ty 898.0 ms vs mypy 25.290 s and Pyright 66.724 s, where Pyrefly ran 1.17 ± 0.03 times faster than ty. Editor re-check after an edit in PyTorch: ty 3.0783 ms vs Pyright 413.0485 ms mean. Microsoft's weekly run (2026-12-06, 4-CPU Linux runners): total over nine packages ty 1.2.0 15.4s, mypy 2.4.1 327.7s (eight packages), Pyright 1.1.415 634.7s; torch ty 3.61s vs mypy 78.63s and Pyright 146.11s; pandas 2.48s vs 76.70s and 143.70s. Ratios on Microsoft's run about 15x-35x vs mypy and 34x-58x vs Pyright (derived from page data) |
| **Workload** | Type checking whole open-source projects from the command line without a cache (18 projects in Astral's run, such as home-assistant, PyTorch, pandas, numpy and Django; 9 in Microsoft's), and re-computing diagnostics in the language server after an edit |
| **Metric** | wall time (hyperfine mean); peak RSS |
| **Hardware** | Astral: Apple M3 Max (16 cores), 128 GB. Microsoft: GitHub-hosted ubuntu-latest runners reporting 4 logical CPUs |
| **OS** | macOS (Astral); Linux 7.0.0-1020-azure x86-64 (Microsoft) |
| **Toolchain** | Astral: ty 0.0.114, Pyrefly 1.5.0, Pyright 1.1.414, mypy 2.4.1, Zuban 0.11.1. Microsoft: ty 1.2.0, Pyrefly 1.5.2, Pyright 1.1.415, mypy 2.4.1 (--no-incremental), Zuban 0.11.1, Python 3.14.6 |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64 |
| **Install** | uv tool install ty, pip install ty, or the VS Code extension; then ty check |
| **Links** | [repository](https://github.com/astral-sh/ty) · [documentation](https://docs.astral.sh/ty/) · [benchmark](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md) |

## Verdict

ty's README says it is 10x-100x faster than mypy and Pyright. Astral's November 2026 hyperfine run over 18 projects on an M3 Max had ty 8.56x to 568.56x faster than cold mypy and 18.61x to 148.22x faster than Pyright, mostly inside the range. Microsoft's weekly cross-checker benchmark (Linux CI runners, December 2026) independently measured ty 1.2.0 about 15x to 35x faster than mypy and 34x to 58x faster than Pyright on eight and nine packages (derived from page data). Pyrefly matches or beats ty on some large projects, and an April 2026 run caught ty 0.0.29 slower than mypy on numpy, since fixed.

**Why tier A:** Astral's harness (scripts/ty_benchmark) is public, and BENCHMARKS.md states the machine and every tool version with full hyperfine output. Microsoft, which maintains Pyright, runs an independent weekly benchmark with public code; its checkers run on separate hosted runners.

## Use it when

- Type checking large codebases in CI where mypy or Pyright take tens of seconds to minutes
- Editor feedback on large projects, where ty re-checks after an edit in milliseconds

## Skip it when

- You rely on mypy plugins (Django, SQLAlchemy and others) or mypy-specific behaviour: ty does not run mypy plugins
- Peak memory matters more than time: ty used more memory than Pyrefly and Zuban on the largest projects (3,300 MiB on home-assistant against 2,938 MiB and 1,938 MiB)
- You want the strictest inference by default: ty follows the gradual guarantee and infers less from unannotated code than Pyright or Pyrefly

## How it is fast

ty is native code that checks modules in parallel, and it is built on Salsa, an incremental computation framework, so every query (a module's symbols, a function's inferred types) is cached and only the queries an edit invalidates are recomputed. That is why re-checks in the editor take milliseconds. mypy is Python compiled with mypyc and largely single-threaded per process unless workers are enabled; Pyright is TypeScript on Node.js.

## What it costs

- Diagnostics differ from mypy's and Pyright's, so switching changes what is reported
- Higher peak memory than some alternatives on large projects

## Problems with the evidence

- Astral's BENCHMARKS.md is first-party, on one Apple laptop; Microsoft's independent page runs each checker on a separate hosted runner and says the timings are trends, not a ranking
- Microsoft's page is regenerated every week, so the quoted run (2026-12-06) will be replaced
- mypy is measured without its cache; with a warm cache its re-check time drops sharply, which neither benchmark reports
- The ratio depends heavily on the project: against mypy it ranged from 8.56x (isort) to 568.56x (numpy) in Astral's run, and ty 0.0.29 was slower than mypy on numpy in Pyrefly's April 2026 run (30.6s vs 8.0s)
- The checkers do different amounts of inference, so equal wall time does not mean equal work

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-08</summary>

> - 10x - 100x faster than mypy and Pyright
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/README.md)

> All benchmarks were computed on macOS (Apple M3 Max 16, 128 GB) with the following tool versions:  - [Pyrefly](https://pypi.org/project/pyrefly/) 1.5.0 - [Pyright](https://www.npmjs.com/package/pyright) 1.1.414 - [mypy](https://pypi.org/project/mypy/) 2.4.1 - [ty](https://pypi.org/project/ty/) 0.0.114 - [Zuban](https://pypi.org/project/zuban/) 0.11.1
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> ty ran     1.06 ± 0.04 times faster than Pyrefly     4.56 ± 0.15 times faster than Zuban    30.84 ± 0.97 times faster than mypy    76.17 ± 4.43 times faster than Pyright
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> 8.56 ± 0.22 times faster than mypy    31.72 ± 0.80 times faster than Pyright
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> 17.00 ± 0.38 times faster than mypy    18.61 ± 0.42 times faster than Pyright
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> 148.22 ±  3.95 times faster than Pyright    568.56 ± 15.22 times faster than mypy
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 1: ty   Time (mean ± σ):     898.0 ms ±   4.0 ms
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 3: mypy   Time (mean ± σ):     25.290 s ±  0.062 s
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 4: Pyright   Time (mean ± σ):     66.724 s ±  1.037 s
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Pyrefly ran     1.17 ± 0.03 times faster than ty
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> test_incremental_edit[pytorch-ty]            2.9336 (1.0)        3.2227 (1.0)        3.0783 (1.0)
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> test_incremental_edit[pytorch-pyright]     404.7885 (137.98)   418.9488 (130.00)   413.0485 (134.18)
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Time (mean ± σ):      1.624 s ±  0.051 s    [User: 19.589 s, System: 3.786 s]   Range (min … max):    1.577 s …  1.738 s    10 runs   Memory (peak RSS):  3,300 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Memory (peak RSS):  2,938 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Memory (peak RSS):  1,938 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Measures elapsed time and peak resident set size (RSS) when type checking a project without a pre-existing cache.
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/scripts/ty_benchmark/README.md)

> Generated 2026-12-06T06:25:03.549793+00:00 · Python 3.14.6 · Linux-7.0.0-1020-azure-x86_64-with-glibc2.43
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> pyright 1.1.415 9 0 634.7s 38.8s 1313 MB pyright (threads) 1.1.415 9 0 525.1s 35.8s 106 MB pyrefly 1.5.2 9 0 26.7s 2.0s 305 MB ty 1.2.0 9 0 15.4s 0.7s 307 MB mypy 2.4.1 8 1 327.7s 39.1s 622 MB zuban 0.11.1 9 0 39.4s 3.5s 147 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> Different checker jobs run on separate hosted runners, so timings are independent trends rather than a fastest-checker ranking.
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> pandas 143.70s 3509 MB 107.85s 119 MB 5.89s 381 MB 2.48s 837 MB 76.70s 930 MB 4.77s 444 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> torch 146.11s 4877 MB 113.86s 209 MB 5.21s 577 MB 3.61s 1288 MB 78.63s 1592 MB 7.68s 597 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> on a runner reporting 4 logical CPUs
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> "--no-incremental",
>
> — [github.com/microsoft/pyright/blob/8039885ed8b1bb93c12bb631968aa0e6d…](https://github.com/microsoft/pyright/blob/8039885ed8b1bb93c12bb631968aa0e6d6e4e9fb/build/benchmark/typecheck_benchmark.py)

> | numpy | 70.9s | 4.8s | 30.6s | 8.0s |
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-04-10-speed-and-memory-comparison.md)

> We tested Pyrefly 0.60.0, Ty 0.0.29, Pyright 1.1.408, and Mypy 1.19.1 across 53 popular open-source packages.
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-04-10-speed-and-memory-comparison.md)

</details>
