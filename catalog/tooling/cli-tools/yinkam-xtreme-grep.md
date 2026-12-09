# xerg (parallel grep, against system grep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Multi-threaded grep with structured output: 18-34x faster than single-threaded macOS grep on a big directory, mostly by using 5-7 cores; ripgrep not compared.

| | |
|---|---|
| **Beats** | The macOS system grep, single-threaded, searching recursively |
| **Claimed result** | Large dataset (target/): system grep 28,122ms at ~96% CPU vs xerg 1,590ms at ~484% (17.7x) vs xerg -x 835ms at ~745% (33.7x); single file 4.0ms vs 3.0ms; small multi-file set 3.0ms vs 3.0ms / 4.0ms |
| **Workload** | Recursive regex search of a single file, a ~8-file src/ directory, and a Cargo target/ directory with many files |
| **Metric** | wall time (average) and CPU utilisation |
| **Hardware** | macOS, multi-core system |
| **OS** | macOS |
| **Toolchain** | Release builds |
| **Last commit** | 2025-11-14 |
| **Platforms** | Unix-like systems |
| **Install** | cargo install xerg |
| **Links** | [repository](https://github.com/yinkam/xtreme-grep) · [documentation](https://docs.rs/xerg) · [benchmark](https://github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725eda96b87/README.md) |

## Verdict

The 17.7x and 33.7x figures come from one large search of a Cargo target/ directory in which grep ran on about one core (~96% CPU) and xerg on 5-7 (~484% and ~745%); in CPU time xerg -x did roughly 4.3x less work (derived from page data), and on a single file or a small source tree it was at parity or 1 ms either way. The baseline is the macOS system grep rather than GNU grep, and ripgrep, the obvious parallel competitor, is not compared.

**Why tier C:** First-party; benches are in the repository, but the machine is described only as 'macOS, Multi-core system', the grep variant and flags aren't stated and the times are rounded to whole milliseconds.

## Use it when

- Searching large trees on macOS where only the system grep is installed and you want grouped, highlighted output

## Skip it when

- You already have ripgrep, the established parallel search tool, which was not compared
- Single files or small directories, where it measured at parity with grep

## How it is fast

Walks and searches files in parallel across cores with an adaptive file reader; -x mode drops formatting and writes raw file:line:content output directly.

## What it costs

- Uses several cores by default

## Problems with the evidence

- Multi-core xerg vs single-core grep
- macOS system grep, not GNU grep; no grep flags shown
- Hardware unspecified

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | **Single File Search** | System grep | 4.0ms | ~58% | Baseline (single-file) | |  | xerg (default) | 3.0ms | ~121% | 1.0ms faster (25% speedup) |
>
> — [github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725…](https://github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725eda96b87/README.md)

> | **Small multi-file set (src/ ~8 files)** | System grep | 3.0ms | ~77% | Small set baseline | |  | xerg (default) | 3.0ms | ~137% | Performance parity achieved | |  | xerg -x | 4.0ms | ~168% | 1.0ms slower (25% overhead) |
>
> — [github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725…](https://github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725eda96b87/README.md)

> | **Large Dataset (target/ - many files)** | System grep | 28,122ms | ~96% | Heavy single-threaded workload | |  | xerg (default) | 1,590ms | ~484% | **17.7x faster than grep** | |  | xerg -x | 835ms | ~745% | **33.7x faster than grep** |
>
> — [github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725…](https://github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725eda96b87/README.md)

> **Test Environment**: macOS, Multi-core system, Release builds
>
> — [github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725…](https://github.com/yinkam/xtreme-grep/blob/d9dcede4962e8f8521f4005dc055c725eda96b87/README.md)

</details>
