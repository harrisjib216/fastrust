# lemmeknow (identify strings and file contents)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust replacement for pywhat that identifies what a string or file contains, about 33x faster on an 8.7 MB file and 3x on a single string.

| | |
|---|---|
| **Beats** | pywhat (Python), which it reimplements with the same regex database |
| **Claimed result** | 8.7 MB file (floss.exe): 33.13 ± 9.74 times faster than pywhat; single string: 3.29 ± 0.77 times faster (README: "around 33x" and "3x"). |
| **Workload** | Identifying patterns (addresses, keys, hashes, URLs and so on) in an 8.7 MB binary and in one short string |
| **Metric** | wall-clock time (hyperfine), ratio only |
| **OS** | Windows (.exe binaries) |
| **Measured** | 2022-03 |
| **Last commit** | 2024-02-01 |
| **Platforms** | Linux, macOS, Windows and WebAssembly |
| **Install** | cargo install lemmeknow (or cargo add lemmeknow for the library) |
| **Links** | [repository](https://github.com/swanandx/lemmeknow) · [documentation](https://docs.rs/lemmeknow) · [benchmark](https://github.com/swanandx/lemmeknow/blob/1ed4a6b75540bae403d834857a0ddc371f1ac2f9/README.md) |

## Verdict

Contributor-run hyperfine comparisons report lemmeknow 33.13 ± 9.74 times faster than pywhat on an 8.7 MB file and 3.29 ± 0.77 times faster on one string; the single-string gap is mostly Python start-up and the file gap is compiled Rust regexes against Python's re. Only the ratios are published (the timings are in images), on an unstated Windows machine, and both projects have been idle since early 2024 or earlier.

**Why tier C:** First-party hyperfine summary ratios in the README; absolute times only in whisker-plot images, no hardware or versions stated.

## Use it when

- CTF or triage pipelines that run pywhat-style identification over large files or many inputs
- Embedding the identifier in a Rust tool or in WebAssembly

## Skip it when

- You depend on pywhat's Python API or its exact filtering options

## How it is fast

pywhat's regex database is embedded at build time and compiled once into regex-crate automata, which are matched natively (spread across patterns with rayon for longer inputs) instead of looped over in CPython.

## What it costs

- The pattern database is a snapshot embedded at build time; new patterns need a new release

## Problems with the evidence

- Ratios only; absolute times are in images and the machine and versions are not stated
- Single-string ratio is dominated by Python interpreter start-up
- Both lemmeknow and pywhat have been idle for years

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> lemmeknow is around **33x faster** than pywhat for a file of 8.7MB, and it is **3x faster** for a single string!
>
> — [github.com/swanandx/lemmeknow/blob/1ed4a6b75540bae403d834857a0ddc37…](https://github.com/swanandx/lemmeknow/blob/1ed4a6b75540bae403d834857a0ddc371f1ac2f9/README.md)

> | *Summary*: `lemmeknow.exe floss.exe` ran **33.13 ± 9.74** times faster than `pywhat floss.exe` | *Summary*: `lemmeknow.exe 3FZ..Zc5` ran **3.29 ± 0.77** times faster than `pywhat 3FZ..Zc5` |
>
> — [github.com/swanandx/lemmeknow/blob/1ed4a6b75540bae403d834857a0ddc37…](https://github.com/swanandx/lemmeknow/blob/1ed4a6b75540bae403d834857a0ddc371f1ac2f9/README.md)

</details>
