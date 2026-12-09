# pa'i (Olin WebAssembly runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [WebAssembly runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (wasmer-runtime 0.17 with Cranelift)` · `MIT` · 🔴 abandoned

> Rust runtime for the Olin WebAssembly ABI that ran the author's tasks about 54x faster than the Go interpreter it replaced, mostly by compiling with Cranelift.

| | |
|---|---|
| **Beats** | cwa, Olin's earlier WebAssembly runtime written in Go (an interpreter) |
| **Claimed result** | Snappy compression: "pahi is 135 times faster than cwa" (Ryzen 5 3600) and 142 times (Xeon E5-1650); JSON: 12.62 and 9.22 times; recursive fib: 5.13 and 5.70 times; overall "about 54 times faster" |
| **Workload** | Five small Rust-to-WebAssembly programs under the Olin ABI: Snappy compression, JSON and YAML round-trips, recursive Fibonacci, BLAKE2b hashing |
| **Metric** | Wall-clock time per run (hyperfine, warm cache) |
| **Hardware** | AMD Ryzen 5 3600; Intel Xeon E5-1650 (2013 Mac Pro) |
| **OS** | NixOS 20.03 |
| **Measured** | 2020-03-26 |
| **Last commit** | 2020-11-07 |
| **Platforms** | Linux (Nix builds) |
| **Install** | Build from the repository with Nix or cargo (not on crates.io) |
| **Links** | [repository](https://github.com/Xe/pahi) · [benchmark](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/) |

## Verdict

pa'i ran the author's WebAssembly tasks 5 to 142 times faster than cwa ("about 54 times" overall), but the post itself attributes much of the gain to pa'i using Cranelift through wasmer as an ahead-of-time compiler against an interpreter. It was never compared with Wasmtime or wasmer used directly, the README says not to use it in production, and the project stopped in 2020.

**Why tier C:** Author-run hyperfine results on two named machines with the wasm sources and commands published; no Rust toolchain stated and the baseline is the author's own older runtime.

## Use it when

- You are reading about Olin's history; for running WebAssembly today use Wasmtime or Wasmer directly

## Skip it when

- Production use: the README says not to, and the project is inactive

## How it is fast

pa'i hands modules to wasmer's Cranelift backend, which compiles them to native code ahead of time and caches the result (the --no-cache column shows compile cost), while cwa interpreted each instruction in Go.

## What it costs

- Compilation cost on first run (visible in the --no-cache timings)

## Problems with the evidence

- Compiler versus interpreter, so the size of the gap says little about Rust versus Go
- Baseline is the author's own runtime, not a mainstream engine
- wasmer 0.17 era; the APIs used are long obsolete

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> pahi is 135 times faster than cwa
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> pahi is 142 times faster than cwa
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> pahi is 12.62 times faster than cwa
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> pahi is 9.22 times faster than cwa
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> pahi is 5.13 times faster than cwa
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> pahi is 5.70 times faster than cwa
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> From these tests, we can roughly conclude that pa'i is about 54 times faster than Olin's cwa tool. A lot of this speed gain is arguably the result of pa'i using an ahead of time compiler (namely cranelift as wrapped by wasmer).
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> Both of these machines were using the same nix closure for running the binaries and they are running NixOS 20.03.
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> # DO NOT USE THIS IN PRODUCTION (yet)
>
> — [github.com/Xe/pahi/blob/57d22486cc9c6bbaf568c1a92143ef87baee2317/RE…](https://github.com/Xe/pahi/blob/57d22486cc9c6bbaf568c1a92143ef87baee2317/README.md)

> shachi (Ryzen 5 3600)
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

> chrysalis (Intel Xeon E5-1650)
>
> — [xeiaso.net/blog/pahi-benchmarks-2020-03-26/](https://xeiaso.net/blog/pahi-benchmarks-2020-03-26/)

</details>
