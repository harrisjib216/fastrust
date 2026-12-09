# cmakefmt (CMake formatter, cmake-format rewritten in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Drop-in cmake-format replacement in Rust: about 100x faster by geometric mean, 15x on the largest repository, thousands of times on files cmake-format chokes on.

| | |
|---|---|
| **Beats** | cmake-format 0.6.13 (Python, from cmakelang), the standard CMake formatter |
| **Claimed result** | Geometric mean: 104× per file, 95× whole-repository serial, 150× parallel (README: 100× faster). Whole repositories, cmakefmt parallel vs cmake-format: googletest 10ms vs 321ms (31.1×), grpc 44ms vs 86,855ms (1,968.6×), opencv 35ms vs 100,711ms (2,853.0×), llvm 102ms vs 4,811ms (47.2×), cmake 265ms (636ms serial) vs 3,908ms (14.7×). Aggregate 408× (264 s vs 0.65 s). cmake repository serial speedup about 6.1x (derived from page data) |
| **Workload** | Per file: 11 real-world CMakeLists.txt files from a 2-line stub to the 55,000-line gRPC root, one process per file, formatted to stdout. Whole repository: --check over every CMake file of 14 open-source projects (4 to 11,264 files), cmake-format fed the same file list through xargs |
| **Metric** | wall time (hyperfine mean; 50 runs per file, 10 per repository); geometric-mean speedup |
| **Hardware** | aarch64 Apple machine, 10 logical CPUs |
| **OS** | macOS 26.3.1 |
| **Toolchain** | rustc 1.94.1, hyperfine 1.20.0, cmake-format 0.6.13 |
| **Last commit** | 2026-11-13 |
| **Platforms** | macOS, Linux and Windows; also a WASM build |
| **Install** | brew install cmakefmt/cmakefmt/cmakefmt, pip install cmakefmt, or cargo install cmakefmt-rust |
| **Links** | [repository](https://github.com/cmakefmt/cmakefmt) · [documentation](https://cmakefmt.dev/) · [benchmark](https://cmakefmt.dev/performance/) |

## Verdict

The README's 100x is the geometric mean of the project's own hyperfine runs and the performance page backs it: 104x per file, 95x serial and 150x parallel over 14 whole repositories, with every repository faster. The spread is wide: the 1,968.6x on gRPC and 2,853.0x on OpenCV are cmake-format's pathological cases (86,855 ms and 100,711 ms), while on the CMake repository itself, the largest at 11,264 files, cmakefmt is 14.7x faster in parallel and about 6x serial (derived from page data). Per-file numbers are dominated by about 10 ms of process startup.

**Why tier A:** First-party, but the page states the OS, architecture, CPU count, rustc, hyperfine and cmake-format versions, gives the exact hyperfine commands with warm-up and run counts, and pins the fixture corpus by commit SHA in the repository. The CPU model and the cmakefmt version for the headline table are not named.

## Use it when

- You run cmake-format in pre-commit hooks, editor format-on-save or CI over a whole repository
- Your project has large generated or vendor CMake files that cmake-format takes seconds or minutes on

## Skip it when

- You depend on cmake-format output byte-for-byte; check the migration guide's compatibility notes first
- You format a handful of small files occasionally; both tools finish well under a second

## How it is fast

A native binary with a hand-written recursive-descent parser and the built-in command spec embedded as a MessagePack blob, so startup is about 10 ms and formatting a file is sub-millisecond to a few milliseconds. Whole-repository runs discover files itself and format them in parallel. cmake-format is Python and has very slow paths on some large files (84 s on gRPC's root CMakeLists.txt).

## What it costs

- A reimplementation: formatting rules and config follow cmake-format but are not guaranteed identical

## Problems with the evidence

- One machine (macOS on Apple silicon); CPU model not named
- The 1,968x and 2,853x rows reflect cmake-format pathologies, as the page says
- Per-file timings are mostly process startup on both sides

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> 104× geometric-mean speedup on per-file benchmarks
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> 95× geometric-mean speedup on whole-repository benchmarks (serial)
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> 150× geometric-mean speedup over cmake-format on whole-repository benchmarks (parallel)
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> macOS 26.3.1 aarch64-apple-darwin 10 logical CPUs rustc 1.94.1 hyperfine 1.20.0 cmake-format 0.6.13
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> hyperfine --warmup 3 --runs 10
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> googletest 4 10ms 10ms 321ms 31.1×
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> grpc 46 44ms 53ms 86,855ms 1,968.6×
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> opencv 282 35ms 101ms 100,711ms 2,853.0×
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> llvm 2,621 102ms 117ms 4,811ms 47.2×
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> cmake 11,264 265ms 636ms 3,908ms 14.7×
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> Aggregate speedup across the full corpus: 408× (264 s of cmake-format collapses to 0.65 s of cmakefmt --parallel ).
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> these reflect pathological behaviour in cmake-format on those specific files rather than cherry-picking
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> The per-file numbers above are dominated by process startup (~10ms)
>
> — [cmakefmt.dev/performance/](https://cmakefmt.dev/performance/)

> **100× faster.** Geometric-mean speedup over `cmake-format` across a corpus   of 14 large open-source repositories
>
> — [github.com/cmakefmt/cmakefmt/blob/b69666b9e92e8712348cefe55f0a40fb4…](https://github.com/cmakefmt/cmakefmt/blob/b69666b9e92e8712348cefe55f0a40fb4dbe418b/README.md)

</details>
