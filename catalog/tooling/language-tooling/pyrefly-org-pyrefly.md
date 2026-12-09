# Pyrefly (Python type checker and language server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (shipped as a Python wheel and editor extensions)` · `MIT` · 🟢 active

> Meta's Rust Python type checker; 13x faster than mypy and 25x faster than Pyright by its own geometric mean, and 15x-87x on PyTorch in Astral's and Microsoft's runs.

| | |
|---|---|
| **Beats** | mypy (run without its incremental cache) and Pyright |
| **Claimed result** | README: over 1.85 million lines of code per second; PyTorch 15x faster than Mypy and Pyright. Pyrefly v1.5 post (M5 Max, 18 threads, ty's 18-project benchmark): 13x faster than mypy and 25x faster than Pyright by geometric mean; pytorch 1.48 s vs mypy 21.1 s and Pyright 83.4 s; total 8.8 s vs 187.5 s and 378.9 s. Astral's run (M3 Max, Pyrefly 1.5.0): on PyTorch Pyrefly 770.6 ms, 32.82 ± 0.89 times faster than mypy and 86.59 ± 2.69 times faster than Pyright; on sympy 20.04 ± 0.31 and 90.30 ± 1.42. Microsoft's weekly run (2026-12-06, 4-CPU Linux runners, Pyrefly 1.5.2): torch 5.21s vs mypy 78.63s and Pyright 146.11s; total over nine packages 26.7s vs Pyright 634.7s |
| **Workload** | Type checking whole open-source projects from the command line without a cache: the 18 projects of ty's benchmark (PyTorch, sympy, home-assistant, pandas, numpy, Django and others) and the nine packages of Microsoft's weekly run |
| **Metric** | wall time (hyperfine mean) |
| **Hardware** | Pyrefly: M5 Max MacBook Pro, 18 threads. Astral: Apple M3 Max (16 cores), 128 GB. Microsoft: GitHub-hosted runners reporting 4 logical CPUs |
| **OS** | macOS (Pyrefly, Astral); Linux 7.0.0-1020-azure (Microsoft) |
| **Toolchain** | Pyrefly v1.5 with ty 0.0.107, mypy 2.4.1 and Pyright 1.1.414 (Pyrefly's run); Pyrefly 1.5.0 with mypy 2.4.1 and Pyright 1.1.414 (Astral); Pyrefly 1.5.2, mypy 2.4.1 --no-incremental, Pyright 1.1.415 (Microsoft). Release builds use PGO, plus BOLT on Linux x86-64 |
| **Measured** | 2026-11-30 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64 |
| **Install** | pip install pyrefly or uv tool install pyrefly, or the VS Code extension; then pyrefly check |
| **Links** | [repository](https://github.com/pyrefly-org/pyrefly) · [documentation](https://pyrefly.org/) · [benchmark](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md) |

## Verdict

Pyrefly's README says it checks over 1.85 million lines of code per second and type checks projects like PyTorch 15x faster than mypy and Pyright. The PyTorch figure is conservative against current versions: Pyrefly's own v1.5 run had PyTorch at 1.48 s against 21.1 s for mypy and 83.4 s for Pyright, Astral's run of its competitor's checker measured 32.82x and 86.59x on an M3 Max, and Microsoft's weekly Linux run 15x and 28x (derived from page data). The lines-per-second figure has no published method; Pyrefly's own statement that it checks Instagram's 20 million lines in about 30 seconds works out to about 0.67 million lines per second (derived from page data).

**Why tier A:** Astral's hyperfine harness is public and BENCHMARKS.md states the machine and every tool version, and Astral competes with Pyrefly; Microsoft's weekly benchmark is also independent and public. Pyrefly's own numbers state the machine and tool versions but are first-party.

## Use it when

- Type checking large codebases in CI where mypy or Pyright take tens of seconds or minutes
- Large projects where memory matters: Pyrefly used 820.5 MiB on PyTorch in Astral's run against 1,523 MiB for ty and 4,090 MiB for Pyright

## Skip it when

- You rely on mypy plugins or mypy's exact behaviour and error codes
- Small projects, where ty was usually faster by tens of milliseconds and every new checker finishes in well under a second anyway

## How it is fast

Pyrefly is native code that solves modules in parallel, and it keeps a type's reference to its class as a small ID rather than a reference-counted pointer, so threads do not contend on shared counts (24% less CPU time in v1.5). It does not use Salsa; it manages its own incremental state to control when memory is freed. Release binaries are built with profile-guided optimization, and on Linux x86-64 also with BOLT.

## What it costs

- Reports different diagnostics from mypy and Pyright, so switching changes what is flagged
- Pyrefly's own team says its inference features cost time on unannotated code, mitigated by caps such as limiting the width of inferred return unions

## Problems with the evidence

- The 1.85 million lines per second has no published method, codebase or machine; the 2025 launch post said 1.8 million 'on large codebases'
- mypy is measured without its cache in every run; warm mypy re-checks are much faster
- Microsoft's page is regenerated every week, so the quoted run (2026-12-06) will be replaced, and it runs each checker on a separate hosted runner
- Ratios vary widely by project and by core count: on PyTorch they range from 14x against mypy on Pyrefly's 18-thread machine to 33x on Astral's M3 Max
- Pyrefly infers return types and empty-container types by default, so it does more work per line than ty on unannotated code

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> - **Fast.** Pyrefly checks over 1.85 million lines of code per second, type checking projects like PyTorch 15x faster than Mypy and Pyright.
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/README.md)

> We also ran ty's own benchmark, which checks 18 projects, with Pyrefly v1.5, ty 0.0.107, mypy 2.4.1, and Pyright 1.1.414.
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-11-19-v1.5.md)

> Pyrefly is faster than mypy and Pyright on all 18 projects: 13x faster than mypy and 25x faster than Pyright (geometric mean of wall time).
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-11-19-v1.5.md)

