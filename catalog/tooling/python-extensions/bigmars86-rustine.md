# Rustine (Rust rewrite of Python Gelatin)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust with PyO3 bindings (abi3)` · `MIT OR Apache-2.0` · 🟢 active

> Drop-in Rust reimplementation of Python Gelatin's Gel grammar engine, 30-37x faster than Gelatin on 20-25 MB inputs and running on Python 3.12+ where Gelatin cannot.

| | |
|---|---|
| **Beats** | Python Gelatin 2.3 (the SimpleParse-based Gel grammar engine) on CPython 3.11 |
| **Claimed result** | 30–37× faster than Python Gelatin on large inputs, 5.5–8.4× less memory; IOS XR config 20.6 MB: 1.05 s vs 34.2 s; Scale 25.0 MB: 1.49 s vs 55.0 s; 19–23× fewer instructions; about 8× faster per conversion on small inputs |
| **Workload** | Converting text to JSON with a Gel grammar, one conversion per process including startup and grammar compilation: a pseudonymized 20.6 MB IOS XR running-config (45 KB grammar) and a synthetic 25 MB input (86 KB grammar); median of 5 runs. Small fixtures measured per conversion with startup removed. |
| **Metric** | wall time, instruction count, peak RSS |
| **Hardware** | Intel Core i7-13850HX, limited to 4 CPUs |
| **OS** | Debian 13 in Docker Desktop (WSL 2); Windows 11 for the OS table |
| **Toolchain** | Rust 1.99.1, release build with jemalloc (as in the Linux wheels); CPython 3.11 for both engines |
| **Measured** | 2026 |
| **Last commit** | 2026-11-13 |
| **Platforms** | Python 3.11+ abi3 wheels for Linux (glibc and musl) and Windows; Rust crate and CLI |
| **Install** | pip install rustine (or cargo add rustine) |
| **Links** | [repository](https://github.com/bigmars86/rustine) · [documentation](https://rustine.readthedocs.io/en/latest/) · [benchmark](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md) |

## Verdict

On a real 20.6 MB IOS XR config and a synthetic 25 MB input, both converted to JSON in a fresh process, Rustine took 1.05 s and 1.49 s against Gelatin's 34.2 s and 55.0 s, with 19-23x fewer instructions counted under Valgrind and 5.5-8.4x less peak memory. The gap is large enough to survive the 14% session-to-session noise the page reports.

**Why tier A:** Public harness (benches/compare.py) with reproduce commands, the CPU, OS, Rust version and allocator stated, and CPU-independent instruction counts; first-party.

## Use it when

- You run Gelatin grammars over large device configs or logs
- You need Gel grammars on Python 3.12 or newer, which Gelatin's SimpleParse dependency does not support

## Skip it when

- Your inputs are tiny and process startup dominates (the gap narrows to about 8x per conversion)

## How it is fast

The grammar is compiled once into Rust regex matchers and the text is matched and turned into an output tree natively, instead of through SimpleParse and Python objects; Gelatin also executes fewer instructions per second, so wall time falls further than the instruction count.

## What it costs

- Native wheels instead of a pure-Python package
- Peak memory on large inputs is still in the hundreds of MB (342 MB for the 20.6 MB config)

## Problems with the evidence

- First-party measurements on one PC; times varied up to 14% between sessions
- Gelatin's output tree for the IOS XR input has 24 more nodes than Rustine's, attributed to a Gelatin bug

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> - **30–37× faster** than Python Gelatin on large inputs, **5.5–8.4× less memory**
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/README.md)

> | IOS XR config, 20.6 MB           | Rustine (Rust)       |       14.0 G |      342 MB |   1.08 s |  1.05 s |
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> |                                  | Python Gelatin       |        279 G |    1 907 MB |   34.2 s |  34.2 s |
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> | Scale, 25.0 MB                   | Rustine (Rust)       |       15.6 G |      364 MB |   1.50 s |  1.49 s |
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> |                                  | Python Gelatin       |        352 G |    3 072 MB |   54.9 s |  55.0 s |
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> - **Large inputs:** Rustine needs 19–23× fewer instructions than Gelatin,   is 30–37× faster and uses 5.5–8.4× less memory.
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> - **Small inputs:** about 8× fewer instructions and 8× faster per   conversion.
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> **Reference PC**: Intel Core i7-13850HX. Linux: Docker Desktop (WSL 2), Debian 13, 4 CPUs (`--cpuset-cpus=4-7`).
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> Rust 1.99.1, CPython 3.10 to 3.15
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> Between sessions, the times of the same build differed by up to 14 %
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

> Gelatin's tree has 24 more nodes   (from a bug in its `_splitpath()`), so both process the whole file.
>
> — [github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc1134…](https://github.com/bigmars86/rustine/blob/e14d3d26a6e0198042cfeb64084dc11343d3300a/BENCHMARKS.md)

</details>
