# Luau through mlua (luau and luau-jit features)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `C++` · `MIT` · 🟢 active

> Roblox's Lua 5.1 derivative, embedded through mlua; sorted Rust objects 1.3x faster than Lua 5.5 and 1.6x to 2x faster than Lua 5.4 in mlua author's benchmark.

| | |
|---|---|
| **Beats** | PUC Lua through mlua with vendored sources: Lua 5.5 with mlua 0.12.2 in script-bench-rs's October 2026 run (0.12.0-rc.2 in June 2026), Lua 5.4 with mlua 0.11.4 and 0.10.5 in the October and June 2025 runs. Luau's own performance page compares it with Lua 5.x and the LuaJIT interpreter in words only. |
| **Claimed result** | Luau performance page: 'noticeably faster than Lua 5.x' (no figures), can 'match the performance of LuaJIT interpreter' on some workloads, and its paged sweeper is 2-3x faster than the linked-list sweeping in Lua/LuaJIT; script-bench-rs October 2026 run (Apple M5 Max), time to build and quicksort 10,000 Rust objects: mlua_luau 11.82 ms vs 15.47 ms for Lua 5.5 through mlua, 1.31x faster (derived from page data: chart bar labels); June 2026 run (M5 Max): 11.94 ms vs 15.72 ms for Lua 5.5, 1.32x (derived from page data); October 2025 run (M3 Pro): 15.58 ms vs 25.27 ms for Lua 5.4, 1.62x (derived from page data); June 2025 run (m6i.16xlarge): 24.55 ms vs 47.96 ms for Lua 5.4, 1.95x (derived from page data) |
| **Workload** | script-bench-rs 'Sort Rust objects': a Lua script creates 10,000 RustData userdata values (Rust Rc<str> of random hex characters, built through a registered constructor), quicksorts them in script with every comparison going through the userdata's __lt metamethod into Rust, and returns the table; Criterion via cargo criterion, the bar is the typical estimate. The same .lua script runs on both engines; the Luau build enables sandbox mode, namecall, the JIT inliner and compiler optimization level 2, and the Lua 5.5 build gets a Rust-backed table.create. |
| **Metric** | time |
| **Hardware** | Apple M5 Max (October and June 2026 runs); Apple M3 Pro (October 2025); AWS m6i.16xlarge (June 2025) |
| **OS** | macOS 27.0 (October 2026), macOS 26.5 (June 2026), macOS 15.7 (October 2025), Ubuntu 25.04 (June 2025) |
| **Toolchain** | rustc 1.99.0, 1.96.0, 1.90.0 and 1.87.0 for the four runs; bench profile opt-level 3, fat LTO, codegen-units 1; mlua features luau-jit for Luau and lua55/lua54 plus vendored for PUC Lua |
| **Measured** | 2026-10-03 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Luau builds wherever mlua's vendored C++ build works, including wasm32; native codegen (luau-jit) covers x86-64 and AArch64 only and falls back to the interpreter elsewhere |
| **Install** | cargo add mlua --features luau-jit (or --features luau for the interpreter only) |
| **Links** | [repository](https://github.com/luau-lang/luau) · [documentation](https://docs.rs/mlua) · [benchmark](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md) |

## Verdict

Luau says its interpreter is 'noticeably faster than Lua 5.x' without publishing numbers. script-bench-rs, written by mlua's author, agrees in direction: in all four runs from June 2025 to October 2026, Luau through mlua (with codegen, the inliner and -O2) sorted 10,000 Rust objects faster than PUC Lua through mlua. The gap was 1.95x against Lua 5.4 in June 2025 and has shrunk to 1.31x against Lua 5.5 in October 2026 (read from chart labels). An independent September 2026 table from the author of the competing ulua reimplementation isolates the interpreter: Luau through mlua beats Lua 5.4 by geometric mean (1.02 vs 1.17, relative to ulua) but is slower on 6 of the 9 published benchmarks, with the lead coming from table sorting and coroutines (derived from page data).

**Why tier B:** Luau's own claim is qualitative. One independent text table, by the author of the competing ulua reimplementation, times Luau's interpreter through mlua against Lua 5.4 on nine benchmarks with the machine and method stated; the other numbers are bar labels from script-bench-rs, written by mlua's author, whose Luau side runs native codegen with -O2.

## Use it when

- You embed Lua through mlua and scripts do real work in the VM, so a faster interpreter shows
- You want a sandbox: Luau's sandbox mode, which the faster benchmark configuration also uses, is built for untrusted scripts
- Your scripts are Lua 5.1-compatible, or you can adopt Luau's gradual types

## Skip it when

- You need Lua 5.4/5.5 language features such as goto or to-be-closed variables; Luau derives from Lua 5.1
- Script time is dominated by your Rust callbacks rather than by the VM
- You cannot ship a C++ toolchain in the build; Luau is vendored as C++ source

## How it is fast

Luau's interpreter uses a redesigned bytecode and a dispatch loop tuned for Clang and MSVC; a multi-pass compiler that does constant folding, 'imports' (resolving global chains such as math.max at load time) and, at -O2, inlining and loop unrolling; inline caches for table field lookups; fastcall paths for builtins; immutable-upvalue capture by value; and a custom allocator with a paged GC sweeper. The luau-jit feature adds native code generation for x86-64 and AArch64. mlua's Luau mode also supports __namecall, which skips a table lookup on method calls.

## What it costs

- Language is Lua 5.1 plus Luau extensions, not Lua 5.4/5.5
- Adds a C++ build of Luau (plus the codegen backend with luau-jit) to the build
- Some Luau optimizations are switched off when scripts use getfenv, setfenv or loadstring
- -O2 inlining makes function calls and loops less observable to debug.traceback and debug info

## Problems with the evidence

- Luau publishes no numbers against Lua 5.x on its performance page; every figure here is from one workload in script-bench-rs
- script-bench-rs is written and run by mlua's author and publishes only PNG bar charts; the figures are the printed bar labels
- The Luau configuration runs native codegen with the inliner, compiler optimization level 2, sandbox mode and namecall, so it measures that whole setup, not Luau's interpreter alone
- The workload is dominated by calls from script into Rust comparison metamethods
- The four runs used different machines, Lua versions (5.4 then 5.5) and mlua versions, so only the ratio within a run compares; the gap narrowed from 1.95x to 1.31x as Lua moved to 5.5
- The June 2026 README text still says 'Lua 5.4 and Luau' while its Cargo.toml and chart use Lua 5.5
- No LuaJIT run is published in this suite
- The ulua comparison (forum post by its author, September 2026, Apple M2 Max, medians in ms) is by a competing reimplementation of Luau: mlua/luau's interpreter took 92.6 ms on recursive fib against 74.9 ms for Lua 5.4 and 93.5 vs 56.2 ms on mandel, but 66.9 vs 241.1 ms on tablesort; the post does not say how Lua 5.4 was embedded.

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-10</summary>

> Due to a better bytecode design and more efficient dispatch loop it's noticeably faster than Lua 5.x (including Lua 5.4 which made some of the changes similar to Luau, but doesn't come close).
>
> — [luau.org/performance/](https://luau.org/performance/)

> On some workloads it can match the performance of LuaJIT interpreter which is written in highly specialized assembly.
>
> — [luau.org/performance/](https://luau.org/performance/)

> Compared to linked list based sweeping that Lua/LuaJIT implement, paged sweeper is 2-3x faster, and saves 16 bytes per object on 64-bit platforms.
>
> — [luau.org/performance/](https://luau.org/performance/)

> the bytecode compiler implements additional optimizations when optimization level 2 is enabled
>
> — [luau.org/performance/](https://luau.org/performance/)

> `mlua` supports Lua 5.5, 5.4, 5.3, 5.2, 5.1 (including LuaJIT) and [Luau]
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/README.md)

> * `luau-jit`: enable [Luau] support with JIT backend.
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/README.md)

> | OS | macOS 27.0, Apple M5 Max | | rustc | v1.99.0 |
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> | mlua | v0.12.2 |
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> !Sort Rust objects
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> mlua_lua55 = ["mlua/lua55", "mlua/vendored"] mlua_luau = ["mlua/luau-jit"]
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> authors = ["Aleksandr Orlenko
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> lua.sandbox(true)?;         lua.set_jit_options(mlua::state::JitOptions::new().inliner(true));         lua.set_compiler(mlua::chunk::Compiler::new().set_optimization_level(2));
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/src/mlua.rs)

> registry.add_meta_method(MetaMethod::Lt, |_, this, rhs: UserDataRef<Self>| {
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/src/mlua.rs)

> | OS       | MacOS 26.5 M5 Max             | | rustc    | v1.96.0                       |
>
> — [github.com/khvzak/script-bench-rs/blob/daec17efad57cf611e6ff510fe72…](https://github.com/khvzak/script-bench-rs/blob/daec17efad57cf611e6ff510fe722a4bab7bf2b5/README.md)

> mlua_lua55 = ["mlua/lua55", "mlua/vendored"]
>
> — [github.com/khvzak/script-bench-rs/blob/daec17efad57cf611e6ff510fe72…](https://github.com/khvzak/script-bench-rs/blob/daec17efad57cf611e6ff510fe722a4bab7bf2b5/Cargo.toml)

> | OS       | MacOS 15.7 M3 Pro             | | rustc    | v1.90.0                       |
>
> — [github.com/khvzak/script-bench-rs/blob/d94835d89de96f5f35639f535141…](https://github.com/khvzak/script-bench-rs/blob/d94835d89de96f5f35639f5351411a39b7a5dc59/README.md)

> | mlua     | v0.11.4                       |
>
> — [github.com/khvzak/script-bench-rs/blob/d94835d89de96f5f35639f535141…](https://github.com/khvzak/script-bench-rs/blob/d94835d89de96f5f35639f5351411a39b7a5dc59/README.md)

> mlua_lua54 = ["mlua/lua54", "mlua/vendored"] mlua_luau = ["mlua/luau-jit"]
>
> — [github.com/khvzak/script-bench-rs/blob/d94835d89de96f5f35639f535141…](https://github.com/khvzak/script-bench-rs/blob/d94835d89de96f5f35639f5351411a39b7a5dc59/Cargo.toml)

> | OS       | Ubuntu 25.04, m6i.16xlarge    | | rustc    | v1.87.0                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> | mlua     | v0.10.5                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> benchmarks were evaluated using a pure-Rust in-memory test runner on Apple Silicon (Apple M2 Max, arm64)
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> Benchmark Case ulua (Rust Interp) mlua/luau (C++ Interp) ulua (JIT) mlua/luau (C++ JIT) LuaJIT (JIT) Lua 5.4
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> Geometric Mean Ratio (vs ulua) 1.0 (baseline) 1.02 0.52 0.57 0.16 1.17
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> fib (call stack recursion) 83.7 92.6 35.2 34.8 8.4 74.9
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> tablesort (quicksort closure) 64.5 66.9 63.8 67.4 115.2 241.1
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> mandel (floating point loop) 93.2 93.5 25.4 23.3 11.0 56.2
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> In pure interpretation mode, ulua matches official C++ Luau throughput (1.0 vs 1.02 GeoMean) and is approximately 17% faster than PUC Lua 5.4.
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

</details>
