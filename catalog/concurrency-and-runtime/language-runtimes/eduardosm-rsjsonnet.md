# rsjsonnet (Jsonnet interpreter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust Jsonnet 0.22 interpreter with a go-jsonnet-like command line; a competitor's benchmark shows it 9-18x faster than go-jsonnet on real-world configurations.

| | |
|---|---|
| **Beats** | go-jsonnet v0.22.0-rc1, the reference Jsonnet implementation (C++ jsonnet v0.22.0-rc1 also measured) |
| **Claimed result** | GraalVM CI: 68.5 ms vs go-jsonnet 600.3 ms (about 8.8x, derived from page data); kube-prometheus manifests: 57.9 ms vs 1068.4 ms (about 18.5x, derived from page data); lazy array 10.7 vs 385.8 ms (fastest of all implementations); std.manifestJsonEx 1173.6 vs 1426.9 ms (about 1.2x, derived from page data) |
| **Workload** | Evaluating Jsonnet programs from the command line: two real-world configurations, C++ jsonnet's perf_tests and benchmarks, and go-jsonnet's builtin benchmarks |
| **Metric** | Mean wall-clock time per run (hyperfine) |
| **Hardware** | AMD Ryzen 9 9950X3D (16 cores, 32 threads) |
| **OS** | Linux (Nix) |
| **Measured** | 2026-04-02 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Any Rust 1.85+ target; prebuilt binaries for Linux and Windows |
| **Install** | cargo install --locked rsjsonnet |
| **Links** | [repository](https://github.com/eduardosm/rsjsonnet) · [documentation](https://docs.rs/rsjsonnet-lang) · [benchmark](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc) |

## Verdict

rsjsonnet makes no speed claim itself, but the April 2026 hyperfine comparison published by the competing jrsonnet project shows it faster than go-jsonnet on all 26 cases where both ran: 8.8x on the GraalVM CI configuration (68.5 vs 600.3 ms) and 18.5x on kube-prometheus (57.9 vs 1068.4 ms), with the smallest margin 1.09x on array comparison. It is usually 1.3-2.5x behind jrsonnet (26x on a string-concatenating fold) but wins the lazy-array case outright.

**Why tier B:** Measured by the author of a competing implementation (jrsonnet), independent of the rsjsonnet authors, with a Nix/hyperfine harness, the CPU and every version listed; rsjsonnet build flags are not stated.

## Use it when

- You want a drop-in, standard-conforming replacement for the jsonnet command that renders large configurations much faster
- You embed Jsonnet in Rust and prefer a library that tracks the official language version

## Skip it when

- Maximum speed matters more than staying close to the official implementation: jrsonnet was faster on most cases of the same run
- You need macOS prebuilt binaries (only Linux and Windows are published)

## How it is fast

Compiled Rust evaluator with lazily evaluated values and native standard-library functions, without go-jsonnet's garbage-collected interpreter overhead.

## What it costs

- Usually 1.3-2.5x slower than jrsonnet in the same run, more on string-building folds
- Fewer language extensions than jrsonnet, by design

## Problems with the evidence

- The only published comparison comes from the jrsonnet project, a competitor, using a March 2026 rsjsonnet commit
- rsjsonnet's own documentation makes no performance claim
- Single machine; comparison versions are v0.22.0-rc1 release candidates

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> A Rust implementation of the [Jsonnet language](https://jsonnet.org/). Currently, it targets Jsonnet version 0.22.
>
> — [github.com/eduardosm/rsjsonnet/blob/4bc45e043087f1a4b967fabe85940cb…](https://github.com/eduardosm/rsjsonnet/blob/4bc45e043087f1a4b967fabe85940cb8d8c89125/README.md)

> CPU: AMD Ryzen 9 9950X3D 16-Core Processor, 32 threads
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> * Go: Jsonnet commandline interpreter (Go implementation) v0.22.0-rc1
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> * Rust (alternative): rsjsonnet 2026-03-23 (27be31532180c611383ceb2b7f03193ab1253487)
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> === Graalvm CI
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust (alternative, rsjsonnet)`  | 68.5 ± 7.2  | 54.3  | 87.7  | 1.99 ± 0.22
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 600.3 ± 18.6  | 566.1  | 631.0  | 17.47 ± 0.82
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> === Kube-prometheus manifests
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust (alternative, rsjsonnet)`  | 57.9 ± 2.6  | 50.2  | 64.5  | 1.33 ± 0.08
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 1068.4 ± 16.5  | 1033.7  | 1090.4  | 24.52 ± 1.10
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> === Lazy array
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust (alternative, rsjsonnet)`  | 10.7 ± 0.8  | 9.6  | 14.7  | 1.00
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 385.8 ± 8.2  | 373.7  | 402.5  | 36.03 ± 2.72
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> === std.manifestJsonEx
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Rust (alternative, rsjsonnet)`  | 1173.6 ± 132.1  | 1020.2  | 2213.3  | 1.57 ± 0.26
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

> | `Go`  | 1426.9 ± 76.1  | 1206.5  | 2024.4  | 1.91 ± 0.25
>
> — [github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996…](https://github.com/CertainLach/jrsonnet/blob/593ddbc3c43c1e8ac3e0da056d4996a67de3d2ee/docs/benchmarks.adoc)

</details>
