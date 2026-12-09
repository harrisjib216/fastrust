# vulture-rs (Rust reimplementation of the vulture dead-code finder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (built on Ruff's Python parser), shipped as a Python wheel with a vulture binary` · `MIT` · ⚪ unknown

> Drop-in Rust rewrite of the vulture dead-code finder with byte-identical output; 13.5x faster single-threaded and 33x on 8 threads than vulture 2.13 in its own run.

| | |
|---|---|
| **Beats** | vulture 2.13 (Python) |
| **Claimed result** | 6,553-file production codebase, 8 cores, median of 5: vulture 2.13 14.31 s vs vulture-rs 0.43 s with 8 threads (33x) and 1.06 s with 1 thread (13.5x). site-packages corpus (22,286 files): 137s -> 3.4s, 41x. requests, flask, click, rich, celery, django (3,736 files): 25-54x |
| **Workload** | Running the vulture CLI with the same flags over a Python codebase and comparing wall time and output. |
| **Metric** | wall time (median of 5) |
| **Hardware** | 8 cores (CPU not stated) |
| **Toolchain** | vulture-rs 1.0.0 wheels |
| **Measured** | 2026-07 |
| **Platforms** | Wheels for Linux x86_64/aarch64 and macOS arm64 only |
| **Install** | pip install vulture-rs |
| **Links** | [documentation](https://pypi.org/project/vulture-rs/) · [benchmark](https://pypi.org/pypi/vulture-rs/1.0.0/json) |

## Verdict

On a 6,553-file production codebase vulture-rs took 0.43 s with 8 threads against 14.31 s for vulture 2.13 (33x) and 1.06 s single-threaded (13.5x), with byte-identical output; it also reports 41x on a 22,286-file site-packages tree and 25-54x on six open-source repositories.

**Why tier C:** First-party numbers from the package description; the main codebase is private, no hardware model or versions beyond '8 cores' are given, and no public source repository is linked.

## Use it when

- You run vulture in CI on a large codebase and want the same output faster
- Tools in your pipeline shell out to a vulture binary on PATH

## Skip it when

- You are on Windows or Linux/macOS architectures without wheels: there is no sdist
- You need vulture's Python API rather than the CLI

## How it is fast

Files are parsed with Ruff's Rust Python parser and analysed in parallel threads, instead of vulture walking CPython ast trees in one Python process.

## What it costs

- Wheels only, three platforms
- Versioned independently of vulture; upstream changes after 2.13 are not tracked automatically

## Problems with the evidence

- No public repository or hardware details; the headline codebase is private
- Parity is pinned to vulture 2.13, with a list of deliberate deviations

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> A large production codebase (6,553 files), 8 cores, median of 5:
>
> — [pypi.org/pypi/vulture-rs/1.0.0/json](https://pypi.org/pypi/vulture-rs/1.0.0/json)

> | Python vulture 2.13    | 14.31 s   | 1x      |
>
> — [pypi.org/pypi/vulture-rs/1.0.0/json](https://pypi.org/pypi/vulture-rs/1.0.0/json)

> | vulture-rs (8 threads) | 0.43 s    | 33x     |
>
> — [pypi.org/pypi/vulture-rs/1.0.0/json](https://pypi.org/pypi/vulture-rs/1.0.0/json)

> | vulture-rs (1 thread)  | 1.06 s    | 13.5x   |
>
> — [pypi.org/pypi/vulture-rs/1.0.0/json](https://pypi.org/pypi/vulture-rs/1.0.0/json)

> and a 22,286-file `site-packages` corpus (58k findings, 137s -> 3.4s, 41x)
>
> — [pypi.org/pypi/vulture-rs/1.0.0/json](https://pypi.org/pypi/vulture-rs/1.0.0/json)

> celery, django; 3,736 files, 25-54x) — byte-identical.
>
> — [pypi.org/pypi/vulture-rs/1.0.0/json](https://pypi.org/pypi/vulture-rs/1.0.0/json)

</details>
