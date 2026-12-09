# PyOxidizer (oxidized_importer: Python module imports from memory)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟡 stale

> Packs a Python app into one binary whose Rust importer loads modules from memory; vs python3.7 it imported the stdlib 1.19x faster and cut Mercurial test CPU time 12.4%.

| | |
|---|---|
| **Beats** | CPython 3.7's default import machinery (the sys.path filesystem finders) in a stock python3.7 executable, run with -S in the stdlib test and with the site module in the Mercurial test; zipimport.zipimporter for the zip-file test |
| **Claimed result** | Importing 506 standard-library modules on macOS: python3.7 -S 258.8 ms, a PyOxidizer binary using Python's filesystem importer 249.4 ms, one importing from memory 217.6 ms; hyperfine: 1.15 ± 0.04 times faster than the filesystem variant and 1.19 ± 0.05 times faster than python3.7. Mercurial's test harness on a Ryzen 3950X, CPU time: 11,287 s traditional python3.7 script, 10,735 s oxidized (Python's importer, no site), 10,186 s filesystem-relative resources, 9,883 s in-memory (87.6% of the original). OxidizedZipFinder importing ~450 standard-library modules on a Ryzen 5950X: zipimporter 205.07 ms vs 168.70 ms (from memory) and 184.74 ms (from a file) on Linux, 235.73 ms vs 147.14 ms and 167.10 ms on Windows. PyOxidizer's own importer alone (filesystem and in-memory vs oxidized) cut CPU time by 5.1% and 7.9%, and OxidizedZipFinder from memory is 1.22x (Linux) and 1.60x (Windows) faster than zipimporter (derived from page data). |
| **Workload** | A script importing the whole standard library (506 modules) on macOS; Mercurial's full test harness, which starts tens of thousands of Python processes; importing ~450 standard-library modules from a zip file |
| **Metric** | wall time (hyperfine mean, 50 runs); total CPU time of a test-suite run (s); import time (ms) |
| **Hardware** | macOS machine (CPU not stated) for the stdlib test; AMD Ryzen 9 3950X for the Mercurial test; AMD Ryzen 9 5950X for the zip-importer test |
| **OS** | macOS (stdlib test); Linux (Mercurial test); Linux and Windows (zip-importer test) |
| **Toolchain** | CPython 3.7 (python3.7) for the stdlib and Mercurial tests; rustc version not stated |
| **Measured** | 2020-04 |
| **Last commit** | 2024-11-03 |
| **Platforms** | Linux, macOS and Windows; embeds CPython 3.8 to 3.10 in the last releases (0.24.0, December 2022) |
| **Install** | cargo install pyoxidizer (or pip install pyoxidizer); the importer alone: pip install oxidized-importer |
| **Links** | [repository](https://github.com/indygreg/PyOxidizer) · [documentation](https://pyoxidizer.readthedocs.io/en/stable/) · [benchmark](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst) |

## Verdict

The published numbers show a real but modest win: 1.19x on a contrived script that imports 506 standard-library modules, and 12.4% less CPU time across Mercurial's test suite, of which about 4.9 points come from not loading the site module rather than from the Rust importer (derived from page data). The measurements are on Python 3.7 from 2019-2021, and the author wrote in March 2024 that PyOxidizer is effectively dead.

**Why tier C:** First-party documentation with hyperfine output (50 runs) and a CPU-time table; the Mercurial run names a Ryzen 3950X on Linux, but the macOS run names no machine, the import_stdlib.py script is not in the repository, and no rustc version is given.

## Use it when

- A Python command-line tool is started very often, as in a test harness or a shell prompt, so per-process import overhead adds up
- You already want a single self-contained executable and the faster imports are a bonus

## Skip it when

- Your program is long-running: the win is a few to tens of milliseconds at start-up
- You need a maintained packaging tool: the author called the project effectively dead in 2024 and its last release embeds CPython 3.8 to 3.10

## How it is fast

All Python resources are indexed at build time and packed, often into the executable itself; an import becomes a lookup in that index, and module bytecode is read from memory without the stat/open/read calls Python's path-based finders make for each sys.path entry. The finder is written in Rust rather than in Python's importlib.

## What it costs

- In-memory resources rely on PyOxidizer's custom importer; packages that expect __file__ or read data files from disk need extra configuration
- Builds use PyOxidizer's own standalone CPython distributions rather than the system Python

## Problems with the evidence

- The 12.4% Mercurial saving mixes effects: 4.9 points come from the oxidized build not loading the site module (equivalent to python -S), which a stock interpreter can also do
- The stdlib test is contrived by the docs' own account; it imports every module once
- Measured on Python 3.7 (and unspecified versions for the zip test); later CPython releases changed start-up, so the gap on a current interpreter is unmeasured
- The zip-finder doc says the module sets and Python versions differed between the Linux and Windows runs, so only same-row comparisons are valid
- The author wrote in March 2024 that PyOxidizer and the projects under its umbrella are effectively in a zombie state

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Benchmark #1: /usr/local/bin/python3.7 -S import_stdlib.py      Time (mean ± σ):     258.8 ms ±   8.9 ms    [User: 220.2 ms, System: 34.4 ms]
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> Benchmark #2: import-stdlib-filesystem      Time (mean ± σ):     249.4 ms ±   3.7 ms    [User: 216.3 ms, System: 29.8 ms]
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> Benchmark #3: import-stdlib-memory      Time (mean ± σ):     217.6 ms ±   6.4 ms    [User: 200.4 ms, System: 13.7 ms]
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> 'import-stdlib-memory' ran        1.15 ± 0.04 times faster than 'import-stdlib-filesystem'        1.19 ± 0.05 times faster than '/usr/local/bin/python3.7 -S import_stdlib.py'
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> These measurements were obtained on macOS and the ``import_stdlib.py`` script imports 506 modules.
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> We run the full Mercurial test harness on Linux on a Ryzen 3950X CPU using the following variants:
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> | traditional |       11,287 |         0 |    100 | +-------------+--------------+-----------+--------+ | oxidized    |       10,735 |      -552 |   95.1 | +-------------+--------------+-----------+--------+ | filesystem  |       10,186 |    -1,101 |   90.2 | +-------------+--------------+-----------+--------+ | in-memory   |        9,883 |    -1,404 |   87.6 |
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> *oxidized* over *traditional* is a rough proxy for the benefits of   ``python -S`` over ``python``.
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/pyoxidizer/docs/pyoxidizer_packaging_performance.rst)

> A test importing the ~450 modules that constitute the Python standard library yielded the following results:
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/python-oxidized-importer/docs/oxidized_importer_zip_finder.rst)

> | Ryzen 5950X Linux   |       205.07 ms |   168.70 ms | 184.74 ms |          126.33 ms |
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/python-oxidized-importer/docs/oxidized_importer_zip_finder.rst)

> | Ryzen 5950X Windows |       235.73 ms |   147.14 ms | 167.10 ms |          140.21 ms |
>
> — [github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d82…](https://github.com/indygreg/PyOxidizer/blob/1ceca8664c71f39e849ce4873e00d821504b32bd/python-oxidized-importer/docs/oxidized_importer_zip_finder.rst)

> PyOxidizer and all the projects under its umbrella are effectively in a zombie state.
>
> — [gregoryszorc.com/blog/2024/03/17/my-shifting-open-source-priorities/](https://gregoryszorc.com/blog/2024/03/17/my-shifting-open-source-priorities/)

</details>
