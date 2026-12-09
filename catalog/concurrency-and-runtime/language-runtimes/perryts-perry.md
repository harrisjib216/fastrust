# Perry (TypeScript-to-native ahead-of-time compiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust-built TypeScript AOT compiler (SWC + LLVM) producing small native binaries; highlights show 3x-4x over Node, but its own full suite wins only 2 of 9 rows against Node and Bun.

| | |
|---|---|
| **Beats** | Node.js 22 (V8 JIT) and Bun 1.3 (JavaScriptCore) running the same TypeScript |
| **Claimed result** | Highlights (Apple M1 Max): image convolution 354 ms vs 1,207 ms Node (3.4x) and 915 ms Bun; Fibonacci 309 ms vs 987 ms Node; JSON pipeline 500k records 1,649 ms vs 1,010 ms Node (1.6x faster for Node). Generated suite (Apple M1): matrix_multiply 19 ms vs 33 ms vs 33 ms; json_roundtrip 144 ms vs 379 ms vs 219 ms; method_calls 35 ms vs 11 ms vs 8 ms; binary_trees 13 ms vs 6 ms vs 6 ms; modulo_loop 93 ms vs 95 ms vs 95 ms (tie). |
| **Workload** | TypeScript microbenchmarks (loops, method calls, closures, binary trees, sieve, Mandelbrot, matrix multiply, JSON round trip) and a few application-style workloads (4K image convolution, JSON pipelines), each compiled by Perry or run directly by node/bun |
| **Metric** | wall-clock median of 5 samples (ms) |
| **Hardware** | Apple M1, 8 GB (generated suite); Apple M1 Max (highlights) |
| **OS** | macOS 26.5.1 |
| **Toolchain** | perry 0.5.1639 (LLVM backend), Node.js v22.23.1, Bun 1.3.14 |
| **Measured** | 2026-09-23 |
| **Last commit** | 2026-12-09 |
| **Platforms** | macOS, Linux, Windows, iOS, Android, watchOS, tvOS, web/WASM targets |
| **Install** | npm install -g @perryts/perry (or brew install perryts/perry/perry) |
| **Links** | [repository](https://github.com/PerryTS/perry) · [documentation](https://perryts.github.io/perry/) · [benchmark](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md) |

## Verdict

The README's highlight table (3.2x-4x faster than Node.js on convolution, recursive Fibonacci, a 100-record JSON pipeline and allocation loops) is selective: the same README's generated suite, run on an Apple M1 against Node v22.23.1 and Bun 1.3.14, shows Perry winning only matrix_multiply (19 ms vs 33 ms) and json_roundtrip (144 ms vs 379 ms for Node, 219 ms for Bun), tying or mixed on four, and losing to both on method_calls (35 ms vs 11 ms and 8 ms), binary_trees and prime_sieve. The highlights also show Perry 1.6x slower than Node on the 108 MB JSON pipeline. The project deserves credit for publishing the losing rows.

**Why tier C:** First-party but unusually open: public harness (benchmarks/run_public_baseline.sh), raw samples and correctness checks in a committed JSON artifact with runtime versions and host; highlight rows come from mixed sources and hosts (M1 Max vs M1), and one source report at HEAD is invalid by the README's own note.

## Use it when

- You want to ship a TypeScript CLI or service as a small self-contained binary with instant startup
- Numeric loops or JSON-heavy code where Perry's suite shows wins

## Skip it when

- Your hot path is class method dispatch or heavy object-graph allocation, where Node and Bun were 2x-4x faster
- You need full Node compatibility (about 97% of Node's own tests pass, per the README)

## How it is fast

Ahead-of-time compilation through LLVM with escape analysis and scalar replacement removes engine boot and JIT warmup and can keep numbers and objects unboxed in hot loops; dynamic dispatch-heavy code (method calls, allocation-heavy trees) still favors V8's and JSC's JITs.

## What it costs

- A separate compiler and runtime with partial Node API compatibility
- Native binaries per target instead of one portable JS bundle

## Problems with the evidence

- Highlight rows mix sources and machines (M1 Max) and were chosen by the authors; the generated suite ran on an M1
- The convolution/JSON highlight report at HEAD reads 0.0 ms because of an invalid harness clock, so the README pins an older revision
- Node and Bun timings include runtime startup and JIT warmup on short runs
- Medians within 5% count as ties

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Highlights from our open benchmark harnesses (Apple M1 Max, medians of repeated runs):
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> | Image convolution (4K, 5×5 Gaussian) | **354 ms** | 1,207 ms — *3.4× slower* | 915 ms — *2.6× slower* | 392 ms | | Fibonacci (recursive calls) | **309 ms** | 987 ms — *3.2× slower* | 518 ms — *1.7× slower* | 316 ms |
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> | JSON pipeline (500k records, 108 MB) | **1,649 ms** | 1,010 ms — *1.6× faster* | 647 ms — *2.5× faster* | 604 ms |
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> the copy at HEAD was regenerated in #7641 on a host where the harness clock was invalid and now reads 0.0 ms in every timing cell
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> | modulo_loop | 93 ms | 95 ms | 95 ms | tie | Integer-modulo accumulation loop (microbenchmark) | | method_calls | 35 ms | 11 ms | 8 ms | loss vs both | Class method dispatch |
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> | binary_trees | 13 ms | 6 ms | 6 ms | loss vs both | Tree allocation and traversal |
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> | matrix_multiply | 19 ms | 33 ms | 33 ms | win vs both | Matrix multiplication | | json_roundtrip | 144 ms | 379 ms | 219 ms | win vs both | Parse and stringify ~1 MB JSON |
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> Lower wall-clock median is better; every row includes complete raw samples and passed correctness checks. Medians within 5% of a peer count as a tie with it.
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/README.md)

> "perry_version": "perry 0.5.1639",   "generated_at": "2026-09-23T01:34:16Z",
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/benchmarks/results/public-node-bun-v1.json)

> "cpu": "Apple M1",
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/benchmarks/results/public-node-bun-v1.json)

> "version": "v22.23.1",
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/benchmarks/results/public-node-bun-v1.json)

> "version": "1.3.14",
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/benchmarks/results/public-node-bun-v1.json)

> "requested_samples": 5,
>
> — [github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f…](https://github.com/PerryTS/perry/blob/18e0d0389e000a3b362c9be4004ec53f75f5f550/benchmarks/results/public-node-bun-v1.json)

</details>
