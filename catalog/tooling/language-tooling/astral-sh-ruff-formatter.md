# Ruff formatter (ruff format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (standalone binary, also shipped as a Python wheel)` · `MIT` · 🟢 active

> Black-compatible Python formatter in Rust; 31x faster than Black on Zulip in Astral's 2023 launch run, and 35x-65x on pip in an independent 2026 run.

| | |
|---|---|
| **Beats** | Black, the default Python formatter, run without its cache (Astral's launch benchmark also includes YAPF and autopep8) |
| **Claimed result** | Launch post: over 30x faster than Black and 100x faster than YAPF; formatting Zulip (~250,000 lines) without caching: ruff 0.1017 s, black 3.201562 s, yapf 17.77 s, autopep8 19.563 s. Independent, pip's codebase (645 files, about 194,000 lines), check mode with caches disabled: Black 26.5.1 2.61s vs ruff format 0.16.3 0.04s on an M4 Mac (10 cores), 2.99s vs 0.086s in a Debian container (4 vCPUs); the page calls it 65x on the Mac and 35x on the container |
| **Workload** | Formatting (or checking the formatting of) a whole repository that is already formatted, with caches disabled: Zulip in Astral's launch benchmark, pip's source in the independent one |
| **Metric** | wall time |
| **Hardware** | Independent: M4 Mac with 10 cores, and a Debian container with 4 vCPUs. Astral's run: not stated |
| **OS** | macOS and Debian (container) |
| **Toolchain** | Independent: Black 26.5.1 and ruff 0.16.3. Astral: Ruff v0.1.x (October 2023) with Black, YAPF and autopep8 from scripts/benchmarks; current Ruff 0.17.6 |
| **Measured** | 2026-12-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64, plus other Linux targets |
| **Install** | pip install ruff, uv tool install ruff, or a standalone binary; then ruff format |
| **Links** | [repository](https://github.com/astral-sh/ruff) · [documentation](https://docs.astral.sh/ruff/formatter/) · [benchmark](https://pydevtools.com/handbook/explanation/ruff-vs-black/) |

## Verdict

Astral's October 2023 launch post says Ruff's formatter is over 30x faster than Black, from one run on the Zulip codebase (Black 3.20s against Ruff 0.10s, 31x). An independent December 2026 measurement on pip's code found Black 26.5.1 at 2.61s against ruff format 0.16.3 at 0.04s on an M4 Mac (65x) and 2.99s against 0.086s in a 4-vCPU Debian container (35x), so the claim still holds with current versions.

**Why tier B:** The pip measurement is independent of Astral and states tool versions and both machines, but publishes no script or run count. Astral's own figure has a public hyperfine script (run_formatter.sh) but names no hardware and comes from one repository in 2023.

## Use it when

- Formatting large repositories in CI or pre-commit, or on every save, where Black takes seconds
- You already use Ruff's linter and want one tool and one configuration

## Skip it when

- You need byte-for-byte Black output: the same independent page found ruff format changed 117 of 877 Black-formatted files across Flask, Rich and pip
- You rely on Black's preview style features that Ruff has not adopted, or on tools that call Black as a library

## How it is fast

ruff format parses each file with Ruff's hand-written Rust parser, builds a format document and prints it, all in native code, and formats files in parallel across threads. Black parses with a Python port of lib2to3's parser (blib2to3) and does its formatting in Python, paying interpreter start-up and per-node object costs; its own cache only helps for unchanged files.

## What it costs

- Over 99.9% of lines match Black on Black-formatted projects, but a migration still produces a one-time reformat diff
- Fewer configuration options than YAPF, by design, like Black

## Problems with the evidence

- Astral's 30x comes from one repository (Zulip) in October 2023 with no hardware stated; the chart is the only place the times appear
- Black's cache narrows the gap on unchanged files; both benchmarks disable caching
- The independent run states versions and machines but publishes no script or run count, and gives Ruff's Mac time to two decimals (0.04s), so the 65x is coarse
- Startup dominates for small inputs, so the ratio on a handful of files is much lower than on a whole repository

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Ruff’s formatter is over 30x faster than Black and 100x faster than YAPF, formatting large Python projects in milliseconds.
>
> — [astral.sh/blog/the-ruff-formatter](https://astral.sh/blog/the-ruff-formatter)

> Formatting the Zulip codebase (~250,000 lines of code), without caching.
>
> — [astral.sh/blog/the-ruff-formatter](https://astral.sh/blog/the-ruff-formatter)

> aria-label="time: 0.1017; tool: ruff"
>
> — [astral.sh/blog/the-ruff-formatter](https://astral.sh/blog/the-ruff-formatter)

> aria-label="time: 3.201562; tool: black"
>
> — [astral.sh/blog/the-ruff-formatter](https://astral.sh/blog/the-ruff-formatter)

> aria-label="time: 17.77; tool: yapf"
>
> — [astral.sh/blog/the-ruff-formatter](https://astral.sh/blog/the-ruff-formatter)

> aria-label="time: 19.563; tool: autopep8"
>
> — [astral.sh/blog/the-ruff-formatter](https://astral.sh/blog/the-ruff-formatter)

> October 24, 2023
>
> — [astral.sh/blog/the-ruff-formatter](https://astral.sh/blog/the-ruff-formatter)

> codebase (645 files, about 194,000 lines), running each tool in check mode with its cache disabled:
>
> — [pydevtools.com/handbook/explanation/ruff-vs-black/](https://pydevtools.com/handbook/explanation/ruff-vs-black/)

> Tool M4 Mac (10 cores) Debian container (4 vCPUs) Black 26.5.1 2.61s 2.99s ruff format 0.16.3 0.04s 0.086s
>
> — [pydevtools.com/handbook/explanation/ruff-vs-black/](https://pydevtools.com/handbook/explanation/ruff-vs-black/)

> That is 65x on the Mac and 35x on the container.
>
> — [pydevtools.com/handbook/explanation/ruff-vs-black/](https://pydevtools.com/handbook/explanation/ruff-vs-black/)

> Black-formatted tree with ruff format changed 117 of 877 files across Flask, Rich, and pip.
>
> — [pydevtools.com/handbook/explanation/ruff-vs-black/](https://pydevtools.com/handbook/explanation/ruff-vs-black/)

> Last updated on December 4, 2026
>
> — [pydevtools.com/handbook/explanation/ruff-vs-black/](https://pydevtools.com/handbook/explanation/ruff-vs-black/)

> "black --no-cache ${TARGET_DIR} --safe"
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/scripts/benchmarks/run_formatter.sh)

> - ⚡️ 10-100x faster than existing linters (like Flake8) and formatters (like Black)
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/README.md)

</details>
