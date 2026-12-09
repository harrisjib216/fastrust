# Pyroxide (Rust task engine for Python, isolated processes and WASM, PyPI: pyro3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Thread pools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, wasmtime)` · `MIT OR Apache-2.0` · 🟡 stale

> A Rust task engine for Python that roughly matches the standard executors, beating them only on some batches and on warm WASM calls.

| | |
|---|---|
| **Beats** | concurrent.futures ThreadPoolExecutor and ProcessPoolExecutor (4 workers); direct wasmtime-py |
| **Claimed result** | 3.14, 32 CPU tasks: @task 55.49 ms vs ThreadPoolExecutor 65.20 ms, ProcessPoolExecutor 17.79 ms vs isolated 19.22 ms; 1,000 trivial tasks: ThreadPoolExecutor 6.29 ms vs @task 18.25 ms, isolated 52.35 vs ProcessPoolExecutor 157.46 ms; warm WASM 47.57 vs 80.24 µs |
| **Workload** | Batches of CPU-bound and trivial Python tasks on 4 workers; native and WASM call boundaries |
| **Metric** | median batch time |
| **Hardware** | Apple M1 Pro, 8 cores |
| **OS** | macOS 15.7.4 |
| **Toolchain** | CPython 3.14.6 and 3.14.6t |
| **Measured** | 2026-07-27 |
| **Last commit** | 2026-07-30 |
| **Platforms** | CPython 3.10+ wheels |
| **Install** | pip install pyro3 |
| **Links** | [repository](https://github.com/emivvvvv/pyroxide) · [documentation](https://emivvvvv.github.io/pyroxide/) · [benchmark](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/benchmark_results/README.md) |

## Verdict

The README makes modest claims, and the committed summaries (30 blocks per cell, Apple M1 Pro) back them. On 3.14, 32 CPU tasks take 55.49 ms with @task vs 65.20 ms with ThreadPoolExecutor, but ProcessPoolExecutor is fastest at 17.79 ms, ahead of Pyroxide isolated at 19.22 ms. On 1,000 trivial tasks ThreadPoolExecutor wins outright (6.29 ms vs 18.25 ms). Pyroxide isolated beats ProcessPoolExecutor there (52.35 vs 157.46 ms). The README omits the free-threaded 3.14t trivial-task row in the same committed summary, where isolated is slower than ProcessPoolExecutor: 74.66 vs 58.06 ms (from the summary JSON). That contradicts the general 'lower overhead in the small-task batch'. A warm WASM call is faster than a direct wasmtime-py host (47.57 vs 80.24 µs), and scheduled native calls cost about 3x a direct binding.

**Why tier A:** First-party, with a committed harness, summary JSON with confidence intervals, stated hardware and Python versions.

## Use it when

- You want one task API across Python, subprocess isolation, WASM and C ABI libraries

## Skip it when

- You only need a thread or process pool (concurrent.futures is as fast or faster)

## How it is fast

Schedules Python, isolated-process, native and WASM tasks from one embedded Rust engine with batching, instead of separate executor stacks.

## What it costs

- Scheduled native calls cost about 3x a direct binding

## Problems with the evidence

- Wins are workload-specific
- README omits the 3.14t trivial-task row where isolated loses

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | 3.14, 32 CPU tasks | 65.20 ms | 55.49 ms | **17.79 ms** | 19.22 ms |
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/README.md)

> | 3.14, 1,000 trivial tasks | **6.29 ms** | 18.25 ms | 157.46 ms | 52.35 ms |
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/README.md)

> | Warm WebAssembly call, same 1 KiB workload | **47.57 µs** | Direct `wasmtime-py` host: 80.24 µs |
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/README.md)

> | Scheduled native call, 1 KiB Rust workload | 22.56 µs | Direct PyO3, nanobind, CFFI, and ctypes: 7.26-8.59 µs |
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/README.md)

> Close to `ProcessPoolExecutor` on CPU work, with lower   overhead in the small-task batch
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/README.md)

> Apple M1 Pro, 8 physical / 8 logical cores
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/benchmark_results/README.md)

> "median_seconds": 0.05805550050081365
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/benchmark_results/local/python-3.14t-2026-07-27.summary.json)

> "median_seconds": 0.07465793749997829
>
> — [github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2c…](https://github.com/emivvvvv/pyroxide/blob/28d1881bd07f34626810109035cc71c2cb85753d/benchmark_results/local/python-3.14t-2026-07-27.summary.json)

</details>
