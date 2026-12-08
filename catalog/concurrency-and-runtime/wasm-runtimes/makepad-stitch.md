# Stitch (makepad-stitch, threaded-code Wasm interpreter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Experimental threaded-code Wasm interpreter; starts modules over 100x faster than Wasmtime but runs 8x to 17x slower, and Wasmi 2.0 now outruns it on both counts.

| | |
|---|---|
| **Beats** | Wasmtime with its default Cranelift compiler (an unstated version in Stitch's README; Wasmtime 47 built without parallel compilation in wasmi-benchmarks) |
| **Claimed result** | Stitch README, CoreMark score (Mac / Linux / Windows): Stitch 2950 / 1684 / 4592, Wasm3 2911 / 1734 / 3951, Wasmi 788 / 645 / 1574, Wasmtime 12807 / 13724 / 34796; time to build the crate on an Apple M2 Pro: Stitch 2.29s, Wasmi 15.61s, Wasmtime 81.02s; wasmi-benchmarks CoreMark: Stitch 4958.26 vs Wasmtime Cranelift 38968.62 and Wasmi 2.0 5539.65 on an Apple M4 Pro, 1361.74 vs 23011.42 and 1839.47 on an AMD EPYC; ffmpeg startup on the M4 Pro in ms, converted from the ns estimates: Stitch 62.7, Wasmtime 7749.0, lazy Wasmi 2.0 4.9 (derived from page data); geometric means over seven startup modules: Stitch 118x (M4 Pro) and 140x (EPYC) faster than Wasmtime but 7.2x and 8.5x slower than lazy Wasmi 2.0; over 20 execution tests 6.8x and 12x slower than Wasmtime and 1.24x and 1.26x slower than Wasmi 2.0 (derived from page data) |
| **Workload** | README: CoreMark (coremark-minimal.wasm) run by the repository's coremark harness on three machines, and the time to compile each runtime crate. wasmi-benchmarks: CoreMark 1.0; seven startup modules compiled and instantiated without running them; 20 execution kernels on instantiated modules. |
| **Metric** | CoreMark score; startup and execution time; crate build time |
| **Hardware** | README: Apple M2 Pro @ 3.5GHz, Intel Xeon E312xx @ 2.1GHz, Intel i9-13900K @ 3.0GHz; wasmi-benchmarks: Apple M4 Pro, AMD EPYC 7763 |
| **OS** | README: macOS, Linux, Windows |
| **Toolchain** | README: cargo run --release in coremark/, versions not stated; wasmi-benchmarks: bench profile (fat LTO, codegen-units = 1), Stitch from Robbepop's v0.1-dev fork branch, Wasmtime 47.0.0 with default features off |
| **Measured** | 2026-08 |
| **Last commit** | 2025-11-20 |
| **Platforms** | 64-bit macOS, Linux and Windows only; no 32-bit targets, no WASI, no SIMD |
| **Install** | cargo add makepad-stitch (0.1.0, May 2024) |
| **Links** | [repository](https://github.com/makepad/stitch) · [documentation](https://docs.rs/makepad-stitch) · [benchmark](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json) |

## Verdict

Stitch starts modules far faster than Wasmtime, about 118x to 140x in geometric mean in wasmi-benchmarks, and builds in 2.29 s against Wasmtime's 81.02 s, but it runs CoreMark about 4x to 8x slower than Wasmtime by its own README and 7.9x to 17x slower in the newer suite. Its lead over Wasmi was measured against an old Wasmi: Wasmi 2.0 now scores higher on CoreMark on all six machines in that suite and starts 7x to 8.5x faster in lazy mode (derived from page data). The only release is 0.1.0 from May 2024, and Wasmi's author measured its CoreMark score falling about 30% on Rust 1.92; the suite ran his patched fork.

**Why tier A:** wasmi-benchmarks is public code with raw results, runtime versions and hardware stated, run by the author of the competing Wasmi; Stitch's own README states CPUs and the command but no versions or toolchain.

## Use it when

- Tools or experiments on 64-bit desktop platforms that load many modules and run each briefly
- You want a small interpreter with no dependencies that builds in seconds

## Skip it when

- Compute-bound modules: Wasmtime ran CoreMark 7.9x (M4 Pro) to 17x (EPYC) faster
- You want the fastest interpreter: Wasmi 2.0 scored higher on CoreMark on every machine in wasmi-benchmarks and starts faster in lazy mode
- 32-bit targets, WASI or SIMD, or code where unaudited unsafe is unacceptable
- Building the unpatched code with Rust 1.92 or later, where Wasmi's author measured its CoreMark score dropping about 30%

## How it is fast

Stitch compiles each function lazily, on its first call, into threaded code: a sequence of pointers to small handler functions, each of which ends by calling the next. It relies on LLVM turning those calls into sibling-call jumps, so dispatch is a single indirect branch with no interpreter loop, and interpreter state travels in registers through the shared handler signature. Lazy compilation is what makes instantiation cheap; the code it then runs is still interpreted.

## What it costs

- Depends on LLVM's sibling-call optimisation, which Rust does not guarantee; a regression would make it stop working
- Much unaudited unsafe code, and it cannot be checked under Miri
- Experimental: one release, no WASI or SIMD

## Problems with the evidence

- The 2026 numbers come from wasmi-benchmarks, maintained by the author of Wasmi, a direct competitor
- That suite ran a fork with the Rust 1.92 regression and several bugs fixed, not the published 0.1.0 crate
- Wasmtime is built there without its default parallel-compilation feature, so its startup is single-threaded
- The README does not give Wasmi or Wasmtime versions; its Wasmi score is far below what Wasmi 2.0 reaches on the same M2 Pro chip
- The README's compile-time table times building the Rust crates, not compiling Wasm modules

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> | Stitch   | 2950  | 1684  | 4592    | | Wasm3    | 2911  | 1734  | 3951    | | Wasmi    | 788   | 645   | 1574    | | Wasmtime | 12807 | 13724 | 34796   |
>
> — [github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e6952…](https://github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e695210ab/README.md)

> | Mac      | Apple M2 Pro @ 3.5GHz      | | Linux    | Intel Xeon E312xx @ 2.1GHz | | Windows  | Intel i9-13900K @ 3.0GHz   |
>
> — [github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e6952…](https://github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e695210ab/README.md)

> Stitch is much slower than Wasmtime (about 4x on Mac, about 8x on Linux and Windows), but that is to be expected, given that Wasmtime is a JIT compiler, whereas Stitch is an interpreter.
>
> — [github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e6952…](https://github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e695210ab/README.md)

> | Stitch   | 2.29s        | | Wasmi    | 15.61s       | | Wasmtime | 81.02s       |
>
> — [github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e6952…](https://github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e695210ab/README.md)

> Stitch achieves its speed by relying on sibling call optimisation
>
> — [github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e6952…](https://github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e695210ab/README.md)

> Stitch currently does not run on 32-bit platforms.
>
> — [github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e6952…](https://github.com/makepad/stitch/blob/a875fdb820f94a79044ddd314e42a78e695210ab/README.md)

> "stitch": 4958.26806640625,
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json)

> "wasmer.cranelift": 38434.4375,   "wasmer.singlepass": 16257.51953125,   "wasmi-v0.31": 1452.96044921875,   "wasmi-v0.32": 2502.189453125,   "wasmi-v1.eager.checked": 3267.261962890625,   "wasmi-v2.eager.checked": 5539.65478515625,   "wasmtime.cranelift": 38968.62890625,   "wasmtime.pulley": 2491.07373046875,   "wasmtime.winch": 14421.6904296875
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json)

> "stitch": 1361.74853515625,
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/coremark.json)

> "wasmer.cranelift": 22199.201171875,   "wasmer.singlepass": 9242.9208984375,   "wasmi-v0.31": 460.22857666015625,   "wasmi-v0.32": 936.2498779296875,   "wasmi-v1.eager.checked": 1054.0184326171875,   "wasmi-v2.eager.checked": 1839.47509765625,   "wasmtime.cranelift": 23011.4296875,   "wasmtime.pulley": 1139.7960205078125,   "wasmtime.winch": 11805.6787109375
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/coremark.json)

> "id":"startup/ffmpeg/stitch","report_directory":"target/criterion/reports/startup_ffmpeg/stitch","iteration_count":[1,2,3,4,5,6,7,8,9,10],"measured_values":[61681667.0,125807542.0,185923000.0,252968417.0,311952791.0,376699583.0,435665875.0,499751208.0,567998625.0,627586041.0],"unit":"ns","throughput":[],"typical":{"estimate":62697194.01558442
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmtime.cranelift","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.cranelift","iteration_count":[1,1,1,1,1,1,1,1,1,1],"measured_values":[7712889375.0,7731238375.0,7739684584.0,7805484542.0,7771071292.0,7778786792.0,7755624542.0,7759438250.0,7694628791.0,7740819458.0],"unit":"ns","throughput":[],"typical":{"estimate":7748966600.1
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"startup/ffmpeg/wasmi-v2.lazy.checked","report_directory":"target/criterion/reports/startup_ffmpeg/wasmi-v2.lazy.checked","iteration_count":[8,16,24,32,40,48,56,64,72,80],"measured_values":[41792000.0,81285583.0,129129459.0,153520667.0,191525292.0,231100334.0,271810166.0,312030917.0,372213833.0,389473167.0],"unit":"ns","throughput":[],"typical":{"estimate":4932999.136363637
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> makepad-stitch = { git = "https://github.com/Robbepop/stitch", branch = "v0.1-dev" }
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/stitch/Cargo.toml)

> wasmi = { package = "wasmi", version = "2.0.0-beta.10", default-features = false, features = ["auto-dispatch", "validate"] }
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmi-v2/Cargo.toml)

> [dependencies.wasmtime] version = "47.0.0" default-features = false features = ["runtime", "anyhow"]
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/Cargo.toml)

> parallel-compilation (default)
>
> — [docs.rs/crate/wasmtime/47.0.0/features](https://docs.rs/crate/wasmtime/47.0.0/features)

> Its CoreMark score dropped by roughly 30% from over 3000 points to just ~2200 on my Apple M2 Pro.
>
> — [wasmi-labs.github.io/blog/posts/wasmi-v2.0/](https://wasmi-labs.github.io/blog/posts/wasmi-v2.0/)

> The regression happened between Rust 1.91 and 1.92.
>
> — [wasmi-labs.github.io/blog/posts/wasmi-v2.0/](https://wasmi-labs.github.io/blog/posts/wasmi-v2.0/)

</details>
