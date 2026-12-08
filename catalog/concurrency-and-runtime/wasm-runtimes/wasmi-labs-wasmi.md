# Wasmi (WebAssembly interpreter, 2.0)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> WebAssembly interpreter with a Wasmtime-like API; starts modules about 45x faster than Wasmtime's Cranelift JIT (850x+ lazily) but runs code 5.6x to 9.2x slower.

| | |
|---|---|
| **Beats** | Wasmtime 47 with its default Cranelift compiler, built with default features off (so without parallel compilation or the code cache), compiling and instantiating the same module in-process |
| **Claimed result** | Startup (compile + instantiate) in ms, converted from the files' ns estimates, Wasmi 2.0 vs Wasmtime 47 with Cranelift: Apple M4 Pro ffmpeg 168.6 eager and 4.9 lazy vs 7749.0, CoreMark module 0.082 vs 3.748, and AMD EPYC ffmpeg 441.1 vs 17955.8 (derived from page data); geometric mean over seven startup modules 46.6x (M4 Pro) and 42.0x (EPYC) faster eager, 850x and 1,189x lazy (derived from page data); CoreMark score (higher is better), Wasmi 2.0 vs Wasmtime Cranelift: 5539.65 vs 38968.62 on the Apple M4 Pro, 1839.47 vs 23011.42 on the AMD EPYC; geometric mean over 21 execution tests 5.6x (M4 Pro) and 9.2x (EPYC) slower than Wasmtime, from 1.1x on bulk memory operations to 30x on tiny-keccak (derived from page data) |
| **Workload** | wasmi-benchmarks: 'startup' compiles (or, in lazy mode, only parses), validates and instantiates seven modules, from an ink! ERC-20 contract and CoreMark to bz2, pulldown-cmark, SpiderMonkey and ffmpeg, without calling into them; 'execute' times 21 kernels (counters, fibonacci, sort, nbody, matrix multiply, JSON parsing, miniz_oxide compression, argon2 and others) on an already instantiated module; CoreMark 1.0 compiled to Wasm gives one execution score. Ten Criterion samples per test. |
| **Metric** | time (startup and execution); CoreMark score |
| **Hardware** | Apple M4 Pro; AMD EPYC 7763 |
| **Toolchain** | cargo bench with the repository's bench profile (lto = "fat", codegen-units = 1); Wasmi 2.0.0-beta.10 with auto-dispatch and validate; Wasmtime 47.0.0 with default-features = false; rustc version not stated |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target, including no_std embedded targets; threaded-code dispatch where the target supports tail calls, a switch-loop fallback elsewhere |
| **Install** | cargo add wasmi (wasmi_wasi for WASI preview 1) |
| **Links** | [repository](https://github.com/wasmi-labs/wasmi) · [documentation](https://docs.rs/wasmi) · [benchmark](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json) |

## Verdict

In the wasmi-benchmarks suite Wasmi 2.0 compiles and instantiates modules about 42x to 47x faster than Wasmtime's Cranelift in geometric mean, and about 850x to 1,190x faster with lazy compilation, on an Apple M4 Pro and an AMD EPYC 7763; it then runs code 5.6x to 9.2x slower (derived from page data). That is the trade Wasmi itself describes: an interpreter for translation-heavy or short-running work, not a faster Wasmtime. The suite is Wasmi's own and builds Wasmtime without parallel compilation, which overstates the eager startup gap on multi-core machines; the 850x-plus lazy-mode gap is beyond what parallel compilation could recover.

**Why tier A:** First-party, but the benchmark code, Cargo profile and runtime versions are public and the raw Criterion and CoreMark output for each machine is in the repository; the rustc version is not stated.

## Use it when

- Modules that run briefly after loading, or are loaded often: plugin hosts, smart contracts, per-request sandboxes
- Targets where generating machine code is impossible or unwanted, including no_std embedded systems, or hosts that must resist compile-time (JIT bomb) attacks
- You want Wasmtime's API shape and fuel metering with the option to move to Wasmtime later

## Skip it when

- Compute-heavy or long-running modules: Wasmtime's Cranelift ran the execution tests 5.6x (M4 Pro) to 9.2x (EPYC) faster in geometric mean, and CoreMark 7x to 12.5x faster
- Startup is already off the critical path because you precompile modules or use Wasmtime's code cache
- You need GC, function-references, exception-handling or threads, which Wasmi 2.0 does not support yet

## How it is fast

Wasmi generates no machine code. It translates Wasm into its own register-style IR in one pass, and in lazy mode translates and validates a function only when it is first called, so instantiating ffmpeg costs a parse rather than an optimizing compile of every function. Wasmi 2.0 runs that IR as threaded code: each instruction handler tail-calls the next, with accumulator registers for integer and float results and the default memory's base and length passed in registers, which puts it at or above Wasm3 and Stitch among interpreters but still well behind a JIT.

## What it costs

- Interpreted code: compute-bound work runs several times slower than JIT-compiled code
- Fewer Wasm proposals than Wasmtime (no GC, function-references, exception-handling or threads)
- Lazy validation reports errors in a function only when it is first called; eager and lazy-translation modes validate up front

## Problems with the evidence

- First-party suite run by Wasmi's author, who also configures every competing runtime in it
- Wasmtime is built with default-features = false, which drops its default parallel-compilation feature (and the cache), so Cranelift compiles on one thread; on multi-core machines Wasmtime's default startup would be faster than measured, by up to the number of cores it can use
- Lazy modes defer translation and validation to a function's first call; the startup test never calls in, so the lazy figures leave that cost out
- Measured with Wasmi 2.0.0-beta.10 and Wasmtime 47; the current releases are Wasmi 2.0.5 and Wasmtime 51
- Ten Criterion samples per test, and the rustc version is not stated

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> "id":"startup/ffmpeg/wasmi-v2.eager.checked","report_directory":"target/criterion/reports/startup_ffmpeg/wasmi-v2.eager.checked","iteration_count":[2,2,2,2,2,2,2,2,2,2],"measured_values":[336640584.0,338415833.0,336569625.0,337457250.0,336988167.0,336343833.0,336883125.0,336585250.0,338134959.0,338152709.0],"unit":"ns","throughput":[],"typical":{"estimate":168608566.75
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmi-v2.lazy.checked","report_directory":"target/criterion/reports/startup_ffmpeg/wasmi-v2.lazy.checked","iteration_count":[8,16,24,32,40,48,56,64,72,80],"measured_values":[41792000.0,81285583.0,129129459.0,153520667.0,191525292.0,231100334.0,271810166.0,312030917.0,372213833.0,389473167.0],"unit":"ns","throughput":[],"typical":{"estimate":4932999.136363637
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[7712889375.0,7731238375.0,7739684584.0,7805484542.0,7771071292.0,7778786792.0,7755624542.0,7759438250.0,7694628791.0,7740819458.0],"unit":"ns","throughput":[],"typical":{"estimate":7748966600.1
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/coremark/wasmi-v2.eager.checked","report_directory":"target/criterion/reports/startup_coremark/wasmi-v2.eager.checked","iteration_count":[446,892,1338,1784,2230,2676,3122,3568,4014,4460],"measured_values":[36658500.0,74516125.0,110341500.0,148324792.0,182573625.0,220256416.0,258971417.0,290452083.0,332264833.0,368679875.0],"unit":"ns","throughput":[],"typical":{"estimate":82453.08874…
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/coremark/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_coremark/wasmtime.cranelift","iteration_count":[10,20,30,40,50,60,70,80,90,100],"measured_values":[34705959.0,69552125.0,104096042.0,142256125.0,206652417.0,208520500.0,243798958.0,317589542.0,318498834.0,397761084.0],"unit":"ns","throughput":[],"typical":{"estimate":3748290.20987013
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmi-v2.eager.checked","report_directory":"target/criterion/reports/startup_ffmpeg/wasmi-v2.eager.checked","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[441079335.0,441147993.0,441024461.0,441053282.0,441163021.0,440264920.0,442659412.0,442461131.0,440399723.0,440187986.0],"unit":"ns","throughput":[],"typical":{"estimate":441144126.4
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/criterion.json)

> "id":"startup/ffmpeg/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[17966439278.0,17950849120.0,18020917933.0,17974987997.0,17895673269.0,17909868139.0,17912448359.0,17942576830.0,17982484664.0,18001995810.0],"unit":"ns","throughput":[],"typical":{"estimate":17955824139.9
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/criterion.json)

> "wasmer.cranelift": 38434.4375,   "wasmer.singlepass": 16257.51953125,   "wasmi-v0.31": 1452.96044921875,   "wasmi-v0.32": 2502.189453125,   "wasmi-v1.eager.checked": 3267.261962890625,   "wasmi-v2.eager.checked": 5539.65478515625,   "wasmtime.cranelift": 38968.62890625,   "wasmtime.pulley": 2491.07373046875,   "wasmtime.winch": 14421.6904296875
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json)

> "wasmer.cranelift": 22199.201171875,   "wasmer.singlepass": 9242.9208984375,   "wasmi-v0.31": 460.22857666015625,   "wasmi-v0.32": 936.2498779296875,   "wasmi-v1.eager.checked": 1054.0184326171875,   "wasmi-v2.eager.checked": 1839.47509765625,   "wasmtime.cranelift": 23011.4296875,   "wasmtime.pulley": 1139.7960205078125,   "wasmtime.winch": 11805.6787109375
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/coremark.json)

