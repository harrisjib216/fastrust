# Rune (embeddable dynamic language with a stack VM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust-like dynamic scripting language aiming to be 'comparable to Lua'; the last comparison had it 2.7x slower than Lua 5.4 via mlua, though 1.88x faster than Rhai on its own sieve.

| | |
|---|---|
| **Beats** | Lua 5.4 through mlua 0.10.5 (and Luau with its JIT backend) in script-bench-rs's June 2025 run, the last to include Rune; Rhai, in Rune's own benchmark suite |
| **Claimed result** | Rune book: performance 'should be comparable to Lua and Python'. Rune's benchmark site, latest nightly run, ns/iter: primes/rune 5155549 vs primes/rhai 9701626, eval/rune 1348 vs eval/rhai 1190. Rune is 1.88x faster than Rhai on primes and 1.13x slower on eval (derived from page data); script-bench-rs chart (2025-06-10, rune 0.13.4, mlua 0.10.5, Ubuntu 25.04 on m6i.16xlarge, rustc 1.87.0), time to build and quicksort 10,000 Rust objects read from the bar labels: rune 130 ms vs mlua Lua 5.4 47.96 ms (2.7x slower) and mlua Luau JIT 24.55 ms (5.3x slower), rquickjs 120.89 ms, koto 143.57 ms, rhai 303.62 ms, boa 463.56 ms (derived from page data) |
| **Workload** | script-bench-rs: a script creates 10,000 RustData objects (Rust strings of 8 to 23 random hex characters, built through a registered constructor), quicksorts them in script with every comparison calling into Rust, and returns the array; Criterion with 10 samples, the bar is cargo-criterion's typical estimate. Rune's suite: 'primes' is a sieve counting the primes below 10,000 in a 10,000-element vector, 'eval' builds a nested object literal and indexes into it; the same programs in Rune and Rhai, compiled once and run per iteration. |
| **Metric** | time |
| **Hardware** | script-bench-rs: AWS m6i.16xlarge. Rune's suite: GitHub Actions ubuntu-latest runner, CPU model not stated. |
| **OS** | Ubuntu 25.04 (script-bench-rs); Linux on GitHub Actions (Rune's suite) |
| **Toolchain** | script-bench-rs: rustc 1.87.0, cargo criterion with a bench profile of opt-level 3, fat LTO and codegen-units 1. Rune's suite: nightly rustc at run time, cargo bench with the workspace bench profile (lto = false, debug = true), Rhai resolved from the requirement 1.21.0 without a lockfile. |
| **Measured** | 2025-06-10 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any Rust target; a no_std build is supported |
| **Install** | cargo add rune |
| **Links** | [repository](https://github.com/rune-rs/rune) · [documentation](https://docs.rs/rune) · [benchmark](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md) |

## Verdict

Rune's book sets the goal that performance 'should be comparable to Lua and Python'. The last comparison with Lua, script-bench-rs's June 2025 run with Rune 0.13.4, had it building and sorting 10,000 Rust objects in 130 ms against 47.96 ms for Lua 5.4 through mlua (2.7x slower) and 24.55 ms for Luau (5.3x slower), ahead of Rhai and boa but behind rquickjs. Rune's own nightly suite compares it only with Rhai: 1.88x faster on a prime sieve and 1.13x slower evaluating a map literal.

**Why tier D:** The only comparison with Lua is a June 2025 chart image from a suite written by mlua's author, which dropped Rune in October 2025. Rune's own numbers are in text (its benchmark site's data file) but compare only with Rhai, on a GitHub Actions runner with nightly rustc and no CPU stated.

## Use it when

- You want Rust-like syntax with pattern matching, structs and enums, async functions and macros in scripts
- You are choosing among pure-Rust engines and Rhai is the alternative: Rune was 1.88x faster on Rune's prime sieve and ahead of Rhai on script-bench-rs's sort

## Skip it when

- Script speed matters and Lua is acceptable: Lua 5.4 through mlua was 2.7x faster and Luau 5.3x faster in the last comparison
- You need a stable embedding API: Rune is pre-1.0 and its releases bring breaking changes

## How it is fast

Scripts compile to compact bytecode for a stack-based virtual machine with stack isolation between calls, and functions are looked up by precomputed hashes rather than by name. Values are reference counted, so there is no tracing garbage collector to pause execution.

## What it costs

- Dynamically typed: type errors surface at run time
- Pre-1.0 with breaking API changes between minor releases
- Reference counting adds a count update to every value copy and drop

## Problems with the evidence

- The Lua comparison is from June 2025 with Rune 0.13.4; script-bench-rs removed Rune in October 2025, citing the effort to port to 0.14.0's breaking changes, so current Rune (0.14.2 released, 0.15.0 in the repository) has no comparison with Lua
- Those numbers are the printed labels of a PNG bar chart from a suite written by mlua's author, from 10 samples per engine
- Rune's own suite compares only with Rhai, runs on shared GitHub Actions runners with nightly rustc and no LTO, and records no CPU model
- The book's sentence is one of the 'rough goals' its author set when starting the project, not a measured result

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> * Performance should be comparable to Lua and Python (And eventually LuaJIT when   we have cranelift).
>
> — [github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd5…](https://github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd572/book/src/foreword.md)

> When I started working on Rune I had the following *rough* goals in mind:
>
> — [github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd5…](https://github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd572/book/src/foreword.md)

> Compiles to compact bytecode for a [stack-based virtual machine][support-virtual-machine]
>
> — [github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd5…](https://github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd572/README.md)

> "name": "primes/rhai",             "value": 9701626,
>
> — [rune-rs.github.io/rune/dev/bench/data.js](https://rune-rs.github.io/rune/dev/bench/data.js)

> "name": "primes/rune",             "value": 5155549,
>
> — [rune-rs.github.io/rune/dev/bench/data.js](https://rune-rs.github.io/rune/dev/bench/data.js)

> "name": "eval/rhai",             "value": 1190,
>
> — [rune-rs.github.io/rune/dev/bench/data.js](https://rune-rs.github.io/rune/dev/bench/data.js)

> "name": "eval/rune",             "value": 1348,
>
> — [rune-rs.github.io/rune/dev/bench/data.js](https://rune-rs.github.io/rune/dev/bench/data.js)

> - uses: dtolnay/rust-toolchain@nightly     - run: cargo bench --package rune-benches -- --output-format bencher | tee output.txt
>
> — [github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd5…](https://github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd572/.github/workflows/benchmarks.yml)

> rhai = "1.21.0"
>
> — [github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd5…](https://github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd572/benches/Cargo.toml)

> [profile.bench] lto = false debug = true
>
> — [github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd5…](https://github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd572/Cargo.toml)

> const MAX_NUMBER_TO_CHECK = 10_000;
>
> — [github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd5…](https://github.com/rune-rs/rune/blob/9a2152c53dfc18f53c5db513c6c7884e15bbd572/benches/benches/comparisons/primes.rs)

> | OS       | Ubuntu 25.04, m6i.16xlarge    | | rustc    | v1.87.0                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> | mlua     | v0.10.5                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> | rune     | v0.13.4                       |
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> !Sort Rust objects
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/README.md)

> mlua_lua54 = ["mlua/lua54", "mlua/vendored"] mlua_luau = ["mlua/luau-jit"]
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/Cargo.toml)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b698…](https://github.com/khvzak/script-bench-rs/blob/277e51fa9d21cb89c97de697b6985595300f199f/Cargo.toml)

> authors = ["Aleksandr Orlenko
>
> — [github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef52…](https://github.com/mlua-rs/mlua/blob/cbd45a79ffdcf424314eaf43b51dcb6807ef5297/Cargo.toml)

</details>
