# buffer_sv2 (Stratum V2 BufferPool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Thread-safe pool of reusable byte buffers from the Stratum V2 stack; 4x faster than allocating per message when buffers cross threads, 1.4x single-threaded (2021 numbers).

| | |
|---|---|
| **Beats** | A freshly allocated buffer per message (the crate's own BufferFromSystemMemory), plus a HashMap-based pool written for the comparison |
| **Claimed result** | Single thread, 1,000 operations: BufferPool 7.5006 ms vs no pool 10.274 ms vs HashMap pool 32.593 ms. Buffers sent to another thread: BufferPool 34.660 ms vs no pool 142.23 ms vs HashMap pool 49.790 ms; second threaded variant 80.869 ms vs 194.24 ms. README: "1.4 times faster than no pool" single-threaded and "4 times faster than no pool" threaded. |
| **Workload** | 1,000 iterations of writing random bytes into a buffer, taking it as a slice and dropping it, either in place or after sending it to another thread that waits 1 ms before dropping; pool capacity 5 x 64 KiB |
| **Metric** | time per 1,000 operations (Criterion, ms) |
| **Measured** | 2021-05 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; MSRV 1.75 |
| **Install** | cargo add buffer_sv2 |
| **Links** | [repository](https://github.com/stratum-mining/stratum) · [documentation](https://docs.rs/buffer_sv2) · [benchmark](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md) |

## Verdict

The Criterion output backs the README's ranking: with buffers handed to other threads, BufferPool took 34.660 ms against 142.23 ms without a pool (4.1x), and 7.5006 ms against 10.274 ms single-threaded (1.37x). But the numbers date from the crate's May 2021 introduction with no hardware or toolchain, the README's own prose garbles them ("0.6 times faster than PPool", 192.24 ms where the raw output says 194.24 ms), the two reference pools are described by the authors as completely broken, and a 2026 rerun added to BENCHES.md reports the threaded pool case at 72.790 ms with no matching no-pool run.

**Why tier C:** First-party Criterion benches (benches/pool_benchmark.rs) with raw output committed, but from 2021, with no hardware, OS or compiler stated.

## Use it when

- You frame many short-lived network messages and pass their buffers between threads
- You are building Stratum V2 mining software, where it is the standard buffer layer

## Skip it when

- Buffers stay on one thread and allocation is not a bottleneck, where the measured gain was 1.4x
- You need general-purpose object pooling rather than byte buffers

## How it is fast

Pre-allocates one large region and hands out slices of it in a ring-like back/front mode, tracking which slices are still in use with shared atomic state, so steady-state message framing reuses memory instead of calling the allocator and freeing on another thread.

## What it costs

- Fixed-capacity region; when it is exhausted the pool falls back to system memory
- Uses unsafe code for slice management

## Problems with the evidence

- Results are from May 2021 with no hardware or compiler stated; a 2026 threaded run is not directly comparable
- The README misstates some figures (192.24 ms vs 194.24 ms raw; "0.6 times faster" for a 1.44x gap)
- PPool and MaxEfficiency references are, by the authors' note, broken implementations kept only for benchmarking

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> sample-size-example/with pool                         time:   [7.4963 ms 7.5006 ms 7.5051 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> sample-size-example/without pool                         time:   [10.268 ms 10.274 ms 10.279 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> time:   [32.577 ms 32.593 ms 32.609 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> sample-size-example/with pool thread 1                         time:   [34.626 ms 34.660 ms 34.693 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> sample-size-example/without pool threaded 1                         time:   [142.02 ms 142.23 ms 142.49 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> sample-size-example/with control threaded 1                         time:   [49.762 ms 49.790 ms 49.819 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> sample-size-example/with pool thread 2                         time:   [80.684 ms 80.869 ms 81.052 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> sample-size-example/without pool threaded 2                         time:   [194.18 ms 194.24 ms 194.29 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> sample-size-example/with pool threaded test                                                                                                     time:   [72.104 ms 72.790 ms 73.505 ms]
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/BENCHES.md)

> Average times for 1,000 operations:
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/README.md)

> If the buffer is not sent to another context `BufferPool`, it is 1.4 times faster than no pool, 4.3 time faster than the `PPool`, and 5.7 times slower than max efficiency.
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/README.md)

> If the buffer is sent to other contexts, `BufferPool` is 4 times faster than no pool, 0.6 times faster than `PPool`, and 1.8 times slower than max efficiency.
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/README.md)

> * multi-thread 2 with `BufferFromSystemMemory`: ---------------------- 192.24 ms
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/README.md)

> **Note**: Both `PPool` and `MaxEfficiency` are completely broken and are only useful as references for the benchmarks.
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/README.md)

> send the buffer to another thread   -> wait 1 ms and then drop it
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/README.md)

> let capacity: usize = 2_usize.pow(16) * 5;
>
> — [github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d…](https://github.com/stratum-mining/stratum/blob/11f4a0b7915ef83c426393cb4c3d4f4b2df1744e/sv2/buffer-sv2/benches/pool_benchmark.rs)

> 4.3 time faster than a naive solution
>
> — [users.rust-lang.org/t/bufferpool-fast-pre-allocated-buffers/60186](https://users.rust-lang.org/t/bufferpool-fast-pre-allocated-buffers/60186)

</details>
