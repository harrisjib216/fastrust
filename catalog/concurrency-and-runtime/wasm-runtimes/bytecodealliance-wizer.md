# Wizer (WebAssembly pre-initializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 WITH LLVM-exception` · 🟢 active

> Snapshots a Wasm module after its initialization function runs, so startup skips that work; 1.35x to 6x faster instantiation in its two 2020 benchmarks.

| | |
|---|---|
| **Beats** | Instantiating the same Wasm module in Wasmtime and running its initialization (regex compilation, YAML parsing) at startup |
| **Claimed result** | regex: 248.85 us without Wizer vs 183.99 us with Wizer (1.35x faster); UAP (user-agent parsing): 98.297 ms vs 16.385 ms (6.00x faster). |
| **Workload** | Criterion: instantiate a module in Wasmtime 0.21 with WASI and call its run function once. The control module runs its initializer on that call (compile the regex ^1\d*$, or parse the uap-core regexes.yaml and build a RegexSet); the Wizer module was snapshotted after the initializer ran. |
| **Metric** | time per instantiate-and-first-call |
| **Toolchain** | Wasmtime 0.21.0, criterion 0.3.3; rustc not stated |
| **Measured** | 2020-12 |
| **Last commit** | 2026-03-10 |
| **Platforms** | Any WebAssembly module that exports an initialization function and imports no globals, tables or memories; the tool runs wherever Wasmtime does |
| **Install** | cargo install wizer --all-features (now also wasmtime wizer) |
| **Links** | [repository](https://github.com/bytecodealliance/wizer) · [documentation](https://docs.rs/wizer) · [benchmark](https://github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f6b280f6c37db/README.md) |

## Verdict

In the author's two Criterion benchmarks from December 2020, snapshotting the initialized state cut instantiate-plus-first-call time from 98.297 ms to 16.385 ms (6.00x) for a user-agent parser that builds a RegexSet from a YAML file, and from 248.85 us to 183.99 us (1.35x) for a single small regex. The gain is the initialization work removed, so it scales with how much work a module does before it is ready; the numbers are on Wasmtime 0.21 with no machine stated, and the benchmarks were removed when development moved into Wasmtime.

**Why tier B:** The README numbers are first-party, with the Criterion harness then in the repository but no hardware or rustc version, and those benchmark sources are gone; an independent 2023 KTH master's thesis measured the same startup claim over several sample programs and reported a two- to six-fold reduction with ahead-of-time compilation and a slowdown without it.

## Use it when

- A Wasm module does substantial deterministic setup (parsing embedded data, compiling regexes, building tables) on every instantiation, for example per-request instances in serverless or edge runtimes
- Cold-start latency matters more than module size

## Skip it when

- Initialization is cheap: the single-regex case gained only 1.35x
- The module is shipped over the network and its size matters: the snapshot can grow the Data section
- The module imports globals, tables or memories, or relies on reference types, which Wizer does not support

## How it is fast

Wizer instantiates the module, calls its wizer.initialize export, and writes the resulting linear memory and globals back out as data segments of a new module. Instantiating the new module just copies those segments in, so work such as parsing and regex compilation is done once at build time instead of on every cold start.

## What it costs

- Larger modules, since initialized heap state becomes data segments
- Initialization must be deterministic and must not depend on the runtime environment, because it runs at build time

## Problems with the evidence

- Both benchmarks are from December 2020 on Wasmtime 0.21; instantiation in Wasmtime has changed a great deal since (copy-on-write memory images, pooling allocation)
- Only two author-chosen workloads, with no hardware stated
- The README still links benches/ directories that were deleted when the source of truth moved to Wasmtime
- An independent 2023 KTH master's thesis by William Stackenäs measured startup (critical path to interactive, in CPU cycles, via an extension of Bytecode Alliance's Sightglass harness) for several sample programs with and without Wizer: when the module is compiled ahead of time, Wizer cut startup by a factor of two to six depending on how the program initializes, but when it cannot be precompiled to native code, pre-initialization made startup slower; only the abstract was reachable, not the per-program figures.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> initial benchmarking shows between 1.35 to 6.00 times faster instantiation and initialization with Wizer, depending on the workload:
>
> — [github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f…](https://github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f6b280f6c37db/README.md)

> | [`regex`][regex-bench] | 248.85 us     | 183.99 us  | **1.35x faster** |
>
> — [github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f…](https://github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f6b280f6c37db/README.md)

> | [UAP][uap-bench]       | 98.297 ms     | 16.385 ms  | **6.00x faster** |
>
> — [github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f…](https://github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f6b280f6c37db/README.md)

> Not every program will see an improvement to instantiation and start up latency. For example, Wizer will often increase the size of the Wasm module's `Data` section, which could negatively impact network transfer times on the Web.
>
> — [github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f…](https://github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f6b280f6c37db/README.md)

> > **Note**: Development of Wizer has moved upstream into the [Wasmtime > repository](https://github.com/bytecodealliance/wasmtime).
>
> — [github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f…](https://github.com/bytecodealliance/wizer/blob/61301504fd49c18ddd61c672231f6b280f6c37db/README.md)

> let instance = linker.instantiate(module).unwrap();
>
> — [github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ff…](https://github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ffcceaaa626bf5/benches/uap.rs)

> group.bench_function("control", |b| {
>
> — [github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ff…](https://github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ffcceaaa626bf5/benches/uap.rs)

> let uap_yaml = include_str!("../uap-core/regexes.yaml");
>
> — [github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ff…](https://github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ffcceaaa626bf5/benches/uap-bench/src/lib.rs)

> #[cfg(not(feature = "wizer"))]     init();
>
> — [github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ff…](https://github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ffcceaaa626bf5/benches/uap-bench/src/lib.rs)

> REGEX = Some(Regex::new(r"^1\d*$").unwrap());
>
> — [github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ff…](https://github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ffcceaaa626bf5/benches/regex-bench/src/lib.rs)

> wasmtime = "0.21.0"
>
> — [github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ff…](https://github.com/bytecodealliance/wizer/blob/26040342eea3f283557913cb26ffcceaaa626bf5/Cargo.toml)

> Detta är en Master-uppsats från KTH/Skolan för elektroteknik och datavetenskap (EECS)
>
> — [uppsatser.se/uppsats/9dd7b7d915/](https://www.uppsatser.se/uppsats/9dd7b7d915/)

> Results are obtained by compiling a number of sample software down to Wasm, measuring their CPTI in terms of elapsed CPU cycles both without and with pre-initialization using Wizer, and comparing them.
>
> — [uppsatser.se/uppsats/9dd7b7d915/](https://www.uppsatser.se/uppsats/9dd7b7d915/)

> The results show that pre-initialization using Wizer increases the CPTI if the Wasm module cannot be compiled to native CPU instructions in advance. However, if compilation can be done in advance, Wizer is able to reduce the CPTI of a Wasm module by a factor of between two to six times, depending on how it is initialized.
>
> — [uppsatser.se/uppsats/9dd7b7d915/](https://www.uppsatser.se/uppsats/9dd7b7d915/)

</details>
