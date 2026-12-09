# Rustfy (decorator that compiles typed numeric Python functions to Rust extensions)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Python package generating Rust (PyO3) extensions at first call` · `MIT` · 🟢 active

> A decorator that turns typed numeric Python loops into cached Rust extensions, 20-136x faster than plain CPython on its examples; not compared with Numba.

| | |
|---|---|
| **Beats** | The same functions run as plain CPython 3.14.3 |
| **Claimed result** | Trailing mean 1,000,000 closes 3,882.301 ms vs 118.993 ms (32.63×); Levenshtein 1,600 code points 491.775 vs 3.612 ms (136.14×); oscillator 12,000 trajectories 119.854 vs 5.433 ms (22.06×); first build 13.652 s |
| **Workload** | Trailing moving average, Levenshtein distance and a damped-oscillator simulation written as typed Python loops |
| **Metric** | median of five warm calls per backend |
| **Hardware** | AMD Ryzen 7 5700X |
| **OS** | Windows 11 Pro build 26200 |
| **Toolchain** | CPython 3.14.3 x64; Cargo and rustc 1.100.1 |
| **Last commit** | 2026-12-02 |
| **Platforms** | CPython 3.10-3.14 (GIL builds); needs Cargo and a native linker installed |
| **Install** | pip install rustfy |
| **Links** | [repository](https://github.com/erickcassoli/rustfy) · [documentation](https://pypi.org/project/rustfy/) · [benchmark](https://github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a5172bd82fdca/README.md#benchmarks) |

## Verdict

Against the same undecorated functions on CPython, the published speedups hold up. Both sides run the same algorithm on identical inputs, results are checked for matches, Rust times include PyO3 conversion, and build cost is reported separately. Examples: trailing mean on 1,000,000 closes 3,882.301 ms vs 118.993 ms (32.63×), Levenshtein on 1,600 code points 491.775 vs 3.612 ms (136.14×), and the oscillator simulation 22.06×. That is the expected gain of any compiler over interpreted loops. Numba, Cython and mypyc, the usual ways to speed up such code, were not compared. The first call pays a Cargo build: 13.652 s on a fresh target directory, then about 1 s.

**Why tier A:** Public benchmark scripts and CLI, stated CPU (AMD Ryzen 7 5700X), OS, CPython 3.14.3 and rustc 1.100.1, median of five warm calls; first-party.

## Use it when

- You have typed numeric loops and a Rust toolchain, and cannot use Numba or Cython

## Skip it when

- Numba or NumPy vectorization already covers the code (not compared)
- You cannot install Cargo where the code runs

## How it is fast

Translates the decorated function's typed source to Rust, builds it with Cargo once, and reuses the compiled module across processes.

## What it costs

- Requires a Rust toolchain at runtime

## Problems with the evidence

- Baseline is interpreted CPython
- First call builds a Cargo project (about 14 s cold)

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | 100-period trailing mean | 1,000,000 closes | 3,882.301 | 118.993 | **32.63×** | 3/3 |
>
> — [github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a517…](https://github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a5172bd82fdca/README.md)

> | Levenshtein | 1,600 code points per string | 491.775 | 3.612 | **136.14×** | 3/3 |
>
> — [github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a517…](https://github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a5172bd82fdca/README.md)

> | Damped oscillator simulation | 12,000 trajectories | 119.854 | 5.433 | **22.06×** | 3/3 |
>
> — [github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a517…](https://github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a5172bd82fdca/README.md)

> Windows 11 Pro build 26200, AMD Ryzen 7 5700X, CPython 3.14.3 x64, Cargo and rustc 1.100.1. The table reports the median of five warm calls per backend on identical inputs. Rust timings include PyO3 argument and result conversion.
>
> — [github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a517…](https://github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a5172bd82fdca/README.md)

> Initial extension builds took 13.652 s, 1.029 s, and 0.997 s in the order shown.
>
> — [github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a517…](https://github.com/erickcassoli/rustfy/blob/583ce7589c8d41fc4748f8f82e4a5172bd82fdca/README.md)

</details>
