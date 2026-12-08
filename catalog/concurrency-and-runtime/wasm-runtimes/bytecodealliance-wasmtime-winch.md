# Winch (Wasmtime's baseline compiler, Strategy::Winch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 WITH LLVM-exception` · 🟢 active

> Wasmtime's single-pass baseline compiler: compiles and instantiates modules 5.5x to 6.5x faster than Cranelift, and its code runs 2x to 2.4x slower.

| | |
|---|---|
| **Beats** | Wasmtime 47 with its default Cranelift compiler, both built without parallel compilation (default features off) |
| **Claimed result** | CoreMark score, Winch vs Cranelift: 14421.69 vs 38968.62 on an Apple M4 Pro, 11805.67 vs 23011.42 on an AMD EPYC; startup (compile + instantiate) in ms converted from the ns estimates: ffmpeg 1048.7 vs 7749.0 on the M4 Pro and 2721.6 vs 17955.8 on the EPYC, SpiderMonkey 285.6 vs 1967.9 on the M4 Pro (derived from page data); geometric means over seven startup modules 6.5x (M4 Pro) and 5.5x (EPYC) faster to start, over 20 execution tests 2.4x and 2.0x slower (derived from page data); TPDE paper on Sightglass and PolyBench: the TPDE back-end compiles 4.27x faster than Cranelift but 1.74x slower than Winch, and its code runs 1.14x faster than Winch's and 1.64x slower than Cranelift's, so Winch compiles about 7.4x faster than Cranelift without IR optimizations and its code runs about 1.9x slower (derived from page data) |
| **Workload** | wasmi-benchmarks: seven modules (ERC-20 contract, CoreMark, argon2, bz2, pulldown-cmark, SpiderMonkey, ffmpeg) compiled and instantiated without being run; 20 execution kernels on instantiated modules; CoreMark 1.0. TPDE paper: compile and run time of Sightglass's three default benchmarks and PolyBench in Wasmtime. |
| **Metric** | time (compile + instantiate, execution); CoreMark score |
| **Hardware** | Apple M4 Pro; AMD EPYC 7763 |
| **Toolchain** | Wasmtime 47.0.0 as a library, default-features = false plus the winch or cranelift feature, Config::strategy(Strategy::Winch) or (Strategy::Cranelift); bench profile with fat LTO and codegen-units = 1; rustc version not stated |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | x86_64 (a Tier 1 Wasmtime compiler) and aarch64 (since Wasmtime 35, complete for core Wasm) |
| **Install** | Enable the wasmtime crate's winch feature and call Config::strategy(wasmtime::Strategy::Winch) |
| **Links** | [repository](https://github.com/bytecodealliance/wasmtime) · [documentation](https://docs.wasmtime.dev/examples-fast-compilation.html) · [benchmark](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json) |

## Verdict

Winch does what Wasmtime says it does. In wasmi-benchmarks it compiled and instantiated modules 6.5x (Apple M4 Pro) and 5.5x (AMD EPYC 7763) faster than Cranelift in geometric mean, and the code ran 2.4x and 2.0x slower (derived from page data). An independent compiler paper (TPDE) implies the same trade, about 7.4x faster compilation and 1.9x slower code against Cranelift with IR optimizations off (derived). Wasmer's Singlepass compiles 1.8x faster still.

**Why tier A:** Third-party public benchmark code with raw results, versions, Cargo profile and hardware stated, and an independent paper agreeing on the size of the trade-off; the Bytecode Alliance has published no Winch numbers of its own.

## Use it when

- Modules that are compiled often and run briefly: per-request instantiation, plugins, tests and development loops
- Compile time is on the critical path and you can't precompile modules or use Wasmtime's cache
- x86_64, where Winch is a Tier 1 compiler

## Skip it when

- Long-running or compute-heavy modules, where Cranelift's 2x to 2.4x faster code wins back its compile time
- Modules are precompiled or cached, which takes compilation off the critical path anyway
- Modules that need GC, function-references or relaxed-simd, or, on aarch64, threads, wide-arithmetic or exception-handling

## How it is fast

Winch makes a single pass over each function's Wasm bytecode and emits a canned machine-code sequence per opcode, with no intermediate representation, no complex register allocation and only a few peephole optimizations, reusing Cranelift's instruction emitter. Cranelift instead builds an SSA IR, optimizes it and runs a backtracking register allocator, which is where both its compile time and its faster code come from.

## What it costs

- Generated code runs about 2x slower than Cranelift's
- Supports fewer Wasm proposals than Cranelift, especially on aarch64
- No optimization beyond a few peepholes, so badly shaped input code stays slow

## Problems with the evidence

- wasmi-benchmarks is maintained by Wasmi's author and builds Wasmtime without its default parallel-compilation feature, so both compilers ran on one thread
- Measured with Wasmtime 47; Winch has gained proposal and aarch64 coverage since, and the current release is 51
- The TPDE comparison uses Cranelift without IR optimizations, not Wasmtime's default, and the Winch figures are products of two TPDE ratios
- wasmi-benchmarks skips its tail-call test for Winch, noting that Winch lacked tail-call support; Wasmtime's current support table lists it as supported
- Wasmer's Singlepass compiled 1.8x faster than Winch in the same suite

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> "wasmer.cranelift": 38434.4375,   "wasmer.singlepass": 16257.51953125,   "wasmi-v0.31": 1452.96044921875,   "wasmi-v0.32": 2502.189453125,   "wasmi-v1.eager.checked": 3267.261962890625,   "wasmi-v2.eager.checked": 5539.65478515625,   "wasmtime.cranelift": 38968.62890625,   "wasmtime.pulley": 2491.07373046875,   "wasmtime.winch": 14421.6904296875
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json)

