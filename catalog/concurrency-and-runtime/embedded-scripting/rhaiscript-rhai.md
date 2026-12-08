# Rhai (embedded scripting, AST interpreter and Grain bytecode VM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust scripting engine built for easy Rust integration; its own book puts it 2-3x slower than Python 3, and it sorted Rust objects 7.2x slower than Lua 5.5 via mlua.

| | |
|---|---|
| **Beats** | Lua through mlua: vendored Lua 5.5 with mlua 0.12.2, and Luau with its JIT backend, in script-bench-rs's October 2026 run (Lua 5.4 with mlua 0.10.5 in its June 2025 run). Rhai's own benchmarks compare it with Python 3 and V8 (Node.js), not with Lua. |
| **Claimed result** | Rhai book, run time on a 2.6GHz Linux VM, Rhai performance build / full build / Rhai Grain (performance build) / Python 3 / V8: Fibonacci 2.25s / 3.2s / 1.2s / 0.6s / 0.07s, 1M loop 0.13s / 0.2s / 0.05s / 0.08s / 0.05s, prime numbers 0.85s / 1.2s / 1.1s / 0.4s / 0.09s. Book: the AST interpreter is roughly 2-3x slower than Python 3 and Grain roughly 2x faster. README: 1 million iterations in 0.14 sec, Grain around 1.8-2x faster; performance features: around 15-20%. Grain vs the performance build is 1.9x faster on Fibonacci, 2.6x on the loop and 1.3x slower on primes (derived from page data); script-bench-rs chart (2026-10-03, rhai 1.26.1 with default features, mlua 0.12.2, Apple M5 Max, rustc 1.99.0), time to build and quicksort 10,000 Rust objects read from the bar labels: rhai 112.02 ms vs mlua Lua 5.5 15.47 ms (7.2x slower) and mlua Luau JIT 11.82 ms (9.5x slower), koto 49.33 ms, boa 79.99 ms (derived from page data); June 2025 chart (rhai 1.22.2, mlua 0.10.5, m6i.16xlarge): rhai 303.62 ms vs Lua 5.4 47.96 ms, 6.3x slower (derived from page data) |
| **Workload** | Rhai book: three scripts from the repository run start to finish, Fibonacci(28) computed five times by naive recursion (function calls), a counting loop of 1,000,000 iterations, and a sieve of primes up to 1,000,000 (array indexing). script-bench-rs: a script creates 10,000 RustData objects (Rust Rc<str> values of 8 to 23 random hex characters, built through a registered constructor), quicksorts them in script with every comparison calling a registered Rust function, and returns the array; Criterion with 10 samples, the bar is cargo-criterion's typical estimate. Script compilation is outside the timed loop. |
| **Metric** | time |
| **Hardware** | Rhai book: single-core 2.6 GHz Linux VM, CPU model not stated. script-bench-rs: Apple M5 Max (October 2026); AWS m6i.16xlarge (June 2025). |
| **OS** | Linux (Rhai book); macOS 27.0 (script-bench-rs, 2026) and Ubuntu 25.04 (script-bench-rs, 2025) |
| **Toolchain** | Rhai book: not stated; the performance build is the only_i32, no_float, f32_float, no_closure, unchecked, no_module, no_position and no_custom_syntax features. script-bench-rs: rustc 1.99.0 (2026) and 1.87.0 (2025), cargo criterion with a bench profile of opt-level 3, fat LTO and codegen-units 1; Rhai with default features (no performance flags, no grain). |
| **Measured** | 2026-09-01 |
| **Last commit** | 2026-11-30 |
| **Platforms** | All Rust targets including wasm32 and no_std; MSRV 1.66.0 |
| **Install** | cargo add rhai (add --features grain for the bytecode VM) |
| **Links** | [repository](https://github.com/rhaiscript/rhai) · [documentation](https://docs.rs/rhai) · [benchmark](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md) |

## Verdict

Rhai claims only 'fairly efficient evaluation', and its own book puts the standard AST interpreter roughly 2-3x slower than Python 3, with the Grain bytecode VM roughly at par. Against the default it was the slowest engine in script-bench-rs: building and sorting 10,000 Rust objects took 112.02 ms against 15.47 ms for Lua 5.5 through mlua, 7.2x slower, and 6.3x slower than Lua 5.4 in the June 2025 run (read from chart labels). Its case is Rust integration and sandboxing, not speed.

**Why tier C:** Rhai's own table is first-party, in text, with the scripts in the repository, but states only a '2.6GHz Linux VM', no rustc version and no exact feature set. The comparison with Lua comes from a public suite written by mlua's author whose results exist only as a chart image.

## Use it when

- Scripts are a thin control layer over Rust functions and types, where integration matters more than interpreter speed
- You need a pure-Rust engine with no C toolchain, for wasm32 or no_std targets
- You run untrusted scripts and want its sandboxing, operation and size limits, and no-panic guarantee

## Skip it when

- Scripts do real computation such as sorting, loops or recursion: Lua 5.5 through mlua was 7.2x faster and Luau 9.5x faster on script-bench-rs's sort
- You need top interpreter speed: Rhai's own book says a JIT such as V8 or LuaJIT 'blows any interpreter' out of the water
- Your application logic would live mostly in scripts; Rhai's book itself points such projects at Lua or JavaScript

## How it is fast

The standard engine walks a compact AST: functions are dispatched on pre-calculated hashes and the resolutions cached, variables are read through pre-calculated offsets into a flat Scope instead of a scope chain, and strings are immutable reference-counted values so passing them does not copy. The optional Grain feature transpiles scripts to bytecode for a VM, about 2x faster on call- and loop-heavy scripts, and the performance feature flags (a single i32 integer type, no floats, no closures, unchecked arithmetic) shrink the Dynamic value type and drop safety checks for a further 15-20%.

## What it costs

- Dynamically typed: every value is a Dynamic and every operation is resolved at run time
- Values are cloned when passed to functions unless the function takes &mut, so large arrays and maps passed by value are copied
- The fastest builds remove language features (floats, closures, extra integer types) or safety checks (unchecked)
- Grain adds a transpile step, and anything it cannot transpile falls back to the AST interpreter

## Problems with the evidence

- Rhai's own table compares with Python 3 and V8 only; there is no Rhai-published comparison with Lua, and the run (book history dates it 2026-09-01) names no CPU, rustc version or exact build
- The README's '1 million iterations in 0.14 sec' differs from the book's 0.13s (performance build) and 0.2s (full build) for the same script
- Grain's 'around 1.8-2x' holds on Fibonacci and the counting loop, but in the same table Grain took 1.1s on prime numbers against 0.85s for the performance build
- script-bench-rs is written and run by mlua's author, publishes its results only as a PNG bar chart, takes 10 samples, and measures one workload dominated by calls into Rust; the figures here are the chart's printed labels
- script-bench-rs ran Rhai 1.26.1 with default features, neither the performance feature set nor Grain (experimental until 1.27.0); Rhai's own estimates for those (15-20% and about 2x) are far short of a 7.2x gap
- The 2026 and 2025 runs used different machines (Apple M5 Max on macOS, an m6i.16xlarge on Ubuntu) and different Lua versions, so only the ratios within each run compare

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> Fairly efficient evaluation - 1 million iterations in 0.14 sec on a single-core 2.6 GHz Linux VM running [this script](https://github.com/rhaiscript/rhai/blob/main/scripts/speed_test.rhai) by the standard AST walker.
>
> — [github.com/rhaiscript/rhai/blob/ff1a4b14e60fbf4260860412efe5ad850ed…](https://github.com/rhaiscript/rhai/blob/ff1a4b14e60fbf4260860412efe5ad850ed5797b/README.md)

> [Rhai Grain](https://rhai.rs/book/grain/index.html) bytecodes compiler and VM for even faster evaluation (around 1.8-2x). Enable with the `grain` feature.
>
> — [github.com/rhaiscript/rhai/blob/ff1a4b14e60fbf4260860412efe5ad850ed…](https://github.com/rhaiscript/rhai/blob/ff1a4b14e60fbf4260860412efe5ad850ed5797b/README.md)

> The following benchmarks were run on a 2.6GHz Linux VM comparing performance-optimized and full builds of Rhai with [Python 3] and [V8] ([Node.js]).
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> | Benchmark                                         | Rhai<br/>(Perf) | Rhai<br/>(Full) |
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> | Fibonacci  |      2.25s      |      3.2s       |                                  1.2s                                  |                     0.6s                     |      0.07s       |
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> | 1M loop   |      0.13s      |      0.2s       |                                 0.05s                                  |                    0.08s                     |      0.05s       |
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> | Prime numbers |      0.85s      |      1.2s       |                                  1.1s                                  |                     0.4s                     |      0.09s       |
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> In general, Rhai's standard AST-walking interpreter is roughly 2-3x slower than [Python 3], which is a [bytecodes][bytecodes-wiki] interpreter, for typical real-life workloads.
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> is roughly 2x faster, making it roughly at par with [Python 3].
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> Needless to say [V8] (JavaScript), which is a [JIT] compiler with type specialization, blows any interpreter (AST or [bytecodes][bytecodes-wiki] based) out of the water, as also should [LuaJIT].
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/about/benchmarks.md)

> When the above feature flags are used, performance may increase by around 15-20%.
>
> — [github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1…](https://github.com/rhaiscript/book/blob/ccca6917bc0abfbd3b3f973e9aa470bc2c1db348/src/start/builds/performance.md)

> | OS | macOS 27.0, Apple M5 Max | | rustc | v1.99.0 |
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/README.md)

> | mlua | v0.12.2 | | rhai | v1.26.1 |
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

> .register_fn("<", |l: &mut RustData, r: RustData| *l < r)
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/src/rhai.rs)

> config = Criterion::default().sample_size(10);
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/benches/rhai.rs)

> authors = ["Aleksandr Orlenko
>
> — [github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d84700…](https://github.com/khvzak/script-bench-rs/blob/3ac743a27b8012857d2ad3d847005fc16aef8804/Cargo.toml)

> authors = ["Aleksandr Orlenko
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/Cargo.toml)

> | OS       | Ubuntu 25.04, m6i.16xlarge    | | rustc    | v1.87.0                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> | rhai     | v1.22.2                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

</details>
