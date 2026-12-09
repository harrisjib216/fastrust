# aWsm (LLVM-based ahead-of-time WebAssembly compiler and runtime, formerly Silverfish)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `BSD-3-Clause` · 🟡 stale

> LLVM-based AOT Wasm compiler that averaged 13.4% over native C on PolyBench/C x86-64 in May 2020, against 28-150% for WAVM, Node.js, Lucet and Wasmer; Wasmtime was not compared.

| | |
|---|---|
| **Beats** | Native C (the README's reference point), with Wasmer, WAVM, Node.js + Emscripten and Lucet as of May 2020; Wasmtime, today's default, is not in the comparison |
| **Claimed result** | Average slowdown over native C on PolyBench/C, x86-64: aWsm 13.4%, WAVM 28.1%, Node.js + Emscripten 84.0%, Lucet 92.8%, Wasmer 149.8%; aarch64 (aWsm only) 6.7%; Cortex-M7 40.2% and Cortex-M4 24.9%. Taking 1.134x native against 2.498x, 1.928x, 1.84x and 1.281x, aWsm-compiled code ran about 2.2x faster than Wasmer, 1.7x faster than Lucet, 1.6x faster than Node.js and 1.13x faster than WAVM on average (derived from page data; ratios of averaged slowdowns, not per-benchmark ratios). |
| **Workload** | PolyBench/C numerical kernels compiled to WebAssembly and run under each runtime, compared with the same C compiled natively |
| **Metric** | average slowdown over native C (%), with standard deviation |
| **Toolchain** | LLVM-based AOT compilation (the README does not say which LLVM or which Wasmer, WAVM, Node.js or Lucet versions were measured) |
| **Measured** | 2020-05 |
| **Last commit** | 2026-07-13 |
| **Platforms** | Compiler runs on Linux (Debian install script) and macOS; generated code targets x86-64, x86, aarch64 and Arm Cortex-M (thumb) |
| **Install** | Build from source: ./install_deb.sh (installs LLVM 13 and WASI SDK 12), then cargo build --release; not published on crates.io |
| **Links** | [repository](https://github.com/gwsystems/aWsm) · [documentation](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/doc/design.md) · [benchmark](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md) |

## Verdict

The README's PolyBench/C table puts aWsm's average slowdown over native C on x86-64 at 13.4%, against 28.1% for WAVM, 84.0% for Node.js + Emscripten, 92.8% for Lucet and 149.8% for Wasmer. The numbers are from May 2020 against runtime versions that are six years old, Wasmtime (the default) was not measured, only averages of a kernel suite are given, and the README's own summary of 'within 10% of native' on microprocessors does not match its 13.4% x86-64 average.

**Why tier C:** First-party research numbers; the benchmark programs are public in code_benches/, but the README gives no CPU, OS, compiler flags or runtime versions, and the per-benchmark data is only in the group's papers.

## Use it when

- You are researching or prototyping Wasm sandboxing on embedded or edge systems and want LLVM-optimised AOT code you can link as ordinary .o files
- You need Wasm on Arm Cortex-M microcontrollers, where the README reports 25-40% overhead instead of an interpreter's

## Skip it when

- You need a maintained, spec-complete production runtime: use Wasmtime (or Wasmer), which have been rewritten and optimised many times since these 2020 numbers
- You need WASI preview 2, components or modern proposals; aWsm's toolchain is pinned to WASI SDK 12 and LLVM 13

## How it is fast

It translates Wasm to LLVM IR and lets LLVM's full optimisation pipeline and backends generate native code ahead of time, producing plain ELF objects; bounds checking is pluggable, so the cheapest sandboxing mechanism for each platform can be chosen.

## What it costs

- Ahead-of-time only: no JIT, so modules must be compiled before deployment
- Building requires a specific LLVM (13) and WASI SDK (12) installation

## Problems with the evidence

- Measured in May 2020 against Wasmer, WAVM, Node.js and Lucet of that time; Lucet is end-of-life and Wasmer has changed backends since
- Wasmtime, the default runtime, is not in the table
- Only suite averages are published in the README; an average of slowdown percentages hides that the standard deviations (34.65 for aWsm, 194.09 for Wasmer) are larger than the means
- The README prose says 'within 10% of native' on microprocessors while its x86-64 table shows a 13.4% average
- No hardware, OS or runtime versions are stated in the README

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> PolyBench/C benchmarks for **x86-64** (slowdown over native C):
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md)

> | | Wasmer | WAVM | Node.js + Emscripten | Lucet | aWsm | | --- | --- | --- | --- | --- | --- | | Avg. Slowdown | 149.8% | 28.1% | 84.0% | 92.8% | 13.4% | | Stdev. in Slowdown | 194.09 | 53.09 | 107.84 | 117.25 | 34.65 |
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md)

> | Avg. Slowdown | 6.7% |
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md)

> | Cortex-M7 Avg. slowdown | 40.2% | | Cortex-M4 Avg. slowdown | 24.9% |
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md)

> *Note: these numbers are from May 2020.*
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md)

> performance on the  microprocessors is within 10% of native, and within 40% on the microcontrollers on Polybench benchmarks.
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md)

> aWsm is an ahead-of-time compiler that leverages the LLVM compiler to optimize code, and target different architectural backends.
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/README.md)

> LLVM_VERSION=13 WASI_SDK_VERSION=12
>
> — [github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d517…](https://github.com/gwsystems/aWsm/blob/a713ffe89c3039919ad7fa189954cfb1d5177e3f/install_deb.sh)

</details>
