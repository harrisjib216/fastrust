# complexipy (cognitive complexity for Python code)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, Ruff's Python parser) with a Rust CLI, distributed as a Python package` · `MIT` · 🟢 active

> Rust cognitive-complexity checker for Python; 21x faster than flake8-cognitive-complexity and 126x faster than pylint-cognitive-complexity on Django in its own hyperfine run.

| | |
|---|---|
| **Beats** | flake8-cognitive-complexity 0.1.0 (on flake8 7.5.0) and pylint-cognitive-complexity 0.1.1 (on pylint 4.1.3); also complexipy's own 7.0.1 Python CLI |
| **Claimed result** | Django (2,929 files), threshold 15: complexipy 8.3.0 0.206 s vs flake8-cognitive-complexity 4.364 s (21.2x) and pylint-cognitive-complexity 25.896 s (125.7x). Against complexipy's 7.0.1 Python CLI (same Rust analysis engine, Python pipeline): django 0.202 s vs 18.374 s (90.97x), --quiet 0.186 s vs 12.636 s (68.11x); requests 0.031 s vs 0.420 s (13.40x); flask 0.033 s vs 0.479 s (14.70x); single-file probe 26.5 ms vs 87.2 ms (3.28x). Peak RSS on django 198 MB vs 139 MB |
| **Workload** | Scoring the cognitive complexity of every function in Django (2,929 files, pinned commit) with each tool at threshold 15 and its default parallelism, flake8 and pylint restricted to the cognitive-complexity check; plus requests, flask and a single-file probe against the older Python CLI. |
| **Metric** | wall time (hyperfine mean), peak RSS |
| **Hardware** | Apple M1 Pro (MacBookPro18,1), 16 GB RAM |
| **OS** | macOS 26.5.1 |
| **Toolchain** | complexipy 8.3.0 built with maturin develop --release on CPython 3.12.12; hyperfine 1.20.0 (rustc version not stated) |
| **Measured** | 2026-11-01 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Python wheels for Linux, macOS and Windows |
| **Install** | pip install complexipy (or uv tool install complexipy) |
| **Links** | [repository](https://github.com/rohaquinlop/complexipy) · [documentation](https://complexipy.com/) · [benchmark](https://complexipy.com/benchmarks/) |

## Verdict

On the full Django tree complexipy 8.3.0 took 0.206 s against 4.364 s for flake8-cognitive-complexity (21.2x) and 25.896 s for pylint-cognitive-complexity (125.7x), with hyperfine, pinned versions and a published script. Part of that is parallelism: complexipy uses every core while pylint runs on one by default.

**Why tier A:** The benchmark page names the machine, OS, every tool version and commit, the Django commit and the hyperfine settings, and the scripts (benchmarks/benchmark-competitors.sh, benchmarks/benchmark-cli.sh) are in the repository. First-party.

## Use it when

- You enforce a cognitive-complexity limit in CI or pre-commit on a large Python codebase
- You want the metric without running all of flake8 or pylint

## Skip it when

- You need scores identical to an existing flake8 or pylint plugin: the page notes the tools do not report the same score for every function
- Memory is tight on very large trees: on Django it peaked at 198 MB against 139 MB for the old Python CLI

## How it is fast

Files are parsed with a Rust Python parser and scored in parallel across all cores, and since 8.x argument parsing, path walking and output rendering also run in Rust, so no Python interpreter starts. The flake8 and pylint plugins walk Python ASTs in Python, pylint on one core.

## What it costs

- Higher peak memory than the Python CLI on large trees (parallel analysis with mimalloc)
- Only cognitive complexity; cyclomatic complexity needs radon or Ruff's C901

## Problems with the evidence

- First-party, one Apple M1 Pro laptop
- complexipy runs on all cores while pylint uses one by default, so part of the 125.7x is parallelism rather than per-file speed
- Measured on 8.3.0; the current release is 9.0.0

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> complexipy 8.3.0 0.206 s ± 0.004 s 1.0x flake8-cognitive-complexity 0.1.0 4.364 s ± 0.075 s 21.2x pylint-cognitive-complexity 0.1.1 25.896 s ± 1.074 s 125.7x
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> flake8==7.5.0 flake8-cognitive-complexity==0.1.0; pylint==4.1.3 pylint-cognitive-complexity==0.1.1
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> Every tool uses a threshold of 15, runs with its default parallelism, and ignores any project configuration.
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> pylint uses one core by default.
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> Both versions share the same Rust analysis engine; the difference is the CLI pipeline
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> django (2929 files) [default] 0.202 s ± 0.002 s 18.374 s ± 0.087 s 90.97x
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> django (2929 files) [quiet] 0.186 s ± 0.002 s 12.636 s ± 0.061 s 68.11x
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> requests (37 files) [default] 0.031 s ± 0.001 s 0.420 s ± 0.003 s 13.40x
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> flask (83 files) [default] 0.033 s ± 0.000 s 0.479 s ± 0.006 s 14.70x
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> single-file probe [default] 26.5 ms ± 1.5 ms 87.2 ms ± 3.2 ms 3.28x
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> django (2929 files) [default] 198 MB 139 MB
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> Machine: MacBookPro18,1 (arm64) OS: macOS 26.5.1 CPU: Apple M1 Pro RAM: 16 GB
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> New CLI: complexipy 8.3.0 (built from 83fbd1d, python 3.12.12)
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

> Date: 2026-11-01
>
> — [complexipy.com/benchmarks/](https://complexipy.com/benchmarks/)

</details>
