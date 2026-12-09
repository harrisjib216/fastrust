# RingAl (ring buffer allocator, against Vec<u8> on the system allocator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Ring-buffer allocator for short-lived byte buffers; 1.3-2.8x faster than Vec<u8> in unpublished, pre-0.3 benchmarks on macOS.

| | |
|---|---|
| **Beats** | Vec<u8> buffers from the macOS system allocator, freed in batches on another thread |
| **Claimed result** | Fixed buffers: 10,000,000 x 64 B 696.7 ms vs 998.0 ms (1.43x); 1,000,000 x 131,072 B 1,709.0 ms vs 3,960.0 ms (2.32x). Extendable: 10,000,000 x 1,024 B 1,164.0 ms vs 3,228.0 ms (2.77x); README: gains range from 1.34x to 2.77x |
| **Workload** | Allocate a buffer, write a random number of bytes up to the buffer size, send it to another thread over a channel, and drop buffers there in batches; 1-10 million iterations |
| **Metric** | mean wall time (hyperfine, 10 runs) |
| **Hardware** | Apple M2 MacBook Air, 16 GB |
| **OS** | macOS |
| **Measured** | 2024-12 |
| **Last commit** | 2024-12-27 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add ringal |
| **Links** | [repository](https://github.com/bmuddha/ringal) · [documentation](https://docs.rs/ringal) · [benchmark](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/README.md) |

## Verdict

The README reports RingAl 1.34-2.77x faster than Vec<u8> across ten allocate-write-send-drop scenarios on an M2 MacBook Air (e.g. 1,164.0 ms vs 3,228.0 ms for 10 million chunked 1 KiB writes), but the benchmark program is not in the repository, so the scenario cannot be rerun, and the times are whole-process hyperfine means that include random data generation and channel traffic. The table was written on 24 December 2024, before 0.3.0 changed the guard words to atomic operations two days later, and was carried into the current README unchanged, so it describes an earlier implementation. Only the macOS allocator was compared, not jemalloc, mimalloc or a buffer pool.

**Why tier C:** First-party; hardware and method (hyperfine, 10 runs) are stated, but the benchmark code is unpublished and predates the current synchronisation scheme.

## Use it when

- Many short-lived byte buffers released in roughly allocation order, e.g. network message staging

## Skip it when

- Long-lived buffers, which jam the ring
- You need numbers from your own allocator (jemalloc, mimalloc) or a buffer pool

## How it is fast

Carves buffers out of a preallocated ring and frees them by flipping a guard word, so allocation and release avoid the general-purpose allocator and cross-thread frees are cheap.

## What it costs

- Heavy unsafe code; memory is reused only once earlier buffers are freed

## Problems with the evidence

- Benchmark program not published
- Numbers predate the 0.3.0 switch to atomic guards
- macOS allocator only
- No commits since December 2024

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Comparisons between `RingAl` and the system allocator (`Vec<u8>`) show performance gains in various scenarios.
>
> — [github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17…](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/README.md)

> | 10,000,000 | 64         | 64          | 696.7       | 998.0    | 1.43x      |
>
> — [github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17…](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/README.md)

> | 1,000,000  | 131,072    | 1,024       | 1,709.0     | 3,960.0  | 2.32x      |
>
> — [github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17…](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/README.md)

> | 10,000,000 | 1,024      | 64          | 1,164.0     | 3,228.0  | 2.77x      |
>
> — [github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17…](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/README.md)

> 2. Gains range from 1.34x to 2.77x.
>
> — [github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17…](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/README.md)

> Benchmarks done with hyperfine, running each case 10 times. Shown times are averages.  - **Device:** Apple MacBook Air - **Processor:** Apple M2 - **Memory:** 16 GB RAM
>
> — [github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17…](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/README.md)

> 3. Send the buffer to another thread via unbounded channel, to prevent immediate deallocation 4. After enough buffers are collected on other thread, drop them all in one batch
>
> — [github.com/bmuddha/ringal/blob/e7e102764ab0f5356a3394912edd25719d93…](https://github.com/bmuddha/ringal/blob/e7e102764ab0f5356a3394912edd25719d939f93/README.md)

> pub(crate) struct Guard(&'static AtomicUsize);
>
> — [github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17…](https://github.com/bmuddha/ringal/blob/42897f2afa63411892d4f02a2a5ef8f0ab17439d/src/header.rs)

</details>
