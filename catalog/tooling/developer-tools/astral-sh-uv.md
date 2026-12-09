# uv (Python package installer and project manager)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (standalone binary; also shipped as a Python wheel)` · `MIT OR Apache-2.0` · 🟢 active

> Rust replacement for pip, pip-tools and virtualenv; 80-115x faster with a warm cache but 8-10x without one in Astral's own launch benchmark.

| | |
|---|---|
| **Beats** | pip, through pip-tools' pip-sync (install) and pip-compile (resolve), on Python 3.12; python -m venv and virtualenv for environment creation |
| **Claimed result** | README: 10-100x faster than pip. Launch post: 8-10x faster than pip and pip-tools without caching, 80-115x with a warm cache; warm install of Trio's dependencies uv 0.06s vs pip-sync 4.63s, Poetry 0.99s and PDM 1.90s; venv creation about 80x faster than python -m venv and 7x faster than virtualenv. Warm install ratio 77x pip-sync (derived from page data) |
| **Workload** | Install (sync) and resolve (lock) the dependencies of Trio's docs-requirements.in, with a warm cache (environment recreated, packages already downloaded) and with a cold cache, timed with hyperfine; creating a virtual environment with and without seed packages. |
| **Metric** | time |
| **OS** | macOS |
| **Toolchain** | Python 3.12.4 for the non-uv tools (BENCHMARKS.md); uv release build at the time (0.1.x for the February 2024 post); uv itself is written in Rust |
| **Measured** | 2024-02-15 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows on x86-64 and ARM64, plus other Linux targets |
| **Install** | curl -LsSf https://astral.sh/uv/install.sh \| sh, or pip install uv |
| **Links** | [repository](https://github.com/astral-sh/uv) · [documentation](https://docs.astral.sh/uv/) · [benchmark](https://astral.sh/blog/uv) |

## Verdict

uv's README says it is 10-100x faster than pip. Astral's launch post, which the figure comes from, measured 8-10x without a cache and 80-115x with a warm cache, against pip-tools on one project (Trio's docs requirements) on macOS. The warm-cache figure holds as published (pip-sync 4.63 s against 0.06 s), but the low end of the headline rounds up the cold-cache result, and the current benchmark page shows only chart images, compares against pip-sync rather than pip, and has no independent counterpart in text.

**Why tier C:** First-party. The benchmark scripts (a hyperfine wrapper) and the requirements file are public and the OS and Python version are stated, but no CPU, network or uv version is given, and the current BENCHMARKS.md has its numbers only in images.

## Use it when

- You recreate environments or install into fresh ones often (CI with a cached uv directory, tests, containers): the warm-cache case is where the 80-115x comes from
- You resolve or lock large dependency sets repeatedly

## Skip it when

- Your installs are dominated by building a heavy source distribution: BENCHMARKS.md warns the bottleneck is then the build, not the tool
- You need pip's exact behavior in every edge case: uv's pip interface is compatible but not identical

## How it is fast

uv resolves with a PubGrub-based solver that fetches only the metadata it needs (range requests into wheels), downloads in parallel, and keeps one global cache of unpacked wheels that it hardlinks, reflinks or copies into each environment instead of unpacking again. It is a native binary, so there is no interpreter start-up or Python-level overhead.

## What it costs

- A separate binary outside the Python installation, with its own cache directory that can grow large
- Some pip options and behaviors differ in the uv pip interface

## Problems with the evidence

- The published figures come from the February 2024 launch post (uv 0.1.x); uv is now 0.13.13, and the current BENCHMARKS.md shows only chart images with no numbers in text
- The comparisons are against pip-tools (pip-sync and pip-compile), Poetry and PDM, not plain pip install
- One project (Trio's docs requirements) on macOS, where uv uses reflinks; BENCHMARKS.md notes results vary widely by OS, filesystem and package set
- No CPU or network conditions are stated, which matter most for cold-cache runs
- Independent production report (Streamlit Community Cloud, April 2024): switching every app from pip to uv cut average dependency install time from 60 s to 20 s, about 3x, well below the 10-100x headline

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> - [10-100x faster](https://github.com/astral-sh/uv/blob/main/BENCHMARKS.md) than `pip`.
>
> — [github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc4374719…](https://github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc437471993/README.md)

> In the above benchmarks, uv is 8-10x faster than pip and pip-tools without caching, and 80-115x faster when running with a warm cache (e.g., recreating a virtual environment or updating a dependency).
>
> — [astral.sh/blog/uv](https://astral.sh/blog/uv)

> uv poetry pdm pip-sync 0.99s 1.90s 4.63s 0.06s
>
> — [astral.sh/blog/uv](https://astral.sh/blog/uv)

> Resolving (left) and installing (right) the Trio dependencies with a warm cache, to simulate recreating a virtual environment or adding a dependency to an existing project
>
> — [astral.sh/blog/uv](https://astral.sh/blog/uv)

> It's about 80x faster than python -m venv and 7x faster than virtualenv, with no dependency on Python.
>
> — [astral.sh/blog/uv](https://astral.sh/blog/uv)

> aria-label="Sum of time: 4.6313483826; tool: pip-sync; timeFormat: 4.63s"
>
> — [github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc4374719…](https://github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc437471993/assets/svg/Benchmark-Light.svg)

> aria-label="Sum of time: 0.0576289908; tool: uv; timeFormat: 0.06s"
>
> — [github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc4374719…](https://github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc437471993/assets/svg/Benchmark-Light.svg)

> All benchmarks were computed on macOS using Python 3.12.4 (for non-uv tools), and come with a few important caveats:
>
> — [github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc4374719…](https://github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc437471993/BENCHMARKS.md)

> This document benchmarks against Trio's `docs-requirements.in`, as a representative example of a real-world project.
>
> — [github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc4374719…](https://github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc437471993/BENCHMARKS.md)

> To benchmark installation against pip-sync, Poetry, and PDM:
>
> — [github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc4374719…](https://github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc437471993/BENCHMARKS.md)

> ![install-warm](https://github.com/user-attachments/assets/84118aaa-d030-4e29-8f1e-9483091ceca3)
>
> — [github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc4374719…](https://github.com/astral-sh/uv/blob/bb710c9be5cf80211b8d19065534bbc437471993/BENCHMARKS.md)

> In mid-April 2024, we switched all users of pip on Streamlit Community Cloud to uv, resulting in the average dependency install time dropping from 60 to 20 seconds.
>
> — [discuss.streamlit.io/t/pip-vs-uv-how-streamlit-cloud-sped-up-app-lo…](https://discuss.streamlit.io/t/pip-vs-uv-how-streamlit-cloud-sped-up-app-load-times-by-55/74700)

> This meant that total average spin up times dropped 55% - from 90 to 40 seconds.
>
> — [discuss.streamlit.io/t/pip-vs-uv-how-streamlit-cloud-sped-up-app-lo…](https://discuss.streamlit.io/t/pip-vs-uv-how-streamlit-cloud-sped-up-app-load-times-by-55/74700)

</details>