> | pytorch | 1.48 s | 2.02 s | 21.1 s | 83.4 s |
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-11-19-v1.5.md)

> | **Total (18 projects)** | **8.8 s** | **9.0 s** | **187.5 s** | **378.9 s** |
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-11-19-v1.5.md)

> All measurements are cold `pyrefly check` runs with [hyperfine](https://github.com/sharkdp/hyperfine) on an M5 Max MacBook Pro with 18 threads.
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-11-19-v1.5.md)

> Release executables are built with PGO, and Linux x86-64 executables are also optimized with BOLT.
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-11-19-v1.5.md)

> This change alone cuts total CPU time by 24% and wall time by 10% on the 53 packages of the python-type-checking benchmark.
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-11-19-v1.5.md)

> All benchmarks were computed on macOS (Apple M3 Max 16, 128 GB) with the following tool versions:  - [Pyrefly](https://pypi.org/project/pyrefly/) 1.5.0
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Benchmark 2: Pyrefly   Time (mean ± σ):     770.6 ms ±  20.8 ms    [User: 9442.9 ms, System: 273.9 ms]   Range (min … max):   742.5 ms … 802.9 ms    10 runs   Memory (peak RSS):  820.5 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Pyrefly ran     1.17 ± 0.03 times faster than ty     4.51 ± 0.13 times faster than Zuban    32.82 ± 0.89 times faster than mypy    86.59 ± 2.69 times faster than Pyright
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Pyrefly ran     1.27 ± 0.02 times faster than ty     3.58 ± 0.08 times faster than Zuban    20.04 ± 0.31 times faster than mypy    90.30 ± 1.42 times faster than Pyright
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Memory (peak RSS):  1,523 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> Memory (peak RSS):  4,090 MiB
>
> — [github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3…](https://github.com/astral-sh/ty/blob/3eb9c830ebfa25216791daca1baaeb5f3011b3d4/BENCHMARKS.md)

> pyright 1.1.415 9 0 634.7s 38.8s 1313 MB pyright (threads) 1.1.415 9 0 525.1s 35.8s 106 MB pyrefly 1.5.2 9 0 26.7s 2.0s 305 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> torch 146.11s 4877 MB 113.86s 209 MB 5.21s 577 MB 3.61s 1288 MB 78.63s 1592 MB 7.68s 597 MB
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> Generated 2026-12-06T06:25:03.549793+00:00 · Python 3.14.6 · Linux-7.0.0-1020-azure-x86_64-with-glibc2.43
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> on a runner reporting 4 logical CPUs
>
> — [microsoft.github.io/pyright/typecheck-benchmark/](https://microsoft.github.io/pyright/typecheck-benchmark/)

> At Meta's scale, Pyrefly checks Instagram's 20 million line codebase in ~30 seconds.
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-04-10-speed-and-memory-comparison.md)

> on large codebases we can check 1.8 million lines of code per second!
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2025-05-15-pyrefly-intro.md)

> One of the reasons the Pyrefly team chose not to use Salsa (a Rust caching framework used by Ty) is to have more control over when memory is freed
>
> — [github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a…](https://github.com/pyrefly-org/pyrefly/blob/6621d19e1b91e2934b3eec48cb4079a80b8c559d/website/blog/2026-04-10-speed-and-memory-comparison.md)

</details>
