# oxradon (Python code metrics, against radon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of radon with the same output and configuration; on one core 10x-16x faster for complexity and Halstead metrics and 40x-180x for raw and MI, more with all cores.

| | |
|---|---|
| **Beats** | radon 6.0.1 on CPython 3.14, the standard Python tool for cyclomatic complexity, Halstead, raw and maintainability-index metrics |
| **Claimed result** | Apple M5, best of 7 runs (3 for radon hal, raw, mi): cc -s on 3,824 third-party files 6.89 s vs 167 ms (41x) and 482 ms on one core (14x); hal -j 6.55 s vs 259 ms (25x), 653 ms one core (10x); raw -s 139 s vs 179 ms (776x), 771 ms one core (180x); mi -s 156 s vs 326 ms (478x), 1.52 s one core (103x); CPython stdlib (1,872 files) cc 5.00 s vs 90 ms (56x); one small file 34-36 ms vs 3 ms (11-12x) |
| **Workload** | All four radon commands over the CPython 3.14 standard library (1,872 files) and 3,824 files from Django, SymPy, SQLAlchemy, Pydantic, Rich, Black, FastAPI and httpx, plus a single small file |
| **Metric** | wall time (best of N runs) |
| **Hardware** | Apple M5, 10 cores, warm file cache |
| **OS** | macOS |
| **Toolchain** | Release profile with fat LTO, codegen-units = 1, panic = abort (rustc 1.97+); radon 6.0.1 on CPython 3.14.10 |
| **Measured** | 2026-11-15 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Prebuilt wheels and binaries for Linux (x86-64, ARM, Alpine) and macOS; no Windows build |
| **Install** | uv tool install oxradon (or pip install oxradon, cargo install oxradon) |
| **Links** | [repository](https://github.com/jsquared-labs/oxradon) · [documentation](https://docs.rs/oxradon) · [benchmark](https://github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08d2b5ea3a4b2/README.md) |

## Verdict

On an Apple M5, oxradon on one core was 10x-16x faster than radon for cc and hal and 40x-180x faster for raw and mi on 1,872-3,824-file trees; with all cores it was 25x-776x. The README attributes most of the raw/mi gap to radon re-tokenizing a growing buffer per logical line (quadratic), so it is largely an algorithmic fix rather than a language speedup.

**Why tier A:** First-party, but scripts/bench.py is in the repository and checks radon analyzed every file, the machine, release profile (fat LTO, one codegen unit), radon and CPython versions and the date are stated, and a one-core column is reported next to the parallel one.

## Use it when

- You run radon in CI or pre-commit on large Python codebases, especially raw or mi
- You want radon's numbers and thresholds without a Python environment

## Skip it when

- You analyze Jupyter notebooks (oxradon skips them)
- You need Windows binaries

## How it is fast

It parses with Ruff's compiled Python parser and analyzes files on every core. For raw and mi it computes logical lines in one pass, where radon re-tokenizes a growing buffer for each logical line, which is quadratic in long statements; that algorithmic change accounts for most of the 100x-plus gaps.

## What it costs

- A reimplementation: edge cases such as Unicode name escapes can parse differently from CPython, as the compatibility notes list
- No Windows build

## Problems with the evidence

- Parallel rows compare all 10 cores with single-process radon; the one-core column is the like-for-like comparison
- radon's hal, raw and mi were timed 3 times rather than 7
- Single machine with a warm file cache
- A new project (0.1.x, published November 2026)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured with `scripts/bench.py` on an Apple M5 with 10 cores and a warm file cache. Each time is the best of 7 runs, except radon's `hal`, `raw` and `mi`, which got 3. The script first checks that radon analyzed
>
> — [github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08…](https://github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08d2b5ea3a4b2/README.md)

> | `cc -s` | CPython 3.14 stdlib (1,872 files) | 5.00 s | **90 ms** (56x) | 311 ms (16x) | | `cc -s` | Third-party packages (3,824 files) | 6.89 s | **167 ms** (41x) | 482 ms (14x) | | `hal -j` | stdlib | 3.96 s | **131 ms** (30x) | 350 ms (11x) | | `hal -j` | Third-party packages | 6.55 s | **259 ms** (25x) | 653 ms (10x) | | `raw -s` | stdlib | 32.1 s | **206 ms** (156x) | 500 ms (64x) | | `raw -…
>
> — [github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08…](https://github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08d2b5ea3a4b2/README.md)

> `cc` and `hal` gain from Ruff's compiled parser and from using every core. `raw` and `mi` gain much more. For each logical line, radon re-tokenizes a growing buffer, which is quadratic in long statements. oxradon gets the same answers in one pass, so most of that gap is the algorithm, not Rust. The one-file row is mostly Python's start-up time.
>
> — [github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08…](https://github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08d2b5ea3a4b2/README.md)

> oxradon is checked against radon 6.0.1 on Python 3.14.10
>
> — [github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08…](https://github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08d2b5ea3a4b2/README.md)

> "measured": "2026-11-15"
>
> — [github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08…](https://github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08d2b5ea3a4b2/docs/bench.json)

> lto = "fat" codegen-units = 1
>
> — [github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08…](https://github.com/jsquared-labs/oxradon/blob/52ca833f696549dbd7bd4561ece08d2b5ea3a4b2/Cargo.toml)

</details>
