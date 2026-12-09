# jrsonnet (Jsonnet interpreter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust Jsonnet interpreter that renders real-world configurations 17-25x faster than go-jsonnet in its author's hyperfine runs and beats it on every listed benchmark.

| | |
|---|---|
| **Beats** | go-jsonnet v0.22.0-rc1 (the reference Jsonnet implementation) and C++ jsonnet v0.22.0-rc1; sjsonnet 0.6.2 and rsjsonnet also measured |
| **Claimed result** | GraalVM CI: 34.4 ms vs Go 600.3 ms (17.47x); kube-prometheus manifests: 43.6 ms vs Go 1068.4 ms (24.52x), sjsonnet native 204.6 ms; std.manifestJsonEx 748.5 vs 1426.9 ms (1.91x); foldl string concat 3.7 vs 4076.3 ms; but inheritance recursion 160.1 ms vs 46.7 ms for sjsonnet native (3.43x slower) |
| **Workload** | Evaluating Jsonnet programs from the command line: two real-world configurations, C++ jsonnet's perf_tests and benchmarks, and go-jsonnet's builtin benchmarks |
| **Metric** | Mean wall-clock time per run (hyperfine) |
| **Hardware** | AMD Ryzen 9 9950X3D (16 cores, 32 threads) |
| **OS** | Linux (Nix) |
| **Toolchain** | stable Rust via rust-toolchain.toml; release profile with opt-level 3, lto = "fat", codegen-units = 1, panic = "abort" |
| **Measured** | 2026-04-02 |
| **Last commit** | 2026-10-23 |
| **Platforms** | Linux, macOS and Windows (release builds for each); library crates for embedding |
| **Install** | cargo install jrsonnet, or a release binary |
| **Links** | [repository](https://github.com/CertainLach/jrsonnet) · [documentation](https://docs.rs/jrsonnet-evaluator) · [benchmark](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc) |

## Verdict

In the April 2026 hyperfine run jrsonnet is faster than go-jsonnet on every one of the 27 cases, by 17.5x and 24.5x on the two real-world workloads (GraalVM CI config, kube-prometheus manifests: 34.4 vs 600.3 ms and 43.6 vs 1068.4 ms) and by 1.9x at the low end (std.manifestJsonEx), and C++ jsonnet was slower than jrsonnet wherever it was measured and was left out of the real-world cases as too slow. The README's 'better than all existing implementations' is slightly overstated: sjsonnet's native build wins four microbenchmarks (for example inheritance recursion, 46.7 vs 160.1 ms) and rsjsonnet one.

**Why tier A:** Nix-driven hyperfine harness in the repository (warm-up and minimum run counts stated), fat-LTO release profile in Cargo.toml, CPU and every compared version listed; run by the jrsonnet author.

## Use it when

- Generating large Kubernetes or CI configurations with Jsonnet where go-jsonnet takes seconds
- Embedding a Jsonnet evaluator in a Rust program

## Skip it when

- You rely on go-jsonnet-specific behaviour or its Go API
- You depend on exact error messages or formatting of the reference implementation in tests

## How it is fast

A Rust tree-walking evaluator with lazily evaluated, cached object fields and array elements, interned strings, and native implementations of many standard-library functions, built with fat LTO; the largest gaps against go-jsonnet are on string building and folds, where the reference implementation is quadratic or allocation-heavy.

## What it costs

- Pre-1.0 releases
- Extensions beyond the standard can make configurations non-portable if used

## Problems with the evidence

- Author-run on one machine; the comparison versions are release candidates (v0.22.0-rc1) and a jrsonnet pre-release
- sjsonnet's native build is faster on four of the microbenchmarks and rsjsonnet on one
- jrsonnet is still versioned 0.5.0-pre and adds some syntax extensions beyond the Jsonnet specification

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> This implementation shows performance better than all existing implementations.
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/README.adoc)

> CPU: AMD Ryzen 9 9950X3D 16-Core Processor, 32 threads
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> * Go: Jsonnet commandline interpreter (Go implementation) v0.22.0-rc1
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> * C++: Jsonnet commandline interpreter v0.22.0-rc1
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> * Scala (native/GraalVM): Sjsonnet 0.6.2
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> * Rust: jrsonnet 0.5.0-pre97
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> === Graalvm CI
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust`  | 34.4 ± 1.2  | 31.8  | 37.3  | 1.00
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 600.3 ± 18.6  | 566.1  | 631.0  | 17.47 ± 0.82
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> === Kube-prometheus manifests
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust`  | 43.6 ± 1.8  | 38.5  | 46.9  | 1.00
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 1068.4 ± 16.5  | 1033.7  | 1090.4  | 24.52 ± 1.10
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Scala (native)`  | 204.6 ± 2.3  | 201.8  | 209.1  | 4.70 ± 0.20
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust`  | 748.5 ± 89.4  | 618.9  | 1457.9  | 1.00
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 1426.9 ± 76.1  | 1206.5  | 2024.4  | 1.91 ± 0.25
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust`  | 3.7 ± 0.3  | 3.4  | 5.0  | 1.00
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 4076.3 ± 32.7  | 4016.9  | 4129.6  | 1096.62 ± 85.35
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust`  | 160.1 ± 2.0  | 155.9  | 163.7  | 3.43 ± 0.10
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Scala (native)`  | 46.7 ± 1.2  | 44.3  | 50.2  | 1.00
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> hyperfine -N -w4 -m20
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/nix/benchmarks.nix)

> lto = "fat"
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/Cargo.toml)

</details>
