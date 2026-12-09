# Ruff linter (ruff check)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (standalone binary, also shipped as a Python wheel)` · `MIT` · 🟢 active

> Rust replacement for Flake8 and its plugins; 10x faster than Flake8 on 4 vCPUs and 25x-50x on a Mac in an independent 2026 run, 42x in Astral's 2023 CPython benchmark.

| | |
|---|---|
| **Beats** | Flake8 (pyflakes plus pycodestyle), and in Ruff's own benchmark also Pylint, pyflakes, pycodestyle and autoflake run on their own |
| **Claimed result** | README: 10-100x faster than existing linters (like Flake8). Independent (pip's code, about 134,000 lines, E, W and F rules): flake8 7.3.0 1.15s vs Ruff 0.15.22 with cache disabled 0.11s in a 4-vCPU Debian container, 1.0s vs 0.02-0.04s on an M-series Mac; the page calls it a 10x gap on identical hardware. Astral (linting CPython from scratch, hyperfine): Ruff 294.3 ms vs flake8 12.260 s, 41.66 ± 1.18 times faster; pyflakes 53.64 ± 0.77, pycodestyle 159.43 ± 2.48 and autoflake 20.98 ± 0.62 times faster; README chart Ruff 0.29s, Flake8 12.26s, Pylint 62 s |
| **Workload** | Linting a whole codebase from scratch with no cache: pip's source with the E, W and F rule families selected in both tools (independent), and a CPython 3.10 checkout with each tool's default rules (Astral's benchmark; Pylint with -j 0 -E) |
| **Metric** | wall time |
| **Hardware** | Independent: a fresh Debian container with 4 vCPUs, and an unspecified M-series Mac. Astral's run: not stated |
| **OS** | Debian (container) and macOS |
| **Toolchain** | Independent: Ruff 0.15.22, flake8 7.3.0. Astral's run: Python 3.11 with the tool versions pinned in scripts/benchmarks; Ruff 0.0.2xx (the numbers have been in CONTRIBUTING.md since February 2023); current Ruff is 0.17.6 built with Rust 1.100.0 |
| **Measured** | 2026-12-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64, plus other Linux targets |
| **Install** | pip install ruff, uv tool install ruff, or a standalone binary; then ruff check |
| **Links** | [repository](https://github.com/astral-sh/ruff) · [documentation](https://docs.astral.sh/ruff/linter/) · [benchmark](https://pydevtools.com/handbook/explanation/ruff-vs-flake8/) |

## Verdict

Ruff's README says it is 10-100x faster than existing linters like Flake8. Its own hyperfine run on CPython had it 41.66x faster than Flake8, 53.64x than pyflakes and 159.43x than pycodestyle, with Pylint over 60 s against 0.29 s, but those numbers date from early 2023. An independent December 2026 measurement on pip's code with the same E, W and F rules found Ruff 0.15.22 10x faster than Flake8 7.3.0 in a 4-vCPU container and 25x to 50x faster on an M-series Mac (derived from page data): the claim holds, at its low end on small machines.

**Why tier B:** The December 2026 pip measurement is independent of Astral and states tool versions and the two machines, but publishes no script. Astral's own comparison has public scripts (scripts/benchmarks) and states Python 3.11, but names no hardware and is about four years old.

## Use it when

- Linting large repositories in CI, pre-commit hooks or on every save, where Flake8 or Pylint take seconds to minutes
- You run Flake8 with many plugins (bugbear, comprehensions, simplify and similar) that Ruff reimplements as rule prefixes

## Skip it when

- You depend on a Flake8 plugin or a Pylint check Ruff does not implement, or on Pylint's cross-module inference
- Your codebase is small and Flake8 already finishes in about a second: the absolute saving is under a second

## How it is fast

Ruff parses each file once into its own AST with a hand-written Rust parser and runs every enabled rule over that single tree, where Flake8 runs pyflakes and pycodestyle (and each plugin) as separate Python passes over tokens and ast nodes. Files are checked in parallel across threads, and results are cached per file so unchanged files are skipped on later runs.

## What it costs

- Not every Flake8 plugin or Pylint check is implemented, and Ruff has no plugin system for custom rules
- Default line length (88) and rule selection differ from Flake8's, so a migration changes what is reported

## Problems with the evidence

- Astral's numbers (Ruff about 294 ms, Flake8 12.26 s on CPython) come from early 2023, when Ruff was at 0.0.2xx with far fewer rules; they are still the ones in the README chart and CONTRIBUTING.md
- Astral's benchmark runs each tool with its default rules, which are not the same checks; the independent run selected the same E, W and F families in both
- The independent measurement states versions and machines but publishes no script or run count, and the Mac result is a range (0.02-0.04s)
- The speed-up depends on cores: Flake8 already parallelizes, and the gap was 10x on 4 vCPUs against 25x-50x on the Mac
- Pylint does far more inference than Ruff, so its >60 s is not a like-for-like comparison

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> - ⚡️ 10-100x faster than existing linters (like Flake8) and formatters (like Black)
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/README.md)

> codebase (about 134,000 lines of Python), with both tools set to the full E , W , F rule families:
>
> — [pydevtools.com/handbook/explanation/ruff-vs-flake8/](https://pydevtools.com/handbook/explanation/ruff-vs-flake8/)

> Tool Fresh Debian container (4 vCPUs) M-series Mac flake8 7.3.0 1.15s 1.0s Ruff 0.15.22 (cache disabled) 0.11s 0.02-0.04s
>
> — [pydevtools.com/handbook/explanation/ruff-vs-flake8/](https://pydevtools.com/handbook/explanation/ruff-vs-flake8/)

> That is a 10x gap on identical hardware, wider on fast single-core machines, and with flake8 already parallelizing across cores.
>
> — [pydevtools.com/handbook/explanation/ruff-vs-flake8/](https://pydevtools.com/handbook/explanation/ruff-vs-flake8/)

> Last updated on December 4, 2026
>
> — [pydevtools.com/handbook/explanation/ruff-vs-flake8/](https://pydevtools.com/handbook/explanation/ruff-vs-flake8/)

> Benchmark 1: ./target/release/ruff ./crates/ruff_linter/resources/test/cpython/ --no-cache   Time (mean ± σ):     294.3 ms ±   3.3 ms
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/CONTRIBUTING.md)

> Benchmark 5: flake8 crates/ruff_linter/resources/test/cpython   Time (mean ± σ):     12.260 s ±  0.321 s
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/CONTRIBUTING.md)

> 20.98 ± 0.62 times faster than 'autoflake --recursive --expand-star-imports --remove-all-unused-imports --remove-unused-variables --remove-duplicate-keys resources/test/cpython'    41.66 ± 1.18 times faster than 'flake8 crates/ruff_linter/resources/test/cpython'    53.64 ± 0.77 times faster than 'pyflakes crates/ruff_linter/resources/test/cpython'   159.43 ± 2.48 times faster than 'pycodestyle cra…
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/CONTRIBUTING.md)

> All reported benchmarks were computed using the versions specified by `./scripts/benchmarks/pyproject.toml` on Python 3.11.
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/CONTRIBUTING.md)

> git clone --branch 3.10 https://github.com/python/cpython.git crates/ruff_linter/resources/test/cpython
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/CONTRIBUTING.md)

> Then, from `crates/ruff_linter/resources/test/cpython`, run: `time pylint -j 0 -E $(git ls-files '*.py')`.
>
> — [github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3…](https://github.com/astral-sh/ruff/blob/ca06ff0721f704bb8112914c4fa80edfe9f3eb47/CONTRIBUTING.md)

> aria-label="time: 0.2943; tool: Ruff; timeFormat: 0.29s"
>
> — [user-images.githubusercontent.com/1309177/232603516-4fb4892d-585c-4…](https://user-images.githubusercontent.com/1309177/232603516-4fb4892d-585c-4b20-b810-3db9161831e4.svg)

> aria-label="time: 12.26; tool: Flake8; timeFormat: 12.26s"
>
> — [user-images.githubusercontent.com/1309177/232603516-4fb4892d-585c-4…](https://user-images.githubusercontent.com/1309177/232603516-4fb4892d-585c-4b20-b810-3db9161831e4.svg)

> aria-label="time: 62; tool: Pylint"
>
> — [user-images.githubusercontent.com/1309177/232603516-4fb4892d-585c-4…](https://user-images.githubusercontent.com/1309177/232603516-4fb4892d-585c-4b20-b810-3db9161831e4.svg)

</details>
