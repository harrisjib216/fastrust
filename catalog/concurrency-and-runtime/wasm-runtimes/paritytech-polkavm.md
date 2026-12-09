# PolkaVM (RISC-V based sandboxed VM with a recompiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT/Apache-2.0` · 🟢 active

> Sandboxed RISC-V VM built for Polkadot smart contracts whose single-pass recompiler started and ran guests 2.1x to 8.7x faster than Wasmtime end to end, while matching Cranelift on execution alone.

| | |
|---|---|
| **Beats** | Wasmtime 26.0.1 with Cranelift (also Winch, epoch interruption and fuel metering), Wasmer 5.0.0 singlepass, Wasmi 0.39.1 and Wasm3, running the same guest programs compiled to WebAssembly |
| **Claimed result** | pinky (NES emulator) oneshot, including compilation: PolkaVM 64-bit recompiler 55.408ms vs Wasmtime (cranelift) 116.002ms and Wasmer (singlepass) 137.832ms; execution only 6.422ms vs 5.776ms (Wasmtime cranelift) and 14.466ms (Wasmer); compilation 167.553µs vs 62.212ms (Wasmtime cranelift) and 16.569ms (Wasmtime winch). prime-sieve oneshot 14.390ms vs 125.107ms (Wasmtime cranelift) and 54.295ms (winch); execution 2.104ms vs 2.161ms; compilation 442.354µs vs 76.662ms. That is 2.1x and 8.7x faster end to end and 0.90x and 1.03x on execution alone against Cranelift (derived from page data). Bare metal: 33.007ms oneshot and 3.714ms execution on pinky. |
| **Workload** | Guest programs compiled for each VM: pinky, a cycle-accurate NES emulator running a homebrew game; prime-sieve; and a minimal program that increments a global. 'Oneshot' times compile, initialise and one run; 'execution' times the run only |
| **Metric** | time (mean ± deviation) |
| **Hardware** | AMD Ryzen Threadripper 3970X 32-Core Processor |
| **OS** | Linux (x86_64-linux) |
| **Toolchain** | Rust 1.75.0 per rust-toolchain.toml at commit 190ea5ac; benchtool with release profile; Wasmtime 26.0.1, Wasmer 5.0.0, Wasmi 0.39.1 |
| **Measured** | 2024-11-24 |
| **Last commit** | 2026-12-08 |
| **Platforms** | The recompiler is built only for x86_64 Linux with std; elsewhere PolkaVM uses its interpreter, which was about 30x slower than the recompiler on pinky. Guests are RISC-V programs linked with polkatool |
| **Install** | cargo add polkavm |
| **Links** | [repository](https://github.com/paritytech/polkavm) · [documentation](https://docs.rs/polkavm) · [benchmark](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md) |

## Verdict

Counting compilation, PolkaVM's 64-bit recompiler ran the NES-emulator guest in 55.4 ms against 116.0 ms for Wasmtime with Cranelift (2.1x) and the prime sieve in 14.4 ms against 125.1 ms (8.7x), because it compiled 370x and 170x faster. On steady-state execution alone it was on par: 11% slower than Cranelift on the emulator and 3% faster on the sieve, though 1.7x to 2.9x faster than Wasmer singlepass and Winch.

**Why tier A:** First-party, but the benchmark tool, guest programs and exact commit are public with replication steps, and the CPU, platform, run timestamp and engine versions (Cargo.toml) and rustc (rust-toolchain.toml 1.75.0) at that commit are on pinned pages.

## Use it when

- Short-lived, untrusted guest programs (smart contracts, plugins) where compile time dominates and you would otherwise use Wasmtime or Wasmer
- You need deterministic gas metering with a smaller penalty than Wasmtime's fuel metering

## Skip it when

- Long-running guests, where Wasmtime with Cranelift executed as fast or faster (5.776ms vs 6.422ms on pinky)
- You need the WebAssembly ecosystem (WASI, component model, languages that target wasm) or hosts other than x86_64 Linux for the fast path
- Production use today: the README says it is a heavy work in progress and not for production

## How it is fast

Guest code arrives as RISC-V with a small register set that maps directly onto host registers, so register allocation was already done by the guest's compiler and PolkaVM translates it to x86-64 in a single linear pass with no optimising backend. Compilation takes hundreds of microseconds instead of tens of milliseconds, and the generated code runs inside a Linux sandbox rather than under an optimising JIT.

## What it costs

- Guests must be compiled to PolkaVM's RISC-V program format rather than standard WebAssembly
- The fast recompiler and sandbox are Linux x86_64 specific
- A single-pass recompiler leaves peak-performance optimisations that Cranelift does on the table

## Problems with the evidence

- Results are from November 2024 against Wasmtime 26 and Wasmer 5, both of which have had many releases since
- First-party benchmark from the PolkaVM author on one machine
- PolkaVM's interpreter, used where the recompiler is unavailable, was the slowest engine but one on pinky (1.689 s oneshot)

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> This benchmark is a cycle-accurate NES emulator, running a real, homebrew NES game.
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> These benchmarks measure the end-to-end time that it takes to run the program a single time, including compilation and initialization.
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | (bare metal)                             |  33.007ms ±  0.014ms |      1.00x | | **PolkaVM (64-bit, recompiler)**         |  55.408ms ±  0.051ms |      1.68x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | Wasmtime (cranelift)                     | 116.002ms ±  0.329ms |      3.51x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | Wasmer (singlepass)                      | 137.832ms ±  0.287ms |      4.18x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | PolkaVM (64-bit, interpreter)            |   1.689 s ±   0.002s |     51.19x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | (bare metal)                             |   3.714ms ±  0.004ms |      1.00x | | Wasmtime (cranelift)                     |   5.776ms ±  0.006ms |      1.56x | | **PolkaVM (64-bit, recompiler)**         |   6.422ms ±  0.156ms |      1.73x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | Wasmer (singlepass)                      |  14.466ms ±  0.059ms |      3.89x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | **PolkaVM (64-bit, recompiler)**         | 167.553µs ±  0.072µs |    126.61x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | Wasmtime (winch)                         |  16.569ms ±  0.087ms |  12519.78x | | Wasmtime (cranelift)                     |  62.212ms ±  0.024ms |  47008.50x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | **PolkaVM (64-bit, recompiler)**         |  14.390ms ±  0.031ms |      1.32x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | Wasmtime (winch)                         |  54.295ms ±  0.013ms |      4.97x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | Wasmtime (cranelift)                     | 125.107ms ±  0.361ms |     11.44x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | **PolkaVM (64-bit, recompiler)**         |   2.104ms ±  0.005ms |      1.28x | | Wasmtime (cranelift)                     |   2.161ms ±  0.005ms |      1.32x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | **PolkaVM (64-bit, recompiler)**         | 442.354µs ±  0.369µs |    761.31x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> | Wasmtime (cranelift)                     |  76.662ms ±  0.101ms | 131939.72x |
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> CPU: AMD Ryzen Threadripper 3970X 32-Core Processor  Platform: x86_64-linux
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> Timestamp: 2024-11-24 03:45:40 UTC
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/BENCHMARKS.md)

> channel = "1.75.0"
>
> — [github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb1…](https://github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb12bef56d6/rust-toolchain.toml)

> wasmtime = { version = "26.0.1", default-features = false, features = ["cranelift", "winch", "runtime"], optional = true }
>
> — [github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb1…](https://github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb12bef56d6/tools/benchtool/Cargo.toml)

> wasmer = { version = "5.0.0", default-features = false, features = ["std", "singlepass"], optional = true }
>
> — [github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb1…](https://github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb12bef56d6/tools/benchtool/Cargo.toml)

> wasmi = { version = "0.39.1", optional = true }
>
> — [github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb1…](https://github.com/paritytech/polkavm/blob/190ea5ac10344714b914230974bb9cb12bef56d6/tools/benchtool/Cargo.toml)

> **This project is still unfinished and is a very heavy work-in-progress! Do not use it in production!**
>
> — [github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6…](https://github.com/paritytech/polkavm/blob/3c370f9ffaf9774d98f29fc09568d2c6668af382/README.md)

</details>
