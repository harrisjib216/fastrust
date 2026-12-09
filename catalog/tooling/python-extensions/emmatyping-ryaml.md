# ryaml (PyYAML CSafeLoader/CSafeDumper-compatible YAML on libyaml-safer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Drop-in YAML 1.1 loader and dumper meant to behave exactly like PyYAML's CSafeLoader/CSafeDumper; loads about 7x faster than CSafeLoader in its benchmark, while its dump benchmark only dumps strings.

| | |
|---|---|
| **Beats** | PyYAML with its LibYAML C bindings (CSafeLoader and CSafeDumper), which ryaml aims to match exactly |
| **Claimed result** | loads (3 files x 50 iterations): ryaml 0.237811054 s vs PyYAML CSafeLoader 1.65592993467 s (Slowdown: 6.96) and pure-Python PyYAML 18.539113506 s; dumps: 0.0432040046677 s vs CSafeDumper 0.168289597001 s (Slowdown: 3.90), but of raw strings |
| **Workload** | loads_all of three files (a small app config, a yaml-test-suite case and a 2.2 MB example file), each 50 times; dumps of the same files' raw text as a single string |
| **Metric** | total time for 50 iterations, averaged over the three files |
| **Hardware** | AMD Ryzen 9 9950X 16-core |
| **OS** | Linux 6.18 under WSL2 |
| **Toolchain** | Python 3.14.7; ryaml installed with pip install . (Rust version not stated) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Python 3.11+ wheels for Linux (manylinux, musllinux), Windows, macOS, Android, iOS and Pyodide, including free-threaded builds |
| **Install** | pip install ryaml |
| **Links** | [repository](https://github.com/emmatyping/ryaml) · [documentation](https://pypi.org/project/ryaml/) · [benchmark](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/loads.svg) |

## Verdict

Loading holds up: over three files (dominated by a 2.2 MB document) ryaml.loads_all took 0.2378 s for 50 iterations against 1.6559 s for PyYAML's CSafeLoader, 6.96x faster. The 3.90x dump result does not support the dumping claim, because the script dumps each file's raw text as one Python string (ryaml.dumps(d) with d = path.read_text()), not parsed YAML data.

**Why tier A:** First-party, but the runnable script, pinned benchmark requirements and input files are committed, and the chart states the CPU, OS kernel and Python version; the Rust toolchain is not stated.

## Use it when

- You load lots of YAML with PyYAML's safe loader and want the same results faster
- You want a memory-safe replacement for LibYAML bindings

## Skip it when

- You need round-trip or YAML 1.2 behaviour (ruamel.yaml)
- Dump speed is what matters: the benchmark does not measure dumping real data structures

## How it is fast

Parsing and Python object construction both happen in Rust on libyaml-safer (a Rust port of LibYAML), so the per-event callbacks into PyYAML's Python constructor layer disappear.

## What it costs

- Behaviour differs from CSafeDumper in a few error cases (TypeError instead of silently dropping non-nodes), as documented in the README

## Problems with the evidence

- The dumps benchmark serializes each input file's text as one string scalar, so its ratios say little about dumping dicts and lists
- Average over three files dominated by one 2.2 MB document; single machine under WSL2

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> ryaml is faster than PyYAML's `CSafeLoader` and `CSafeDumper` on all the files in our
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/README.md)

> Parser: ryaml; Execution Time (seconds, lower=better): 0.237811054
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/loads.svg)

> Parser: PyYAML (CSafeLoader); Execution Time (seconds, lower=better): 1.65592993467; parser: PyYAML (CSafeLoader); Execution Time (s): 1.6559; Slowdown: 6.96
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/loads.svg)

> Parser: PyYAML; Execution Time (seconds, lower=better): 18.539113506
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/loads.svg)

> Python: 3.14.7 (Linux 6.18.58.1-microsoft-standard-WSL2) | CPU: AMD Ryzen 9 9950X 16-Core Processor
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/loads.svg)

> Parser: ryaml; Execution Time (seconds, lower=better): 0.0432040046677
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/dumps.svg)

> Parser: PyYAML (CSafeDumper); Execution Time (seconds, lower=better): 0.168289597001; parser: PyYAML (CSafeDumper); Execution Time (s): 0.1683; Slowdown: 3.90
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/dumps.svg)

> data = path.read_text(encoding="utf-8")
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/run.py)

> "ryaml": lambda d=data: ryaml.dumps(d),
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/run.py)

> N = 50
>
> — [github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff4…](https://github.com/emmatyping/ryaml/blob/7de4c7ece46da2c9259801e28291d7eff41ec5c8/benchmark/run.py)

</details>
