# pyproject-udeps (unused-dependency finder for pyproject.toml)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BlueOak-1.0.0` · 🟢 active

> Unused-dependency finder for pyproject.toml built on ruff's parser; 8x faster than deptry and 50x-199x faster than Python checkers on Prefect, and the most accurate in the author's audit.

| | |
|---|---|
| **Beats** | deptry 0.25.1 (Python with a Rust import parser), the most used unused-dependency checker; creosote, fawltydeps, pip-extra-reqs, py-unused-deps and pytomlcleaner also measured |
| **Claimed result** | hyperfine on PrefectHQ/prefect 3.9.0, mean: pyproject-udeps 35.0 ± 3.3 ms; deptry 282.0 ± 4.3 ms (8.07 ± 0.77 relative); py-unused-deps 1732.0 ms (49.55); creosote 2271.3 ms (64.98); pytomlcleaner 4061.1 ms (116.19); fawltydeps 6179.3 ms (176.78); pip-extra-reqs 6955.8 ms (199.00). |
| **Workload** | Finding unused declared dependencies in PrefectHQ/prefect 3.9.0 (1926 Python files, 589454 lines of code, 57 runtime dependencies) after uv sync |
| **Metric** | mean wall time (ms), hyperfine --warmup 2 |
| **Hardware** | AMD Ryzen 7 7800X3D, 64 GB RAM |
| **OS** | Arch Linux |
| **Toolchain** | Python 3.14.8; pyproject-udeps 0.4.0, deptry 0.25.1, py-unused-deps 0.4.2, creosote 5.2.0, pytomlcleaner 1.0.0, pip-extra-reqs 3.1.0, fawltydeps 0.20.0 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS, Windows (cargo, AUR, mise, GitHub Action); MSRV 1.98 |
| **Install** | cargo install pyproject-udeps |
| **Links** | [repository](https://github.com/lukehsiao/pyproject-udeps) · [documentation](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md) · [benchmark](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md) |

## Verdict

On PrefectHQ/prefect 3.9.0 (1,926 Python files, 57 runtime dependencies) pyproject-udeps took 35.0 ms against 282.0 ms for deptry limited to its unused-dependency check (8.07x) and 1.7-7.0 s for the pure-Python tools (50x-199x). The same README audits correctness: it reported all six never-imported dependencies with no false positives, while deptry found four, also with none. The comparison is reproducible: public target commit, exact commands and hardware.

**Why tier A:** Runnable reproduction (pinned public target, uv sync, exact hyperfine command with every tool's flags and versions) on a stated machine and Python version; first-party but the tool versions and a manual accuracy audit are published alongside.

## Use it when

- You want a fast CI check for unused dependencies in a PEP 621 project
- Your dependencies include namespace packages or lazily imported modules

## Skip it when

- You also need missing or transitive dependency checks, which deptry does and pyproject-udeps does not
- A dependency's import name is not in its embedded map (expect a false positive until the map is updated)

## How it is fast

A native binary parses every file with ruff's error-resilient Python parser and matches imports against an embedded import-name map, without starting Python or reading installed-package metadata from a virtualenv.

## What it costs

- Static import matching: dependencies used only at runtime (plugins, drivers) are reported unless ignored

## Problems with the evidence

- deptry was restricted to DEP002 so all tools did the same job; its full default run does more
- Measured by the tool's author on one project and machine
- hyperfine was run with -i, ignoring non-zero exit codes

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> The target is [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) at release [`3.9.0`](https://github.com/PrefectHQ/prefect/tree/1ef3e516d3b3449d19f65b30c45d1e0bff656396) (2026-10-21). It is a popular project in active development, with a standard uv-based PEP 621 layout and 57 declared runtime dependencies.
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

> Python                 1926       712105       589454        20079       102572
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

> The benchmarks ran with [hyperfine](https://github.com/sharkdp/hyperfine) on a desktop with an AMD Ryzen 7 7800X3D and 64 GB of RAM (Arch Linux, Python 3.14.8).
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

> | `pyproject-udeps` | 35.0 ± 3.3 | 30.5 | 43.0 | 1.00 | | `deptry` | 282.0 ± 4.3 | 275.3 | 288.9 | 8.07 ± 0.77 | | `py-unused-deps` | 1732.0 ± 77.7 | 1658.1 | 1886.3 | 49.55 ± 5.18 | | `creosote` | 2271.3 ± 14.3 | 2249.1 | 2295.1 | 64.98 ± 6.15 | | `pytomlcleaner` | 4061.1 ± 54.1 | 3970.8 | 4122.9 | 116.19 ± 11.08 | | `fawltydeps` | 6179.3 ± 67.4 | 6067.4 | 6288.4 | 176.78 ± 16.80 | | `pip-extra-r…
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

> The deptry `--ignore` limits it to `DEP002` (unused dependencies), which is what the other tools check.
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

> ❯ hyperfine --warmup 2 -i \
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

> | `pyproject-udeps` | 0.4.0 | 6 | 6 | 0 | | `deptry` | 0.25.1 | 4 | 4 | 0 | | `py-unused-deps` | 0.4.2 | 5 | 4 | 1 | | `creosote` | 5.2.0 | 7 | 4 | 3 | | `pytomlcleaner` | 1.0.0 | 0 | 0 | 0 | | `pip-extra-reqs` | 3.1.0 | 5 | 4 | 1 | | `fawltydeps` | 0.20.0 | 28 | 4 | 12, plus 12 dev-group flags |
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

> `pyproject-udeps` parses each Python file in your project with the error-resilient parser of [ruff](https://github.com/astral-sh/ruff).
>
> — [github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22b…](https://github.com/lukehsiao/pyproject-udeps/blob/88488f2c881920065cde1b22be7dd15c5fca4f2d/README.md)

</details>
