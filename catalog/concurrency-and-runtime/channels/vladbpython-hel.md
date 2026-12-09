# hel-rs (Hybrid Event Link)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A sharded bounded MPMC/SPSC channel with one API for sync and async, charted ahead of sharded crossbeam-channel and flume on dedicated cores.

| | |
|---|---|
| **Beats** | crossbeam-channel 0.5 bounded channels (one per shard, routed by the same key hash) and flume 0.12 |
| **Claimed result** | Charts only: hel's key-routed and round-robin sharded channels plotted above sharded crossbeam-channel and flume in messages per second for sync and async MPMC. The only figures in text are its own SPSC shards on an Apple M2 Max: '~250 M/s per element, ~410 M/s batched' |
| **Workload** | One million Binance trade-tick structs (~80 B, Copy) per run, sent through MPMC and SPSC configurations with varying producer and shard counts, sync threads and Tokio tasks. |
| **Metric** | throughput |
| **Hardware** | Intel Core i9 (T2 Mac, 2.3 GHz, 8 cores) under Ubuntu 26.04 and macOS; Apple M2 Max (from chart titles and README) |
| **OS** | Ubuntu 26.04 and macOS |
| **Measured** | 2026 |
| **Last commit** | 2026-10-13 |
| **Platforms** | Any; tuned for dedicated cores on Linux and macOS |
| **Install** | cargo add hel-rs |
| **Links** | [repository](https://github.com/vladbpython/hel) · [documentation](https://docs.rs/hel-rs) · [benchmark](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md) |

## Verdict

The README's charts show hel's sharded MPMC ahead of equally sharded crossbeam-channel and well ahead of flume in sync and Tokio async runs on an 8-core Intel and on Apple machines. The figures exist only as chart images, the gain comes from splitting one queue into independent per-core rings (which gives per-shard rather than global FIFO ordering), and the author recommends crossbeam or flume instead on cloud VMs with shared vCPUs.

**Why tier D:** First-party; benchmark code is public, but every comparison number is in chart images, with hardware only in the chart titles.

## Use it when

- Many producers and consumers on dedicated physical cores, where per-key ordering is enough
- Code that needs the same channel from sync threads and async tasks, plus a worker pool that does not lose messages on handler panics

## Skip it when

- Cloud VMs with shared vCPUs: the author recommends crossbeam or flume there
- You need an unbounded queue, broadcast, global FIFO across all producers, or native select over several channels

## How it is fast

Instead of one ring shared by every producer, hel creates N independent Vyukov-style bounded rings and routes each message by key or round-robin, so producers rarely contend on the same tail index and SPSC shards need plain stores instead of CAS. Batched send/receive amortizes the atomic traffic further.

## What it costs

- Memory grows with capacity times shard count
- Capacity must be a power of two; fan-in through recv_any() is slower than dedicated consumers

## Problems with the evidence

- No numbers in text for the comparisons; the charts are the only source
- Sharding changes semantics: ordering holds per shard or key, not across the whole channel
- Results depend on matching shard count to physical cores; the README notes 16 shards already slower on a 12-core M2 Max

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> A high-performance sharded bounded MPMC/SPSC channel library for Rust with unified sync and async API.
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md)

> hel is also sharded. Instead of one ring buffer shared by all producers, hel creates N independent ring buffers.
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md)

> > Benchmarks use 1 000 000 messages per run; payload is a Binance trade tick (Copy struct, &'static str fields, ~80 B). Higher is better.
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md)

> !intel_linux_sync_mpmc
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md)

> **Apple M2 Max (8 P-cores + 4 E-cores):**
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md)

> 8 shards -> best for SPSC too (~250 M/s per element, ~410 M/s batched);
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md)

> For cloud VMs with shared vCPUs, consider crossbeam or flume.
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/README.md)

> .map(|_| crossbeam_channel::bounded::<Trade>(1024))
>
> — [github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef…](https://github.com/vladbpython/hel/blob/7367110ce334a8173b5d2580199fa59ddef0109a/benches/trade_bench.rs)

</details>
