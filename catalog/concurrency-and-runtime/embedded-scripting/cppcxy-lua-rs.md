# luars (pure-Rust Lua 5.5 runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Embedded scripting](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> AI-assisted pure-Rust Lua 5.5 runtime and embedding toolkit; faster than C Lua 5.5 on Apple M4, but slower on 9 of 14 scripts on Windows and 20-40% slower on Linux by the authors' account.

| | |
|---|---|
| **Beats** | Native (PUC) Lua 5.5, the C reference interpreter, on the same machine |
| **Claimed result** | luars throughput as a percentage of native Lua 5.5's. Windows, Ryzen 7 5800X: arithmetic 111%, locals 132%, table library 118%, coroutines 152%, errors 103%, but control flow 87%, functions 92%, closures 80%, multiret 78%, tables 92%, iterators 93%, math 98%, metatables 78%, OOP 92%. macOS, Apple M4: table library 301%, control flow 143%, closures 99%. Linux: 'often about 20% to 40% slower'. |
| **Workload** | The repository's bench_*.lua scripts (arithmetic, control flow, locals, functions, closures, multiple returns, tables, table library, iterators, math, metatables, OOP, coroutines, errors) run by run_benchmarks.ps1 / run_benchmarks.sh against native Lua 5.5 |
| **Metric** | throughput relative to native Lua (%) |
| **Hardware** | AMD Ryzen 7 5800X (Windows snapshot); Apple M4 (macOS snapshot) |
| **OS** | Windows; macOS |
| **Last commit** | 2026-09-11 |
| **Platforms** | Windows, macOS, Linux and WebAssembly |
| **Install** | cargo add luars |
| **Links** | [repository](https://github.com/CppCXY/lua-rs) · [documentation](https://docs.rs/luars) · [benchmark](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/docs/benchmarks/windows.md) |

## Verdict

The README's headline table lists only the five Windows scripts where luars wins (103% to 152% of native Lua's throughput); the full Windows snapshot has it slower on 9 of 14 scripts (78% to 98%), and the authors say it is often 20% to 40% slower on Linux. Only the Apple M4 snapshot shows a broad win (99% to 301%, 13 of 14 at or above parity).

**Why tier C:** First-party; the benchmark scripts and runners are in the repository and the CPUs are named, but results are published as relative percentages only, with no raw times, compiler flags or Lua build settings, and there is no Linux snapshot.

## Use it when

- You want a Lua 5.5 interpreter without a C toolchain, for example in WebAssembly or a pure-Rust build
- Your host runs on Apple Silicon, where the snapshot shows it ahead of C Lua on most scripts

## Skip it when

- You need speed on x86-64 Linux or Windows, where C Lua 5.5 (through mlua) was faster on most scripts
- You need a long track record; the README says the library was written through AI-assisted programming

## How it is fast

A register-based VM in Rust with unsafe confined to tagged value layout, GC object representation and stack/upvalue fast paths; it caches more register state than C Lua, which the authors think helps on ARM's larger register file, and on Windows it avoids C Lua's longjmp-based coroutine switching.

## What it costs

- Some unsafe code in the VM's hot paths and object layout
- A newer, less-proven implementation than the reference C interpreter

## Problems with the evidence

- The README table is a selection of the five winning Windows scripts
- Only relative percentages are published; no raw times, iteration counts or variance
- The Windows coroutine win is partly C Lua's longjmp cost on Windows, as the README says
- No Linux snapshot from a physical machine; the Linux statement is the authors' summary of CI runs

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Arithmetic | 111% | | Locals / register-heavy code | 132% | | Table library | 118% | | Coroutines | 152% | | Errors | 103% |
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/README.md)

> Observed Linux behavior so far is mixed but fairly consistent: luars is often about 20% to 40% slower than native Lua on broad benchmark coverage, while still beating native Lua in a non-trivial subset of cases.
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/README.md)

> Current Windows snapshot on a Ryzen 7 5800X, measured against native Lua 5.5 on the same machine:
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/README.md)

> | `bench_arithmetic.lua` | 111% | | `bench_control_flow.lua` | 87% | | `bench_locals.lua` | 132% | | `bench_functions.lua` | 92% | | `bench_closures.lua` | 80% | | `bench_multiret.lua` | 78% | | `bench_tables.lua` | 92% | | `bench_table_lib.lua` | 118% | | `bench_iterators.lua` | 93% | | `bench_math.lua` | 98% | | `bench_metatables.lua` | 78% | | `bench_oop.lua` | 92% | | `bench_coroutines.lua` | …
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/docs/benchmarks/windows.md)

> - CPU: macOS Apple Silicon M4 (by @sniper00)
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/docs/benchmarks/macos.md)

> | `bench_control_flow.lua` | 143% |
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/docs/benchmarks/macos.md)

> | `bench_closures.lua` | 99% |
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/docs/benchmarks/macos.md)

> | `bench_table_lib.lua` | 301% |
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/docs/benchmarks/macos.md)

> the coroutine result is unusually strong partly because native Lua's coroutine implementation on Windows pays heavily for `longjmp`-based control transfer
>
> — [github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8…](https://github.com/CppCXY/lua-rs/blob/79d69c7282842c6dcfc4f68ec92ebb62628e8ebe/README.md)

</details>
