# Mun (AOT-compiled, hot-reloadable scripting language)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Statically typed, LLVM-compiled, hot-reloadable scripting language; a 2020 chart put it near Rust and about 2.2x faster than LuaJIT on a biased loop benchmark.

| | |
|---|---|
| **Beats** | LuaJIT through mlua 0.2 (vendored, luajit feature) in Mun's own March 2020 Criterion benchmarks, alongside plain Rust and Wasm on Wasmer 0.16. There is no published comparison with PUC Lua 5.4/5.5, the category default. |
| **Claimed result** | Mun's March progress blog post: 'performance comparable to Rust', and Rust's empty call takes around 675 ps; fibonacci(8000) read from the SVG chart: about 4.7 µs for Mun, 4.4 µs for Rust, 10.3 µs for LuaJIT (Mun 2.2x faster) and 16.7 µs for Wasm on Wasmer (derived from page data); fibonacci(100): about 0.08 µs for Mun vs 0.9 µs for LuaJIT (derived from page data); empty-function call: about 0.03 µs for Mun, 0.33 µs for Wasm and 0.72 µs for LuaJIT (derived from page data) |
| **Workload** | Criterion benchmarks in mun_runtime: (1) 'empty', calling from Rust a script function that returns its integer argument; (2) 'fibonacci', calling a script function that computes the n-th Fibonacci number with an iterative loop, for n = 100, 200, 500, 1000, 4000 and 8000. Mun is compiled ahead of time with OptimizationLevel::Aggressive; the Lua scripts run on LuaJIT through mlua 0.2, and each timed Lua iteration also fetches the function from the globals table. |
| **Metric** | time |
| **Hardware** | Intel Core i7-6700HQ @ 2.6 GHz, 16 GB DDR4 |
| **Measured** | 2020-04-02 |
| **Last commit** | 2026-10-02 |
| **Platforms** | Windows, macOS and Linux hosts; the compiler needs LLVM, and compiled Mun libraries are loaded by mun_runtime |
| **Install** | cargo add mun_runtime (scripts are compiled separately with the mun CLI) |
| **Links** | [repository](https://github.com/mun-lang/mun) · [documentation](https://docs.mun-lang.org) · [benchmark](https://mun-lang.org/blog/2020/04/02/this-month-march/) |

## Verdict

Mun's README promises 'the best possible performance' from LLVM AOT compilation. The only numbers are a March 2020 blog chart: on an iterative Fibonacci(8000) Mun was close to Rust and about 2.2x faster than LuaJIT, and an empty call cost about 0.03 µs against 0.72 µs for LuaJIT (read from the SVG charts). But the Lua script assigns to globals instead of locals, and the harness looks up the Lua function in the globals table inside every timed iteration, both of which inflate LuaJIT's time. The numbers are six years old and there has been no newer run.

**Why tier D:** First-party; the numbers exist only as SVG chart points in a 2020 blog post. The CPU is stated and the benchmark code is in the repository, but the rustc version is not stated and the Lua side of the harness is unfair.

## Use it when

- You want hot-reloadable game or simulation logic with statically typed, natively compiled scripts
- Script code is numeric and loop-heavy, where AOT compilation matters most

## Skip it when

- You need a mature, released ecosystem: the last crates.io release, 0.4.0, dates from December 2022
- You need to run untrusted scripts; Mun compiles to native code instead of running in a sandboxed VM
- You need to load source code at run time without an LLVM-based compile step

## How it is fast

Mun is statically typed and compiled ahead of time to native machine code by LLVM, so there is no interpreter or dynamic type dispatch at run time; the runtime loads the compiled shared library and calls functions through a dispatch table that hot reloading can swap. Calls from Rust go through a typed function lookup instead of pushing values onto a Lua stack.

## What it costs

- Scripts must be compiled with the Mun compiler (LLVM) before the runtime can load them
- Hot reloading adds a slight runtime overhead unless disabled for production builds
- Small, young language with far fewer libraries and users than Lua

## Problems with the evidence

- The only published numbers are from March 2020 (Mun 0.2 development) and exist only as SVG charts
- The Lua Fibonacci script assigns to globals (a, b, i, sum) rather than locals, which slows LuaJIT; the same script is still in the repository
- Every timed LuaJIT iteration also calls lua.globals().get("main") before the call, so call overhead includes a table lookup the Mun and Wasm arms do not pay
- The comparison is with LuaJIT, not PUC Lua 5.4/5.5 through mlua, the category default
- No rustc, LLVM or OS version is stated

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> The violin plot above compares function invocation overhead of embedded languages (Mun, LuaJIT, Wasm) with the raw performance of Rust by invoking an empty function that merely returns the input argument.
>
> — [mun-lang.org/blog/2020/04/02/this-month-march/](https://mun-lang.org/blog/2020/04/02/this-month-march/)

> Please note that Rust takes around 675 ps and is thus not visible on the above scale.
>
> — [mun-lang.org/blog/2020/04/02/this-month-march/](https://mun-lang.org/blog/2020/04/02/this-month-march/)

> The line chart below shows the mean measured time for each language as the input argument increases (100, 200, 500, 1000, 4000, 8000).
>
> — [mun-lang.org/blog/2020/04/02/this-month-march/](https://mun-lang.org/blog/2020/04/02/this-month-march/)

> Even at this early stage, Mun's dependence on LLVM as compiler backend allows us to achieve performance comparable to Rust.
>
> — [mun-lang.org/blog/2020/04/02/this-month-march/](https://mun-lang.org/blog/2020/04/02/this-month-march/)

> All benchmarks were run on an Intel(R) Core(TM) i7-6700HQ CPU @ 2.6 GHz with 16 GB DDR4 RAM.
>
> — [mun-lang.org/blog/2020/04/02/this-month-march/](https://mun-lang.org/blog/2020/04/02/this-month-march/)

> fibonacci: Comparision
>
> — [mun-lang.org/b0f9b6ebde6a0c0a4b908b0a40c2c7bc/fibonacci-lines.svg](https://mun-lang.org/b0f9b6ebde6a0c0a4b908b0a40c2c7bc/fibonacci-lines.svg)

> empty: Violin plot
>
> — [mun-lang.org/a0a51c1487face6dc51f5c37c44b8c78/empty-violin.svg](https://mun-lang.org/a0a51c1487face6dc51f5c37c44b8c78/empty-violin.svg)

> mlua = { package ="mlua", version="0.2", default-features = false, features=["vendored", "luajit"]  }
>
> — [github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d27…](https://github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d2774/crates/mun_runtime/Cargo.toml)

> let f: mlua::Function = lua.globals().get("main").unwrap();                 let _: i64 = f.call(*i).unwrap();
>
> — [github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d27…](https://github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d2774/crates/mun_runtime/benches/benchmarks.rs)

> a, b, i = 0,0,0
>
> — [github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d27…](https://github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d2774/crates/mun_runtime/benches/resources/fibonacci.lua)

> sum = a+b         a,b = b,sum
>
> — [github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d27…](https://github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d2774/crates/mun_runtime/benches/resources/fibonacci.lua)

> optimization_lvl: OptimizationLevel::Aggressive,
>
> — [github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d27…](https://github.com/mun-lang/mun/blob/4af343caea7c185eb973c1bb38ca0238d89d2774/crates/mun_runtime/benches/util/mod.rs)

> LLVM is used for compilation and optimization, guaranteeing the best   possible performance. Hot reloading does introduce a slight runtime overhead,   but it can be disabled for production builds to ensure the best possible   runtime performance.
>
> — [github.com/mun-lang/mun/blob/b90dfbd13ce79d677d6908aa3cf52038390f29…](https://github.com/mun-lang/mun/blob/b90dfbd13ce79d677d6908aa3cf52038390f29f8/README.md)

> a, b, i = 0,0,0
>
> — [github.com/mun-lang/mun/blob/b90dfbd13ce79d677d6908aa3cf52038390f29…](https://github.com/mun-lang/mun/blob/b90dfbd13ce79d677d6908aa3cf52038390f29f8/benches/benches/resources/fibonacci.lua)

> "max_version":"0.4.0"
>
> — [crates.io/api/v1/crates/mun_runtime](https://crates.io/api/v1/crates/mun_runtime)

</details>
