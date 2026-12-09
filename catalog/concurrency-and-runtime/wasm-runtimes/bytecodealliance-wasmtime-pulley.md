# Pulley (Wasmtime's portable bytecode interpreter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 WITH LLVM-exception` · 🟢 active

> Wasmtime's portable interpreter: runs where Cranelift has no backend, but executes 16x-21x slower than Cranelift and 2.2x-2.9x slower than Wasmi, and starts up as slowly as Cranelift.

| | |
|---|---|
| **Beats** | Wasmtime 47 with its default Cranelift compiler; Wasmi 2.0 (eager, validating) as the Rust interpreter alternative |
| **Claimed result** | Claimed: a portable bytecode and fast interpreter; Wasmtime's docs say to expect a ~10x order-of-magnitude slowdown relative to native code or Cranelift. CoreMark score (higher is better), Pulley vs Cranelift vs Wasmi 2.0: 2491.07 vs 38968.62 vs 5539.65 on Apple M4 Pro, 1139.79 vs 23011.42 vs 1839.47 on AMD EPYC. Execution geometric mean over 21 tests, Pulley 16.1x (M4 Pro) and 20.6x (EPYC) slower than Cranelift and 2.9x and 2.2x slower than Wasmi, faster than Wasmi on 1 of 42 test runs (derived from page data). Startup (compile and instantiate) geometric mean over 7 modules, 1.1x slower than Cranelift and 52x (M4 Pro) and 46x (EPYC) slower than Wasmi eager; ffmpeg 8553 ms vs 7749 ms (Cranelift) vs 169 ms (Wasmi) on M4 Pro (derived from page data) |
| **Workload** | wasmi-benchmarks: 21 execute tests (fibonacci, sort, prime sieve, matrix multiply, nbody, argon2, keccak, JSON parse, regex, compression and others), 7 startup tests compiling and instantiating modules from erc20 to ffmpeg and SpiderMonkey, and CoreMark; Pulley is Wasmtime configured with target pulley64. |
| **Metric** | time (criterion typical estimate); CoreMark score |
| **Hardware** | Apple M4 Pro; AMD EPYC 7763 |
| **Toolchain** | cargo bench profile with lto = "fat", codegen-units = 1; Wasmtime 47.0.0 with default-features off plus the pulley and cranelift features; Wasmi 2.0.0-beta.10; rustc version not stated |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | any host Wasmtime builds on, including targets Cranelift has no native backend for (32-bit, big-endian) |
| **Install** | Wasmtime with the pulley feature and Config::target("pulley64"), or wasmtime run --target pulley64 |
| **Links** | [repository](https://github.com/bytecodealliance/wasmtime) · [documentation](https://docs.wasmtime.dev/examples-pulley.html) · [benchmark](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json) |

## Verdict

Pulley calls itself a fast interpreter and Wasmtime's docs expect a ~10x slowdown against Cranelift. In the 2026 wasmi-benchmarks run it was 16x (M4 Pro) and 21x (EPYC) slower than Cranelift by execution geometric mean, and 2.9x and 2.2x slower than Wasmi, losing to Wasmi on 41 of 42 test runs; startup was slightly slower than Cranelift's and about 50x slower than Wasmi's, because Pulley bytecode is produced by Cranelift.

**Why tier B:** Public benchmark code and raw criterion output with the CPUs and build profile stated, independent of Pulley's authors but run by Wasmi's author; rustc version not stated.

## Use it when

- You need Wasmtime's API, feature set and sandboxing on a host Cranelift cannot target, such as 32-bit or big-endian platforms.
- You can compile modules ahead of time to Pulley bytecode and only load them on the device, so the Cranelift compile cost is paid elsewhere.

## Skip it when

- Cranelift supports your host: native code was 16x-21x faster to execute at about the same startup cost.
- You want a fast interpreter: Wasmi 2.0 executed 2.2x-2.9x faster and started about 50x faster because it translates Wasm without an optimizing compiler.
- Startup latency of untrusted modules matters: Pulley bytecode comes from Cranelift, which the docs say takes about as long as compiling to native code.

## How it is fast

Cranelift compiles Wasm to Pulley's own register-based bytecode, so the interpreter runs optimized code rather than raw Wasm. The encoding is variable-length with one-byte opcodes for common instructions, handlers decode operands in place without building an instruction enum, there is a single branch per opcode (no sub-opcodes), and super-instructions fuse common operation sequences to cut dispatch overhead.

## What it costs

- Needs Cranelift (in-process or ahead of time) to produce bytecode, so it does not shrink compile cost the way a Wasm-direct interpreter does.
- Bytecode is target-specific (pulley32, pulley64 and big-endian variants) and must match the host.

## Problems with the evidence

- The suite is run and configured by Wasmi's author, a competitor; Wasmtime is built with default-features off, which drops parallel compilation and slows its startup on multi-core machines.
- Measured with Wasmtime 47 and Wasmi 2.0.0-beta.10; Wasmtime is now at 51, and Pulley has been getting optimizations release by release.
- Ten criterion samples per test and no rustc version stated; the geometric means are computed here from the published typical estimates.
- Pulley's README says it does not aim to be the fastest interpreter in the world, so the "fast" claim is relative to a naive interpreter, not to Wasmi.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Pulley is a portable bytecode and fast interpreter for use in Wasmtime.
>
> — [github.com/bytecodealliance/wasmtime/blob/1c1d240c14b4751b1eb057416…](https://github.com/bytecodealliance/wasmtime/blob/1c1d240c14b4751b1eb0574163919a8745177428/pulley/README.md)

> Pulley is not intended to be a simple reference interpreter, support dynamically switching to just-in-time compiled code, or even to be the very fastest interpreter in the world.
>
> — [github.com/bytecodealliance/wasmtime/blob/1c1d240c14b4751b1eb057416…](https://github.com/bytecodealliance/wasmtime/blob/1c1d240c14b4751b1eb0574163919a8745177428/pulley/README.md)

> We lean into defining super-instructions (sometimes called "macro ops") that perform the work of multiple operations in a single instruction.
>
> — [github.com/bytecodealliance/wasmtime/blob/1c1d240c14b4751b1eb057416…](https://github.com/bytecodealliance/wasmtime/blob/1c1d240c14b4751b1eb0574163919a8745177428/pulley/README.md)

> While the design of Pulley is optimized for speed you should still expect a ~10x order-of-magnitude slowdown relative to native code or Cranelift.
>
> — [docs.wasmtime.dev/examples-pulley.html](https://docs.wasmtime.dev/examples-pulley.html)

> Compiling WebAssembly to Pulley bytecode should be expected to take about the same time as compiling to native platforms.
>
> — [docs.wasmtime.dev/examples-pulley.html](https://docs.wasmtime.dev/examples-pulley.html)

> "wasmi-v2.eager.checked": 5539.65478515625,   "wasmtime.cranelift": 38968.62890625,   "wasmtime.pulley": 2491.07373046875,
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/coremark.json)

> "wasmi-v2.eager.checked": 1839.47509765625,   "wasmtime.cranelift": 23011.4296875,   "wasmtime.pulley": 1139.7960205078125,
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/coremark.json)

> "id":"startup/ffmpeg/wasmtime.pulley","report_directory":"target/criterion/reports/startup_ffmpeg/wasmtime.pulley"
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"execute/nbody/wasmtime.pulley/400"
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/apple-m4-pro/criterion.json)

> "id":"execute/json-parse/wasmtime.pulley/1727205"
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/data/amd-epyc-7763/criterion.json)

> config.target("pulley64").unwrap();
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/lib.rs)

> pulley = ["wasmtime/pulley", "wasmtime/cranelift"]
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/Cargo.toml)

> version = "47.0.0" default-features = false
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmtime/Cargo.toml)

> wasmi = { package = "wasmi", version = "2.0.0-beta.10", default-features = false, features = ["auto-dispatch", "validate"] }
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/runtimes/wasmi-v2/Cargo.toml)

> [profile.bench] # debug = true lto = "fat" codegen-units = 1
>
> — [github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db66815…](https://github.com/wasmi-labs/wasmi-benchmarks/blob/b361a36b09340781db6681582804e0e61f35f9af/Cargo.toml)

</details>
