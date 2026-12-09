# rust_search (parallel file search library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A file-search library built on the ignore crate's parallel walker; 17x faster than glob in its README, but only 1.09x faster than fd.

| | |
|---|---|
| **Beats** | The glob crate (and fd as a command-line reference) |
| **Claimed result** | 300K-file directory: 1.317 s vs 22.728 s for glob (17.25 times faster). 45K-file directory: 680.5 ms vs 738.7 ms for fd -e .js (1.09 times faster). |
| **Workload** | Search a directory tree for files by extension: 300K files against glob, 45K files against fd. |
| **Metric** | wall-clock time (hyperfine mean) |
| **Hardware** | MacBook Air M2, 16 GB |
| **OS** | macOS |
| **Measured** | 2022-11 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any platform with std (built on the ignore crate's walker) |
| **Install** | cargo add rust_search |
| **Links** | [repository](https://github.com/parthjadhav/rust_search) · [documentation](https://docs.rs/rust_search) · [benchmark](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md) |

## Verdict

The 17.25x over glob is real in the author's run but compares a multi-threaded walker built on the ignore crate with glob's single-threaded pattern expansion, so it mostly measures parallelism; against fd, which walks the same way, the gap is 1.09x. The numbers are from November 2022 and the benchmark scripts live in a Google Drive folder, not the repository.

**Why tier C:** First-party hyperfine tables with the machine stated, but the benchmark files are in an external Drive folder, no toolchain is given, and the numbers predate the current 2.x code by four years.

## Use it when

- A program needs to find files by name, extension or depth across a large tree and glob or a hand-written walkdir loop is too slow

## Skip it when

- You already use walkdir or ignore directly and can parallelise the walk yourself
- Small trees, where thread start-up costs more than the walk

## How it is fast

It walks directories with the ignore crate's multi-threaded walker and filters names as it goes, so all cores share the directory reads; glob expands a pattern on one thread.

## What it costs

- Spawns worker threads for every search
- Results come back in nondeterministic order unless sorted

## Problems with the evidence

- Benchmarks are from 2022 (crate 2.x on crates.io was last published in December 2022); the repository has moved on since
- The glob comparison sets a parallel walker against a single-threaded one
- The fd comparison uses a different, smaller tree, and the 1.09x gap is close to run-to-run noise
- Benchmark scripts are in a Google Drive folder, not in the repository

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> The benchmark is done on a `MacBook` Air M2, 16 GB Unified memory.
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md)

> The benchmark was done on a directories containing 300K files.
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md)

> | `rust_search` | 1.317 ± 0.002 | 1.314 | 1.320 | 1.00 |
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md)

> | `glob` | 22.728 ± 0.023 | 22.690 | 22.746 | 17.25 ± 0.03 |
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md)

> The benchmark was done on a directories containing 45K files.
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md)

> | `rust_search` | 680.5 ± 2.1 | 678.3 | 683.6 | 1.00 |
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md)

> | `fd -e .js` | 738.7 ± 10.2 | 720.8 | 746.7 | 1.09 ± 0.02 |
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/README.md)

> ignore = "0.4"
>
> — [github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc…](https://github.com/parthjadhav/rust_search/blob/66626d017bf371c4d1d2f5088bc2d94fed8e9486/Cargo.toml)

</details>
