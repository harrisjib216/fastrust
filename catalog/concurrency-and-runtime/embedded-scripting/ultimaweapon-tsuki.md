# Tsuki (Lua 5.4 ported to Rust, with a Cranelift JIT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust port of Lua 5.4: the interpreter is 22-40% slower than C Lua on Linux and macOS; a beta JIT is 38-63% faster on one small benchmark.

| | |
|---|---|
| **Beats** | mlua 0.11 with vendored PUC Lua 5.4 |
| **Claimed result** | Interpreter vs Lua: about 40% slower on Linux, 22% slower on macOS, 6% faster on Windows. JIT (beta) vs Lua: 38% faster on AMD Ryzen 5 5600G, 63% faster on Apple M1. Async call vs mlua: 2.6x faster with no suspend, 2.3x with 1, 1.8x with 8 (interpreter); 3x, 2.5x, 2.1x (JIT) |
| **Workload** | fannkuch-redux in Lua with n = 6, called from Rust in a Criterion loop; an async Rust function called from Lua with 0-8 Tokio yields |
| **Metric** | Criterion time per call |
| **Hardware** | AMD Ryzen 5 5600G and Apple M1 (JIT figures); unstated for the interpreter figures |
| **OS** | Linux, macOS and Windows |
| **Last commit** | 2026-11-24 |
| **Platforms** | Any Rust target, no_std with alloc; wasm32 (playground) |
| **Install** | cargo add tsuki |
| **Links** | [repository](https://github.com/ultimaweapon/tsuki) · [documentation](https://docs.rs/tsuki) · [benchmark](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/README.md) |

## Verdict

By its own README the Tsuki interpreter is about 40% slower than Lua on Linux and 22% slower on macOS, and only 6% faster on Windows. The beta JIT is 38-63% faster than Lua, and async calls from Rust are 1.8-3x cheaper than mlua's, but the CPU-bound figure comes from a single Criterion benchmark (fannkuch-redux with n = 6), and the README gives percentages without the underlying times.

**Why tier C:** First-party; the Criterion bench against mlua is in the repository, but the README reports only rounded percentages, CPUs only for the JIT numbers, and no rustc version.

## Use it when

- Embedding Lua in a Rust program that calls many async Rust functions from scripts
- You need Lua without a C compiler, including no_std or wasm targets

## Skip it when

- CPU-bound scripts on Linux or macOS without the beta JIT: C Lua through mlua was faster
- You need LuaJIT-level speed, or untrusted scripts with memory and time limits

## How it is fast

The C2Rust-derived VM is slower than C Lua's computed-goto dispatch; the optional JIT compiles Lua functions with Cranelift, and async Rust functions are called without mlua's coroutine and FFI machinery.

## What it costs

- No binary chunks; types are not Send or Sync

## Problems with the evidence

- Percentages only; no raw timings
- The CPU benchmark is one tiny fannkuch-redux run
- JIT is beta; parts of the standard library are missing

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Tsuki is slower than Lua about 40% on Linux, 22% on macOS and faster than Lua about 6% on Windows.
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/README.md)

> A call to async function without any suspend on Tsuki is faster than mlua about 2.6x. For 1 suspend Tsuki it faster about 2.3x. For 8 suspend Tsuki is faster about 1.8x.
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/README.md)

> Tsuki is faster than Lua about 38% on AMD Ryzen 5 5600G and 63% on Apple M1. The performance improved from interpreter is almost 2x.
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/README.md)

> A call to async function without any suspend on Tsuki is faster than mlua about 3x. For 1 suspend Tsuki it faster about 2.5x. For 8 suspend Tsuki is faster about 2.1x.
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/README.md)

> JIT is a beta feature. Use at your own risk.
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/README.md)

> Some functions on Lua standard library are still missing.
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/README.md)

> g.bench_function("tsuki", |b| b.iter(|| td.call::<()>(f.deref(), 6).unwrap()));
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/benches/lua.rs)

> g.bench_function("mlua", |b| b.iter(|| f.call::<()>(6).unwrap()));
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/benches/lua.rs)

> mlua = { version = "0.11.3", features = ["async", "lua54", "vendored"] }
>
> — [github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f84…](https://github.com/ultimaweapon/tsuki/blob/99bade0c733aae532656c2f6d2a94f845dc84ed2/Cargo.toml)

</details>
