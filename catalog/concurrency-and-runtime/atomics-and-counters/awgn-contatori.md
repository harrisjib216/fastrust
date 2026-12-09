# contatori (sharded atomic counters, against a single AtomicU64)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Atomics and concurrent counters](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Sharded, cache-line-padded counters and stats: about 100x the throughput of one contended AtomicU64 with 8 writer threads.

| | |
|---|---|
| **Beats** | A single shared AtomicU64 incremented with fetch_add from every thread (and OpenTelemetry's Counter) |
| **Claimed result** | 8 threads × 100,000 increments: AtomicU64 22.10 ms (36.20 Melem/s) vs sharded 0.221 ms (3.61 Gelem/s), ~100x–137x faster; Local batch of 256 0.023 ms. OpenTelemetry Counter 30.33 ms vs 0.227 ms, ~134x |
| **Workload** | 8 persistent worker threads each incrementing one shared counter 100,000 times; labeled-counter variants against OpenTelemetry |
| **Metric** | time per batch and elements/s (Criterion) |
| **Last commit** | 2026-11-17 |
| **Platforms** | Any Rust target with atomics; no required dependencies |
| **Install** | cargo add contatori |
| **Links** | [repository](https://github.com/awgn/contatori) · [documentation](https://docs.rs/contatori) · [benchmark](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md) |

## Verdict

With 8 threads each adding 100,000 times, a single AtomicU64 took 22.10 ms against 0.221 ms for the sharded counter, about 100x, which is the expected size of the cache-line-bouncing penalty that per-thread shards remove; batching locally (256 per flush) adds another ~10x. The cost moves to reads, which sum every shard, and the OpenTelemetry comparisons (134-13,000x) set a full metrics SDK with attribute handling against a bare counter.

**Why tier C:** First-party Criterion benches with persistent worker threads (no spawn in the timed region) are in the repository, but the machine, OS and rustc version are not stated.

## Use it when

- Hot counters, gauges or histograms updated from many threads (request counts, metrics)
- Replacing per-event OpenTelemetry counter calls in hot paths with an aggregate exported later

## Skip it when

- Single-threaded or lightly contended counters, where one atomic is already cheap
- Counters read as often as they are written, since every read sums all shards

## How it is fast

Each thread maps to one of 64 cache-line-padded (128-byte) shards and updates it with a relaxed atomic add, so writers stop fighting over one cache line; Local<T> wrappers batch increments in a plain integer and flush every N; reads sum the shards.

## What it costs

- 64 padded shards per counter (8 KB) instead of 8 bytes
- Reads are O(shards) and not a single atomic snapshot

## Problems with the evidence

- No hardware stated
- OpenTelemetry comparisons are against a full SDK instrument, not a bare atomic

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked with 8 persistent worker threads (`8 threads × 100,000 increments`):
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> AtomicU64 (single)     ████████████████████████████████████████  22.10 ms
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> (36.20 Melem/s)
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> Unsigned (sharded)     ▍                                         0.221 ms
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> (3.61 Gelem/s)
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> Local<Unsigned>        ▏                                         0.023 ms
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> (batch = 256)
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> Sharded vs AtomicU64:  ~100x–137x faster
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> OpenTelemetry Counters  Benchmarked with 8 persistent worker threads (`8 threads × 100,000 increments`):  ```text ┌─────────────────────────────────────────────────────────────────────────────┐ │              Counter Performance: Contatori vs OpenTelemetry                │ │                        (8 threads × 100,000 increments)                     │ ├─────────────────────────────────────────────…
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> contatori Monotone     ▍                                         0.227 ms
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> Speedup: ~134x (sharded)
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

> Every shard is wrapped in a 128-byte aligned `CachePadded` slot
>
> — [github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4…](https://github.com/awgn/contatori/blob/8c5194f1be27582805fdf7e914a0b97f08b4eb9f/README.md)

</details>
