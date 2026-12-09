# Lucet (Fastly's ahead-of-time WebAssembly compiler and runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0 WITH LLVM-exception` · 🔴 abandoned

> Fastly's AOT WebAssembly runtime claimed under 50 µs instantiation versus about 5 ms for V8; it is end-of-life and its tricks now live in Wasmtime.

| | |
|---|---|
| **Beats** | Chromium's V8 instantiating JavaScript or WebAssembly (Fastly's comparison); today, Wasmtime with its pooling allocator |
| **Claimed result** | "lucet can instantiate webassembly modules in under 50 microseconds, with just a few kilobytes of memory overhead. by comparison, chromium's v8 engine takes about 5 milliseconds, and tens of megabytes of memory overhead", about 100x (derived from page data) |
| **Workload** | Instantiating a WebAssembly module per HTTP request at the edge (tens of thousands of instances in one process) |
| **Metric** | latency (instantiation time) and memory overhead |
| **Toolchain** | Cranelift-based AOT compiler (2019) |
| **Measured** | 2019-03 |
| **Last commit** | 2022-03-23 |
| **Platforms** | x86_64 Linux (macOS support was experimental) |
| **Install** | None recommended: the README tells users to move to Wasmtime |
| **Links** | [repository](https://github.com/bytecodealliance/lucet) · [benchmark](https://www.fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler-runtime) |

## Verdict

Fastly's 2019 launch post said Lucet instantiates modules in under 50 microseconds against about 5 milliseconds for V8, but gave no benchmark, and Lucet has since reached end-of-life. Its team moved to Wasmtime in mid-2020 and added Lucet's distinguishing features (ahead-of-time compilation, a pooling userfaultfd-based allocator) there, so the default runtime now covers what Lucet was faster at.

**Why tier D:** Round numbers in a launch announcement, with no benchmark code, workload, hardware or V8 configuration; the project is archived.

## Use it when

- Studying the design history of per-request WebAssembly instantiation; for new work use Wasmtime

## Skip it when

- Any new deployment: Lucet is end-of-life and unmaintained

## How it is fast

Modules were compiled ahead of time to native shared objects with Cranelift, so instantiation only mapped precompiled code and set up a small, pre-reserved linear memory region rather than parsing and JIT-compiling; the runtime itself stayed small. Wasmtime later added the same AOT and pooling-allocator approach.

## What it costs

- Ahead-of-time compilation only: modules had to be compiled to native code before deployment

## Problems with the evidence

- The 50 µs vs 5 ms comparison is from an announcement, not a published benchmark
- V8 instantiating a JavaScript or WebAssembly program in a browser engine is not a like-for-like comparison with an embedded AOT runtime

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Lucet can instantiate WebAssembly modules in under 50 microseconds, with just a few kilobytes of memory overhead. By comparison, Chromium's V8 engine takes about 5 milliseconds, and tens of megabytes of memory overhead, to instantiate JavaScript or WebAssembly programs
>
> — [fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler…](https://www.fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler-runtime)

> Lucet is designed for ahead-of-time (AOT) compilation of WebAssembly to native code
>
> — [fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler…](https://www.fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler-runtime)

> March 28, 2019
>
> — [fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler…](https://www.fastly.com/blog/announcing-lucet-fastly-native-webassembly-compiler-runtime)

> Lucet has reached end-of-life, and maintence has ceased. All Lucet users should transition to [Wasmtime][wasmtime].
>
> — [github.com/bytecodealliance/lucet/blob/d0b358c5b4177f6d7382ef4e88e6…](https://github.com/bytecodealliance/lucet/blob/d0b358c5b4177f6d7382ef4e88e688bca19b4b8d/README.md)

> In mid-2020, the Lucet team switched focus to working on the [Wasmtime][wasmtime] engine. We have added all of the features to Wasmtime which previously only Lucet had, such as ahead-of-time (AOT) compilation and a pooling userfaultfd-based memory allocator.
>
> — [github.com/bytecodealliance/lucet/blob/d0b358c5b4177f6d7382ef4e88e6…](https://github.com/bytecodealliance/lucet/blob/d0b358c5b4177f6d7382ef4e88e688bca19b4b8d/README.md)

</details>
