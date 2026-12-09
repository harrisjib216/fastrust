# yaml-rs (YAML parser and writer, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `Unlicense` · 🟢 active

> Rust YAML for Python; loads 88x faster than pure-Python PyYAML and 7x faster than its libyaml CLoader, but not the fastest: yamlrocks and ryaml beat it in its own benchmark.

| | |
|---|---|
| **Beats** | PyYAML 6.0.4 (pure Python and its libyaml CLoader/CDumper); also ruamel.yaml, and the Rust-backed ryaml and yamlrocks |
| **Claimed result** | Linux, seconds for the load benchmark: yamlrocks 0.2615 (x1.00), ryaml 0.2872 (x1.10), yaml_rs 0.3088 (x1.18), PyYAML (CLoader) 2.1822 (x8.35), PyYAML 27.2151 (x104.08), ruamel.yaml 37.9466 (x145.12). Dumps: yamlrocks 0.0400, ryaml 0.0512, yaml_rs 0.0653 (x1.63), PyYAML (CDumper) 0.1894, PyYAML 12.2442. macOS loads: ryaml 0.2369, yaml_rs 0.3816 (x1.61), PyYAML 16.7757 |
| **Workload** | Load a sample YAML file 25 times with each library, and dump the resulting object, on GitHub-hosted Linux, macOS and Windows runners. |
| **Metric** | time |
| **Hardware** | AMD EPYC 7763 (Linux runner); Apple M1 virtual machine (macOS runner) |
| **OS** | Linux 7.0.0-1020-azure; macOS (Darwin 25.6.0); Windows Server 2025 |
| **Toolchain** | Python 3.14.10; yaml_rs 0.1.6, PyYAML 6.0.4, ryaml 0.6.0, yamlrocks 0.7.1 |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-10-18 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install yaml-rs |
| **Links** | [repository](https://github.com/lava-sh/yaml-rs) · [documentation](https://pypi.org/project/yaml-rs/) · [benchmark](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg) |

## Verdict

yaml-rs is much faster than PyYAML in the project's own daily benchmark: 0.309 s against 27.2 s for pure-Python PyYAML (88x) and 2.18 s for the libyaml CLoader (7.1x) on Linux. But the README's 'fastest YAML parser in Python' is contradicted by the same charts: yamlrocks and ryaml loaded faster on Linux (1.18x and 1.07x) and macOS, ryaml did on Windows, and on dumps yaml-rs is third behind both (0.0653 s vs 0.0400 s).

**Why tier A:** First-party, but the benchmark script is public and each chart states Python version, OS, CPU and every library's version; results are regenerated daily in a public repository.

## Use it when

- You load large or many YAML files with PyYAML's pure-Python loader
- You want a YAML 1.2 loader with a small, safe-by-default API

## Skip it when

- Raw speed is the goal: yamlrocks and ryaml were faster in the same benchmark
- You need ruamel.yaml's round-tripping of comments and formatting

## How it is fast

Scanning, parsing and construction of Python objects happen in one Rust call; PyYAML's default loader runs the scanner, parser, composer and constructor as Python classes, and even CLoader builds Python objects through PyYAML's Python constructor.

## What it costs

- A compiled dependency
- Different API and type handling from PyYAML

## Problems with the evidence

- The README claims the fastest YAML parser, which its own charts do not show
- First-party CI benchmark on one sample file; the cited charts are from the 2026-12-08 commit

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> * The fastest YAML parser in Python (see [benchmarks](https://github.com/lava-sh/yaml-rs/tree/main/benchmark))
>
> — [github.com/lava-sh/yaml-rs/blob/8ea9bc670eeff4108b4cb13555329756671…](https://github.com/lava-sh/yaml-rs/blob/8ea9bc670eeff4108b4cb135553297566712bc99/README.md)

> Python: 3.14.10 (Linux 7.0.0-1020-azure) | CPU: AMD EPYC 7763 64-Core Processor
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg)

> Parser: yamlrocks 0.7.1; Execution Time (seconds, lower=better): 0.261488418333; parser: yamlrocks; label: 0.2615s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg)

> Parser: ryaml 0.6.0; Execution Time (seconds, lower=better): 0.287159972333; parser: ryaml; label: 0.2872s (x1.10)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg)

> Parser: yaml_rs 0.1.6; Execution Time (seconds, lower=better): 0.30878963; parser: yaml_rs; label: 0.3088s (x1.18)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg)

> Parser: PyYAML (CLoader) 6.0.4; Execution Time (seconds, lower=better): 2.18223391167; parser: PyYAML (CLoader); label: 2.1822s (x8.35)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg)

> Parser: PyYAML 6.0.4; Execution Time (seconds, lower=better): 27.2150998123; parser: PyYAML; label: 27.2151s (x104.08)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg)

> Parser: ruamel.yaml 0.19.1; Execution Time (seconds, lower=better): 37.946573658; parser: ruamel.yaml; label: 37.9466s (x145.12)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-loads.svg)

> Parser: yamlrocks 0.7.1; Execution Time (seconds, lower=better): 0.039991923; parser: yamlrocks; label: 0.0400s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-dumps.svg)

> Parser: ryaml 0.6.0; Execution Time (seconds, lower=better): 0.0512042483333; parser: ryaml; label: 0.0512s (x1.28)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-dumps.svg)

> Parser: yaml_rs 0.1.6; Execution Time (seconds, lower=better): 0.0652681036667; parser: yaml_rs; label: 0.0653s (x1.63)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-dumps.svg)

> Parser: PyYAML (CDumper) 6.0.4; Execution Time (seconds, lower=better): 0.189409180667; parser: PyYAML (CDumper); label: 0.1894s (x4.74)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-dumps.svg)

> Parser: PyYAML 6.0.4; Execution Time (seconds, lower=better): 12.2442379663; parser: PyYAML; label: 12.2442s (x306.17)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/ubuntu-dumps.svg)

> label: 0.2369s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/macos-loads.svg)

> Parser: yaml_rs 0.1.6; Execution Time (seconds, lower=better): 0.381
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/macos-loads.svg)

> label: 0.3816s (x1.61)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/macos-loads.svg)

> label: 16.7757s (x70.82)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/macos-loads.svg)

> label: 0.2365s (x1.00)
>
> — [github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee…](https://github.com/lava-sh/benchmarks/blob/9c3a237951e937a6de23bd87e2090aee556ac72d/yaml-rs/windows-loads.svg)

> N = 25
>
> — [github.com/lava-sh/yaml-rs/blob/8ea9bc670eeff4108b4cb13555329756671…](https://github.com/lava-sh/yaml-rs/blob/8ea9bc670eeff4108b4cb135553297566712bc99/benchmark/run.py)

</details>
