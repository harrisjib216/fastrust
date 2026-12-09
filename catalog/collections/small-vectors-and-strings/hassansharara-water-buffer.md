# water_buffer (byte buffer, against bytes::BytesMut)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Raw-pointer byte buffer whose 6-11x lead over BytesMut is confined to byte-at-a-time pushes; bulk writes tie.

| | |
|---|---|
| **Beats** | bytes::BytesMut, pushing bytes with BufMut::put_u8 |
| **Claimed result** | 10M single-byte pushes 10.2 ms vs 66.4 ms (6.49x); 100K mixed operations 5.8 ms vs 63.5 ms (10.88x); preallocated 5.7 ms vs 61.7 ms (10.84x); reallocation stress 10.1 ms vs 69.1 ms (6.86x); bulk writes 39.6 ms vs 39.6 ms (~1.00x); HTTP-style 4KB chunks 46.4 ms vs 46.5 ms |
| **Workload** | 10M put_u8/push calls with and without preallocation, 100K rounds of a 1 KB extend plus 100 pushes, and bulk 100 KB / 4 KB extend_from_slice loops |
| **Metric** | wall time of one run (std::time::Instant) |
| **Hardware** | MacBook Pro (M-series/Intel) |
| **OS** | macOS |
| **Toolchain** | Release mode |
| **Last commit** | 2026-03-09 |
| **Platforms** | Any Rust target |
| **Install** | cargo add water_buffer |
| **Links** | [repository](https://github.com/HassanSharara/water_buffer) · [documentation](https://docs.rs/water_buffer) · [benchmark](https://github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a6b976fe0604f541e/README.md) |

## Verdict

Every 6-11x win in the table is a loop of single-byte pushes (the 'mixed' case is 100 pushes per 1 KB extend, so it is push-dominated too); bulk extends and 4 KB streaming tie. Each case is one Instant-timed run after one warm-up with no black_box on the result, the machine is given only as 'M-series/Intel', and plain Vec<u8>::push, the natural fast path for byte-at-a-time writes, is not compared.

**Why tier C:** First-party; the benchmark example is public but times each case once with Instant, and the hardware is not identified.

## Use it when

- Building buffers one byte at a time in a hot loop where BytesMut's per-call overhead shows up in profiles

## Skip it when

- Bulk reads and writes (extend_from_slice), where it measured the same as BytesMut
- You need BytesMut's zero-copy split/freeze into Bytes for networking code
- A plain Vec<u8> would do

## How it is fast

push writes through a raw pointer with an inlined capacity check and 1.5x growth, whereas BytesMut::put_u8 goes through the generic BufMut put_slice path with reserve and shared-buffer bookkeeping on every call.

## What it costs

- Built on raw-pointer unsafe code in place of the widely used bytes crate

## Problems with the evidence

- Single Instant-timed run per case, no black_box on the buffers
- Hardware given only as 'M-series/Intel'
- Vec<u8> not compared

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Tested on: MacBook Pro (M-series/Intel), Rust 1.70+
>
> — [github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a…](https://github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a6b976fe0604f541e/README.md)

> | **10M Single-Byte Pushes** | 10.2 ms | 66.4 ms | **6.49x faster** ⚡ | | **100K Mixed Operations** | 5.8 ms | 63.5 ms | **10.88x faster** ⚡ | | **Preallocated Buffer** | 5.7 ms | 61.7 ms | **10.84x faster** ⚡ | | **Reallocation Stress** | 10.1 ms | 69.1 ms | **6.86x faster** ⚡ | | **Bulk Writes (10K×100KB)** | 39.6 ms | 39.6 ms | **~1.00x (tie)** 🤝 | | **HTTP Streaming (4KB chunks)** | 46.4 ms | …
>
> — [github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a…](https://github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a6b976fe0604f541e/README.md)

>     // Warmup     test_fn();      let start = Instant::now();     test_fn();     let duration = start.elapsed();
>
> — [github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a…](https://github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a6b976fe0604f541e/examples/benchmark.rs)

> println!("Test 3: Mixed Operations (100K iterations: extend + 100 pushes + clear)");
>
> — [github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a…](https://github.com/HassanSharara/water_buffer/blob/ec6ad2677dc01aaebd53823a6b976fe0604f541e/examples/benchmark.rs)

</details>
