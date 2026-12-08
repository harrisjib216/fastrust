# Roto (statically typed, Cranelift-JIT scripting language)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Statically typed scripting language JIT-compiled with Cranelift; sorted Rust objects 1.28x faster than Lua 5.5 via mlua but level with Luau's JIT (one chart-only run).

| | |
|---|---|
| **Beats** | Lua through mlua 0.12.2: vendored Lua 5.5, and Luau with its JIT backend, in script-bench-rs's October 2026 run |
| **Claimed result** | README: 'fast, safe and easy to use', scripts 'JIT compiled to machine code with cranelift'; no numbers of its own. script-bench-rs chart (2026-10-03, roto 0.12.0, mlua 0.12.2, Apple M5 Max, rustc 1.99.0), time to build and quicksort 10,000 Rust objects read from the bar labels: roto 12.04 ms vs mlua Lua 5.5 15.47 ms (1.28x faster) and mlua Luau JIT 11.82 ms (1.02x slower), rquickjs 36.38 ms, koto 49.33 ms, boa 79.99 ms, rhai 112.02 ms, and the same sort compiled from Rust to wasm in wasmi 7.04 ms and wasmtime 2.71 ms (derived from page data) |
| **Workload** | script-bench-rs: a script creates 10,000 RustData objects (Rust strings of 8 to 23 random hex characters, built through a registered constructor), quicksorts them in script with every comparison calling a registered Rust function, and returns the list; Criterion with 10 samples, the bar is cargo-criterion's typical estimate. Roto's script is type-checked and compiled once before timing, and swaps list elements with a native List.swap where the Lua script uses multiple assignment. |
| **Metric** | time |
| **Hardware** | Apple M5 Max |
| **OS** | macOS 27.0 |
| **Toolchain** | rustc 1.99.0, cargo criterion with a bench profile of opt-level 3, fat LTO and codegen-units 1; roto 0.12.0 with default features off; mlua 0.12.2 with the lua55 + vendored and luau-jit features |
| **Measured** | 2026-10-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Hosts where Cranelift can JIT-compile code (x86-64 and AArch64 among them); MSRV 1.96 |
| **Install** | cargo add roto |
| **Links** | [repository](https://codeberg.org/NLnetLabs/roto) · [documentation](https://docs.rs/roto) · [benchmark](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md) |

## Verdict

Roto's README says it is fast because scripts are JIT compiled with Cranelift, and publishes no numbers. The one published comparison, script-bench-rs's October 2026 run with Roto 0.12.0, has it sorting 10,000 Rust objects in 12.04 ms against 15.47 ms for Lua 5.5 through mlua, 1.28x faster, but level with Luau's JIT backend in the same crate (11.82 ms, 2% faster than Roto), and well behind wasmtime and wasmi running the same sort compiled from Rust. It is the fastest of the scripting languages there other than Luau, not faster than the best mlua backend.

**Why tier D:** A single run whose results exist only as a chart image, in a suite written by mlua's author (Roto's script was contributed and later tuned by Roto's developers). The code, rustc version, machine and bench profile are public, but no number is in text.

## Use it when

- Scripts are small filters or rules called very often, where static types and native code pay off (it was built for the Rotonda BGP engine's filters)
- You want type errors reported when a script is loaded rather than when it runs
- You want Luau-level speed on this kind of workload without linking a C or C++ library

## Skip it when

- You want a general-purpose dynamic language with an established ecosystem: Luau through mlua was as fast on the same benchmark
- Your target cannot run JIT-compiled code, such as wasm32
- Your host types are not Clone or Copy and you don't want to wrap them in Rc or Arc

## How it is fast

Scripts are type-checked and compiled to native code with Cranelift before they run, so loops, arithmetic and calls into registered Rust functions execute as machine code on statically known types, without the per-operation type dispatch of a dynamic interpreter such as Lua 5.5 or Rhai. Compilation happens once at load time, and scripts can be recompiled for hot reloading.

## What it costs

- Pulls in Cranelift, which adds build time and binary size
- Statically typed and deliberately small; registered Rust types must be Clone or Copy, and generic types cannot be registered
- Pre-1.0, with breaking changes between minor versions

## Problems with the evidence

- One run, published only as a PNG bar chart in a suite written by mlua's author; the figures here are the chart's printed labels, from 10 samples
- The Roto script was contributed by Roto's developers, who later made list swap a native function; the Lua script swaps by multiple assignment and the Rhai and JavaScript scripts with script-defined functions, so the scripts are not identical
- Roto's charset in the script has 15 characters (it lacks '9') against 16 in the Lua script, a small difference in the generated strings
- Roto 0.12.0 was measured; 0.14.0 is current and has no published numbers
- Compile time is excluded from the timing: the cost of Cranelift compilation, which a script run once would pay, is not measured
- The 2% gap to Luau's JIT backend comes from one run of 10 samples with no published variance, too small to call either way

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Roto is an embedded scripting language for Rust applications that is fast, safe and easy to use.
>
> — [github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf…](https://github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf31f5/README.md)

> Scripts are **JIT compiled** to machine code with [cranelift] before they are   executed. This means that they run quickly and introduce minimal latency into   your system.
>
> — [github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf…](https://github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf31f5/README.md)

> All registered Rust types must implement `Clone` or `Copy`.
>
> — [github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf…](https://github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf31f5/README.md)

> license = "BSD-3-Clause" rust-version = "1.96"
>
> — [github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf…](https://github.com/NLnetLabs/roto/blob/088a436ee9e17e0b63fd182728e89594d0cf31f5/Cargo.toml)

> | OS | macOS 27.0, Apple M5 Max | | rustc | v1.99.0 |
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> | mlua | v0.12.2 | | rhai | v1.26.1 | | roto | v0.12.0 |
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> !Sort Rust objects
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> mlua_lua55 = ["mlua/lua55", "mlua/vendored"] mlua_luau = ["mlua/luau-jit"]
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> roto = { version = "0.12.0", optional = true, default-features = false }
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> const CHARSET: String = "012345678abcdef";
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/scripts/sort_userdata.roto)

> arr.swap(lo, j);
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/scripts/sort_userdata.roto)

> arr[i], arr[j] = arr[j], arr[i]
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/scripts/sort_userdata.lua)

> let mut compiled = runtime.compile("scripts/sort_userdata.roto")?;
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/src/roto.rs)

> config = Criterion::default().sample_size(10);
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/benches/roto.rs)

> [Benchmarks]: https://github.com/khvzak/script-bench-rs
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/README.md)

> authors = ["Aleksandr Orlenko
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/Cargo.toml)

</details>