> `startup`: for startup (compile + instantiate) benchmarks.
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/README.md)

> The instantiation benchmarks stop right after instantiation and never call into the module
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/benches/criterion/startup.rs)

> wasmi = { package = "wasmi", version = "2.0.0-beta.10", default-features = false, features = ["auto-dispatch", "validate"] }
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmi-v2/Cargo.toml)

> [dependencies.wasmtime] version = "47.0.0" default-features = false features = ["runtime", "anyhow"]
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/Cargo.toml)

> [profile.bench] # debug = true lto = "fat" codegen-units = 1
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/Cargo.toml)

> parallel-compilation (default)
>
> — [docs.rs/crate/wasmtime/47.0.0/features](https://docs.rs/crate/wasmtime/47.0.0/features)

> Conversely, compute-intensive workloads, where execution time surpasses translation time, are better handled by JIT-based Wasm runtimes such as Wasmtime, WAMR, or Wasmer.
>
> — [wasmi-labs.github.io/blog/posts/wasmi-v0.32/](https://wasmi-labs.github.io/blog/posts/wasmi-v0.32/)

> Switch-Loop: for running on platforms that do not support tail calls.
>
> — [wasmi-labs.github.io/blog/posts/wasmi-v2.0/](https://wasmi-labs.github.io/blog/posts/wasmi-v2.0/)

> Compiler/JIT bomb resisting translation.
>
> — [github.com/wasmi-labs/wasmi/blob/983aa7aada6aad4b33258af49960773459…](https://github.com/wasmi-labs/wasmi/blob/983aa7aada6aad4b33258af499607734596bd0c9/README.md)

</details>
