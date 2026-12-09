# Neptune (embeddable scripting language)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `C++ VM with a Rust embedding API` · `MIT` · 🔴 abandoned

> Embeddable dynamically typed scripting language with async Rust interop; its CI charts show it about 2.5x faster than Lua 5.3 without a JIT, but it was abandoned at 0.1.

| | |
|---|---|
| **Beats** | PUC Lua 5.3 (Ubuntu's lua5.3 package) run as a standalone interpreter; the embedding default is mlua with Lua 5.4 |
| **Claimed result** | 'performs better than most interpreted(JITless) scripting languages'; geometric mean of eight benchmarks about 205 ms vs about 520 ms for Lua 5.3, about 560 ms for Ruby and about 590 ms for Node.js with --jitless, about 200 ms for LuaJIT -joff (bars read from the chart image, derived from page data) |
| **Workload** | Eight small programs (binary trees, Collatz, Fibonacci, n-body, nested loops, selection sort, sieve, spectral norm), each timed inside the script |
| **Metric** | Time in milliseconds per benchmark and geometric mean |
| **Hardware** | GitHub Actions ubuntu-latest runner |
| **OS** | Ubuntu (GitHub Actions) |
| **Toolchain** | Neptune built with clang-12 via cargo install neptune-cli |
| **Measured** | 2022-04 |
| **Last commit** | 2022-04-29 |
| **Platforms** | Needs a C++ compiler at build time (Clang recommended) |
| **Install** | cargo add neptune-lang (CLI: cargo install neptune-cli) |
| **Links** | [repository](https://github.com/srinivasa314/neptune-lang) · [documentation](https://docs.rs/neptune-lang) · [benchmark](https://github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144994a7390ae020eb/BENCHMARKS.md) |

## Verdict

The README claims Neptune 'performs better than most interpreted(JITless) scripting languages', and the GitHub Actions bar charts put its geometric mean across eight small benchmarks at roughly 205 ms against roughly 520 ms for Lua 5.3, level with LuaJIT with its JIT off. The numbers exist only as chart images from one CI run, the comparison is with Lua 5.3 rather than the faster 5.4 that mlua embeds today, the VM itself is C++ behind a Rust API, and the project stopped in April 2022 at version 0.1.

**Why tier D:** Benchmark scripts and the CI workflow are public, but results are published only as bar-chart PNGs from an unspecified GitHub Actions runner.

## Use it when

- Experiments with an embedded language that can await Rust async functions

## Skip it when

- Production embedding: use mlua (Lua 5.4 or LuaJIT) or rhai, which are maintained
- You need a pure-Rust build without a C++ toolchain

## How it is fast

An accumulator-plus-register bytecode VM written in C++ with computed-goto dispatch, bridged to Rust with cxx, rather than a tree-walking or stack interpreter.

## What it costs

- Requires a C++ compiler
- Tiny ecosystem compared with Lua

## Problems with the evidence

- Numbers only in chart images from a single CI run
- Compared with Lua 5.3, not the Lua 5.4 that mlua embeds by default
- LuaJIT with its JIT on was about 5x faster than Neptune in the same charts
- Unmaintained since April 2022

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> 2. Performance: It performs better than most interpreted(JITless) scripting languages. See Benchmarks for a comparison with lua, luajit, nodejs and ruby.
>
> — [github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144…](https://github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144994a7390ae020eb/README.md)

> These benchmarks were run on Github Actions and are present in the bench directory.
>
> — [github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144…](https://github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144994a7390ae020eb/BENCHMARKS.md)

> ## Geometric Mean of All Benchmarks !Geometric Mean
>
> — [github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144…](https://github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144994a7390ae020eb/BENCHMARKS.md)

> sudo apt install luajit lua5.3
>
> — [github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144…](https://github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144994a7390ae020eb/.github/workflows/benchmark.yml)

> CXX: clang-12
>
> — [github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144…](https://github.com/srinivasa314/neptune-lang/blob/b50c6f4023460c2e8b4c67144994a7390ae020eb/.github/workflows/benchmark.yml)

</details>