> "wasmer.cranelift": 22199.201171875,   "wasmer.singlepass": 9242.9208984375,   "wasmi-v0.31": 460.22857666015625,   "wasmi-v0.32": 936.2498779296875,   "wasmi-v1.eager.checked": 1054.0184326171875,   "wasmi-v2.eager.checked": 1839.47509765625,   "wasmtime.cranelift": 23011.4296875,   "wasmtime.pulley": 1139.7960205078125,   "wasmtime.winch": 11805.6787109375
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/coremark.json)

> "id":"startup/ffmpeg/wasmtime.winch","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.winch","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[1046867208.0,1047149166.0,1052589958.0,1047117584.0,1054712333.0,1049832833.0,1047294875.0,1047610750.0,1042650000.0,1050936333.0],"unit":"ns","throughput":[],"typical":{"estimate":1048676104.0
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[7712889375.0,7731238375.0,7739684584.0,7805484542.0,7771071292.0,7778786792.0,7755624542.0,7759438250.0,7694628791.0,7740819458.0],"unit":"ns","throughput":[],"typical":{"estimate":7748966600.1
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmtime.winch","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.winch","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[2728316203.0,2718659625.0,2720132942.0,2736489882.0,2717227523.0,2717194832.0,2715839115.0,2726046942.0,2717536316.0,2718279282.0],"unit":"ns","throughput":[],"typical":{"estimate":2721572266.2
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/criterion.json)

> "id":"startup/ffmpeg/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[17966439278.0,17950849120.0,18020917933.0,17974987997.0,17895673269.0,17909868139.0,17912448359.0,17942576830.0,17982484664.0,18001995810.0],"unit":"ns","throughput":[],"typical":{"estimate":17955824139.9
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/criterion.json)

> "id":"startup/spidermonkey/wasmtime.winch","report_directory":"target/criterion/reports/startup_spidermonkey/wasmtime.winch","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[287381291.0,286709584.0,286184667.0,283535208.0,286277417.0,283429166.0,286535792.0,285441541.0,285011291.0,285348833.0],"unit":"ns","throughput":[],"typical":{"estimate":285585479.0
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/spidermonkey/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_spidermonkey/wasmtime.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[1942783667.0,1977055500.0,2022467083.0,1948331833.0,1993734541.0,1967538166.0,1931333042.0,1956977209.0,1965260375.0,1973626167.0],"unit":"ns","throughput":[],"typical":{"estimate":1967910758.3
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> [dependencies.wasmtime] version = "47.0.0" default-features = false features = ["runtime", "anyhow"]
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/Cargo.toml)

> parallel-compilation (default)
>
> — [docs.rs/crate/wasmtime/47.0.0/features](https://docs.rs/crate/wasmtime/47.0.0/features)

> `startup`: for startup (compile + instantiate) benchmarks.
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/README.md)

> Strategy::Winch => wasmtime::Strategy::Winch,
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/lib.rs)

> // Note: winch does not support the Wasm `tail-call` proposal.
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/lib.rs)

> The TPDE-based back-end compiles 4.27x faster than Cranelift and 2.68x faster than Cranelift with its fast register allocator, but is 1.74x slower than Winch.
>
> — [arxiv.org/html/2505.22610](https://arxiv.org/html/2505.22610)

> The run-time performance of TPDE-generated code is faster than both Winch and Cranelift with its fast register allocator (1.14x and 1.31x respectively), but 1.64x slower than Cranelift with its default backtracking register allocator.
>
> — [arxiv.org/html/2505.22610](https://arxiv.org/html/2505.22610)

> We compare this against Cranelift with its backtracking and single pass register allocator, both without any IR optimizations, and Winch.
>
> — [arxiv.org/html/2505.22610](https://arxiv.org/html/2505.22610)

> However, it does not perform optimizations, so the machine code it emits will run Wasm programs slower than Cranelift, Wasmtime's optimizing compiler.
>
> — [docs.wasmtime.dev/examples-fast-compilation.html](https://docs.wasmtime.dev/examples-fast-compilation.html)

> Winch's primary goal is compilation performance, therefore only certain, very limited peephole optimizations are applied.
>
> — [github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec…](https://github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec3ff133d285e4c71/winch/README.md)

> * Machine code generation directly from Wasm bytecode – no intermediate   representation
>
> — [github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec…](https://github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec3ff133d285e4c71/winch/README.md)

> | Compiler             | Winch [^support]                           |
>
> — [github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec…](https://github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec3ff133d285e4c71/docs/stability-tiers.md)

> [^c]: Winch's support for aarch64 is complete for Core Wasm.
>
> — [github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec…](https://github.com/bytecodealliance/wasmtime/blob/a4616536bce669f68c34f7dec3ff133d285e4c71/docs/stability-tiers.md)

> Wasmtime 35 Brings AArch64 Support in Winch
>
> — [bytecodealliance.org/articles/winch-aarch64-support](https://bytecodealliance.org/articles/winch-aarch64-support)

</details>
