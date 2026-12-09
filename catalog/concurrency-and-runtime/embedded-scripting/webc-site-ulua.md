# ulua (Luau reimplemented in Rust, against official C++ Luau through mlua)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust port of Luau (compiler, VM, type checker and JIT) that ran about as fast as C++ Luau through mlua in its author's benchmarks, useful for avoiding a C++ build rather than for speed.

| | |
|---|---|
| **Beats** | Official C++ Luau embedded through mlua's luau feature (interpreter and its native code generator), with PUC Lua 5.4 and LuaJIT 2.1 alongside |
| **Claimed result** | Median ms, ulua interp vs mlua/luau C++ interp: binarytrees 105.0 vs 135.7; coroutines 83.1 vs 108.2; fannkuch 33.1 vs 28.8; matmul 51.8 vs 45.8. Geometric mean ratio (vs ulua): C++ Luau interp 1.02, ulua JIT 0.52, C++ Luau JIT 0.57, LuaJIT 0.16, Lua 5.4 1.17 ('approximately 17% faster than PUC Lua 5.4') |
| **Workload** | Compute benchmarks run in memory from a Rust harness: binary trees, coroutine ping-pong, fannkuch, recursive Fibonacci, Mandelbrot, matrix multiply, N-body, spectral norm and a closure quicksort |
| **Metric** | median runtime per benchmark (ms) and geometric-mean ratio |
| **Hardware** | Apple M2 Max (arm64) |
| **OS** | macOS |
| **Toolchain** | cargo run --release (benchmarks/runner); compiler versions not stated |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-10-09 |
| **Platforms** | Any Rust target including wasm32; JIT for AArch64 and x86_64 |
| **Install** | cargo add ulua |
| **Links** | [repository](https://github.com/webc-site/ulua) · [documentation](https://docs.rs/ulua) · [benchmark](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724) |

## Verdict

The author's table (Apple M2 Max, medians) shows parity with C++ Luau, not a speedup: geometric mean 1.0 vs 1.02 interpreted and 0.52 vs 0.57 with JIT, with C++ Luau ahead on fannkuch, matmul and spectralnorm. The 17% lead over PUC Lua 5.4 is Luau's VM design rather than Rust, and LuaJIT was about 3x faster than either JIT (0.16). The README's chart, which shows a larger lead over C++ Luau on a Neoverse-N2 machine, comes from a separate run on another machine with fewer cases.

**Why tier C:** First-party; the benchmark runner and bench.sh are in the repository and the machine is named, but no compiler versions are given and the two published result sets (forum table and README chart) disagree.

## Use it when

- You want Luau scripting in Rust without a C/C++ toolchain, for static linking, cross-compilation or WebAssembly
- You also want Luau's static type checker available from Rust

## Skip it when

- You want maximum script speed: LuaJIT was about 6x faster than ulua's interpreter and 3x faster than its JIT in the same table (derived from page data)
- You need a mature, audited embedding; mlua with C++ Luau is the established route

## How it is fast

It follows Luau's own design, a register-based VM with fastcall builtins and an optional native code generator, transliterated from the C++ implementation; the author says no microarchitectural tuning has been done yet, so throughput tracks the original.

## What it costs

- A different embedding API from mlua's, though modelled on it
- Behaviour must track upstream Luau releases by hand

## Problems with the evidence

- The README chart (Neoverse-N2, 8 cases) and the forum table (M2 Max, 9 cases) disagree on the size of any lead over C++ Luau
- Early (0.1.x) and, per its author, still being refactored from transliterated C-style code; thousands of lines use unsafe
- Benchmarks exclude process start-up and run in an in-memory harness

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> In pure interpretation mode, ulua matches official C++ Luau throughput (1.0 vs 1.02 GeoMean) and is approximately 17% faster than PUC Lua 5.4. With native JIT compilation enabled (features = ["jit"]), runtime drops by 48% (0.52 vs 1.0 baseline), matching C++ Luau JIT (0.57).
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> benchmarks were evaluated using a pure-Rust in-memory test runner on Apple Silicon (Apple M2 Max, arm64)
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> binarytrees (alloc/GC) 105.0 135.7 70.4 89.9 49.6 116.9
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> coroutines (context switch) 83.1 108.2 82.8 130.8 26.1 145.3
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> fannkuch (permutations) 33.1 28.8 7.9 7.8 3.6 22.6
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> matmul (dense matrix) 51.8 45.8 12.2 12.5 4.3 38.3
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> Geometric Mean Ratio (vs ulua) 1.0 (baseline) 1.02 0.52 0.57 0.16 1.17
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> We have not yet conducted systematic low-level microarchitectural tuning. The throughput observed today comes largely from Luau's register VM design.
>
> — [users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-lan…](https://users.rust-lang.org/t/ulua-pure-rust-implementation-of-the-luau-language-with-jit-and-webassembly/142724)

> `ulua` matches official C++ Luau throughput in pure interpretation (zero JIT), while unleashing the extreme speed of native machine code generation when JIT is enabled.
>
> — [github.com/webc-site/ulua/blob/975ebfe98327a968b0b5b2ac787795145bce…](https://github.com/webc-site/ulua/blob/975ebfe98327a968b0b5b2ac787795145bce0101/README.md)

> Ubuntu 24.04 (aarch64) · Neoverse-N2 (4 Cores) · 16 GB RAM · 8 Cases Geomean (Lower is Better)
>
> — [github.com/webc-site/ulua/blob/fa8af7fbd182db9ad5dda1e184e63f1a65f8…](https://github.com/webc-site/ulua/blob/fa8af7fbd182db9ad5dda1e184e63f1a65f8ce0d/benchmarks/benchmark-en.svg)

</details>
