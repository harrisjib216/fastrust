# Wasmer (Cranelift, Singlepass and LLVM backends)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Wasm runtime with three backends: ties Wasmtime when both use Cranelift, while Singlepass compiles 10x faster but runs 2.3x to 3.6x slower.

| | |
|---|---|
| **Beats** | Wasmtime with its default Cranelift compiler (46.0.0 in the libsodium run; 47.0.0, built without parallel compilation, in wasmi-benchmarks) |
| **Claimed result** | libsodium on wasm32-wasi, geometric-mean slowdown vs native code (lower is better): Wasmer 7.1.0 2.08x vs Wasmtime 46.0.0 2.41x on baseline Wasm and 1.33x vs 1.46x with wide_arithmetic, so Wasmer is 1.16x and 1.10x faster (derived from page data); wasmi-benchmarks CoreMark: Wasmer Cranelift 38434.43 vs Wasmtime Cranelift 38968.62 on an Apple M4 Pro and 22199.20 vs 23011.42 on an AMD EPYC, Wasmer Singlepass 16257.51 and 9242.92 vs Wasmtime Winch 14421.69 and 11805.67; Apple M4 Pro, in ms converted from the ns estimates: ffmpeg startup Wasmer Singlepass 630.2, Wasmtime Winch 1048.7, Wasmer Cranelift 7440.7, Wasmtime Cranelift 7749.0, and nbody execution Singlepass 408.7 vs Wasmtime Cranelift 4.8 (derived from page data); geometric means over seven startup modules: Wasmer Cranelift 1.04x (M4 Pro) and 1.10x (EPYC) faster than Wasmtime Cranelift, Singlepass 11.8x and 10.1x faster than Cranelift and 1.8x faster than Winch, and over 20 execution tests Wasmer Cranelift within 1% of Wasmtime while Singlepass is 3.6x and 2.3x slower (derived from page data); Wasmer's own Wasmer 2.2 test compiling the 70MB TiDB module: Singlepass 0m1.333s vs Wasmer's Cranelift 3m9.26s on macOS Arm64 |
| **Workload** | libsodium's benchmark suite built with Zig for wasm32-wasi (baseline, lime1, simd128 and wide_arithmetic variants) and run on each runtime's latest June 2026 release, reported as the geometric mean of per-test slowdowns against a native build. wasmi-benchmarks: CoreMark 1.0, seven modules compiled and instantiated without running them, and 20 execution kernels on instantiated modules. Wasmer 2.2: wasmer run of a 70MB TiDB module with the interpreter skipped, timing compilation only. |
| **Metric** | execution slowdown vs native; CoreMark score; startup and execution time; compile time |
| **Hardware** | AMD Ryzen AI 9 HX 470 at a fixed 2 GHz (libsodium); Apple M4 Pro and AMD EPYC 7763 (wasmi-benchmarks) |
| **OS** | Linux 7.1.0-rc7 (libsodium run) |
| **Toolchain** | libsodium: Zig 0.17.0-dev, ReleaseFast, Wasmer 7.1.0 CLI and Wasmtime 46.0.0; wasmi-benchmarks: bench profile (fat LTO, codegen-units = 1), Wasmer 7.2.0 and Wasmtime 47.0.0 as libraries with default features off; rustc version not stated |
| **Measured** | 2026-06-23 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, macOS and Windows; backend support varies by architecture |
| **Install** | cargo add wasmer (the singlepass, cranelift and llvm features select backends) |
| **Links** | [repository](https://github.com/wasmerio/wasmer) · [documentation](https://docs.rs/wasmer) · [benchmark](https://00f.net/2026/06/23/webassembly-runtimes-2026/) |

## Verdict

Wasmer is not faster than Wasmtime as such. With the same Cranelift backend the two run code within about 1% of each other in wasmi-benchmarks, and Wasmer starts 4% to 10% faster. The wins come from picking a different backend: an independent 2026 libsodium run put Wasmer 7.1.0 (backend not stated) about 16% ahead of Wasmtime 46, and Singlepass compiles 10x to 12x faster than Cranelift and 1.8x faster than Wasmtime's own Winch, at the cost of 2.3x to 3.6x slower code and up to 85x on float-heavy code on Apple silicon.

**Why tier A:** wasmi-benchmarks is public code with raw results, runtime versions and hardware stated, run by a party independent of both Wasmer and Wasmtime; Frank Denis's libsodium run is independent, with CPU, OS and build commands stated, but its per-test results are charts and only the aggregates are in text.

## Use it when

- JIT workloads where compile time is on the critical path: Singlepass compiled 10x to 12x faster than Cranelift and 1.8x faster than Winch
- CPU-heavy modules that can amortize a slow compile, or code that uses wide_arithmetic (Wasmer 7.1.0 ran libsodium at 1.33x native)
- You want WASIX or Wasmer's packaging and Edge tooling

## Skip it when

- You expect a speedup from switching runtimes alone: with Cranelift on both sides the generated code runs at the same speed
- Float-heavy code on Singlepass, above all on aarch64: nbody ran 85x slower than Cranelift on the M4 Pro and 5.8x slower on the EPYC
- Large modules on the LLVM backend when compile time matters: Wasmer stopped its own LLVM compile of the 70MB TiDB module after 3 hours on Linux x86_64

## How it is fast

Wasmer lets the embedder choose the code generator. Its Cranelift backend uses the same compiler as Wasmtime, so the generated code performs the same. Singlepass emits machine code in one pass over each function, with no IR and no global register allocation, so compile time grows linearly with module size, but floating-point and register-heavy code is poorly optimized. The LLVM backend spends far longer compiling to generate faster code, and is what Wasmer now uses for production workloads on its Edge platform.

## What it costs

- Singlepass trades compile speed for much slower code, worst on floating point
- The LLVM backend needs LLVM at build time and compiles slowly
- The fastest results depend on choosing and building the right backend per workload

## Problems with the evidence

- The 16% libsodium lead is one crypto workload at a fixed 2 GHz, the post does not say which Wasmer backend ran, and per-test results are only in charts
- wasmi-benchmarks has no LLVM-backend run and builds both runtimes with default features off, so Wasmtime compiles on one thread
- Wasmer's 2.2 compile-time table compares Singlepass with Wasmer's own 2022 Cranelift, not with Wasmtime
- wasmi-benchmarks used Wasmer 7.2.0 and Wasmtime 47; the current releases are 7.6.0 and 51

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> wasmer is the best performer, but WAVM, WAMR and Wasmtime are close.
>
> — [00f.net/2026/06/23/webassembly-runtimes-2026/](https://00f.net/2026/06/23/webassembly-runtimes-2026/)

> Wasmtime 46.0.0: 2.41x native without it, 1.46x native with it.
>
> — [00f.net/2026/06/23/webassembly-runtimes-2026/](https://00f.net/2026/06/23/webassembly-runtimes-2026/)

> Wasmer 7.1.0: 2.08x native without it, 1.33x native with it.
>
> — [00f.net/2026/06/23/webassembly-runtimes-2026/](https://00f.net/2026/06/23/webassembly-runtimes-2026/)

> The numbers below are the geometric mean of per-benchmark slowdowns relative to the native build.
>
> — [00f.net/2026/06/23/webassembly-runtimes-2026/](https://00f.net/2026/06/23/webassembly-runtimes-2026/)

> The host was an AMD Ryzen AI 9 HX 470 with 12 cores and 24 threads. CPU boost was disabled and the maximum CPU frequency was 2 GHz. The OS was Linux 7.1.0-rc7, and Zig was 0.17.0-dev.948+e949341b7.
>
> — [00f.net/2026/06/23/webassembly-runtimes-2026/](https://00f.net/2026/06/23/webassembly-runtimes-2026/)

> "wasmer.cranelift": 38434.4375,   "wasmer.singlepass": 16257.51953125,   "wasmi-v0.31": 1452.96044921875,   "wasmi-v0.32": 2502.189453125,   "wasmi-v1.eager.checked": 3267.261962890625,   "wasmi-v2.eager.checked": 5539.65478515625,   "wasmtime.cranelift": 38968.62890625,   "wasmtime.pulley": 2491.07373046875,   "wasmtime.winch": 14421.6904296875
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json)

> "wasmer.cranelift": 22199.201171875,   "wasmer.singlepass": 9242.9208984375,   "wasmi-v0.31": 460.22857666015625,   "wasmi-v0.32": 936.2498779296875,   "wasmi-v1.eager.checked": 1054.0184326171875,   "wasmi-v2.eager.checked": 1839.47509765625,   "wasmtime.cranelift": 23011.4296875,   "wasmtime.pulley": 1139.7960205078125,   "wasmtime.winch": 11805.6787109375
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/coremark.json)

> "id":"startup/ffmpeg/wasmer.singlepass","report_directory":"target/criterion/reports/startup_ffmpeg/wasmer.singlepass","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[632250625.0,629240583.0,630979208.0,631495000.0,628515250.0,629917125.0,626794875.0,628276917.0,632717167.0,631456417.0],"unit":"ns","throughput":[],"typical":{"estimate":630164316.7
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmtime.winch","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.winch","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[1046867208.0,1047149166.0,1052589958.0,1047117584.0,1054712333.0,1049832833.0,1047294875.0,1047610750.0,1042650000.0,1050936333.0],"unit":"ns","throughput":[],"typical":{"estimate":1048676104.0
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmer.cranelift","report_directory":"target/criterion/reports/startup_ffmpeg/wasmer.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[7742830375.0,7474892583.0,7396279708.0,7461114458.0,7363023542.0,7422756709.0,7418339375.0,7336849417.0,7340817833.0,7449647166.0],"unit":"ns","throughput":[],"typical":{"estimate":7440655116.6
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[7712889375.0,7731238375.0,7739684584.0,7805484542.0,7771071292.0,7778786792.0,7755624542.0,7759438250.0,7694628791.0,7740819458.0],"unit":"ns","throughput":[],"typical":{"estimate":7748966600.1
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"execute/nbody/wasmer.singlepass/400","report_directory":"target/criterion/reports/execute_nbody/wasmer.singlepass_400","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[407657375.0,410371167.0,409464750.0,408409875.0,407517458.0,407988041.0,407126875.0,410270167.0,409824458.0,407988958.0],"unit":"ns","throughput":[],"typical":{"estimate":408661912.4
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"execute/nbody/wasmtime.cranelift/400","report_directory":"target/criterion/reports/execute_nbody/wasmtime.cranelift_400","iteration_count":[8,16,24,32,40,48,56,64,72,80],"measured_values":[39362250.0,77297250.0,114944459.0,151927291.0,192169583.0,229779167.0,267772167.0,307476250.0,344174084.0,383789958.0],"unit":"ns","throughput":[],"typical":{"estimate":4790812.893831169
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> wasmer-compiler-singlepass = { version = "7.2.0", optional = true } wasmer-compiler-cranelift = { version = "7.2.0", optional = true }
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmer/Cargo.toml)

> [dependencies.wasmtime] version = "47.0.0" default-features = false features = ["runtime", "anyhow"]
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/Cargo.toml)

> The wasm file is a massive 70MB wasm that contains a full SQL Engine.
>
> — [wasmer.io/posts/wasmer-2.2](https://wasmer.io/posts/wasmer-2.2)

> on wasmer v2.2 across a few different hardware: compiler linux x86_64 linux Arm64 macOS Arm64 Singlepass 0m3.844s 0m7.361s 0m1.333s Cranelift 10m12.101s 34m52.492s 3m9.26s LLVM stopped after 3h stopped after 3 days N/A
>
> — [wasmer.io/posts/wasmer-2.2](https://wasmer.io/posts/wasmer-2.2)

> Based on this, we made the decision to replace Cranelift with LLVM for production workloads in Wasmer Edge
>
> — [wasmer.io/posts/announcing-wasmer-6-closer-to-native-speeds](https://wasmer.io/posts/announcing-wasmer-6-closer-to-native-speeds)

</details>
