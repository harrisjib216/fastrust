# cynosure (RingBuf SPSC queue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Thread-per-core primitives whose SPSC ring buffer beat std::mpsc 2.9x on latency and tokio's mpsc 6x across async threads on an M4 Max.

| | |
|---|---|
| **Beats** | std::sync::mpsc::sync_channel, and tokio::sync::mpsc for the async cases (crossbeam, flume, kanal, rtrb, ringbuf and thingbuf also measured) |
| **Claimed result** | u32, capacity 1024. One push plus one pop on one thread: cynosure 2.2 ns vs std::mpsc 6.3 ns (crossbeam 8.5 ns, tokio mpsc 12.1 ns). Single-thread throughput ~420 vs ~130 Melem/s. Two threads busy-spinning: ~450 vs ~140 Melem/s. Two threads blocking: std::mpsc ~250 vs cynosure ~240 Melem/s. Async, two threads: ~90 vs tokio mpsc ~15 Melem/s; async round trip 3.82 µs vs 3.87 µs. cynosure is 2.9x std::mpsc's single-thread latency and 6x tokio's cross-thread async throughput (derived from page data). |
| **Workload** | spsc_compare bench: one push plus one pop on a single thread, interleaved fill and drain, producer and consumer on two threads (busy-spin and blocking), and async producer and consumer on one or two executors, for u32 items with capacity 1024 |
| **Metric** | latency per push+pop, throughput (million elements per second), round-trip latency |
| **Hardware** | Apple M4 Max |
| **OS** | macOS |
| **Toolchain** | Rust stable, --release |
| **Last commit** | 2026-11-08 |
| **Platforms** | Any Rust target with std; optional monoio integration |
| **Install** | cargo add cynosure |
| **Links** | [repository](https://git.zk2u.com/zk2u/cynosure) · [documentation](https://docs.rs/cynosure) · [benchmark](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md) |

## Verdict

On the author's M4 Max, cynosure's single-producer single-consumer ring buffer beat std's bounded sync_channel 2.9x on single-thread latency and 3.2x on 2-thread busy-spin throughput, and ran 6x tokio's mpsc across two async threads (derived from page data). With blocking park and unpark, std's channel was slightly faster (about 250 against 240 Melem/s), cross-core async round trips tied tokio, and the comparison is a one-producer ring against general multi-producer channels.

**Why tier C:** First-party Criterion comparison with the bench code in the repository and the machine stated, but only "Rust stable", no date, a single representative run, and x86 numbers described as very different but not shown.

## Use it when

- Exactly one producer hands items to exactly one consumer, as between pinned threads or cores in a thread-per-core design
- You need an async-aware SPSC queue between executors on different threads

## Skip it when

- You need several producers or consumers: this is SPSC only
- Threads block rather than spin: std's sync_channel was as fast with park and unpark
- Latency is bound by a full park and wake per message, where every contender tied

## How it is fast

RingBuf is a fixed-capacity single-producer single-consumer ring with cache-line-padded head and tail indices, and each side caches the other side's index so most pushes and pops touch no shared cache line. With exactly one producer and one consumer, each index has a single writer, so pushes and pops need no locks; the same ring serves both the sync try_* calls and async push().await and pop().await.

## What it costs

- Fixed capacity chosen at construction
- Single producer and single consumer only

## Problems with the evidence

- One representative run on an Apple M4 Max by the author; the page says x86 results differ markedly
- Compares an SPSC ring with general MPSC and MPMC channels, which do more work
- Running all benches back to back throttled later ones by about 15% on that machine

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Measured on **Apple M4 Max** (aarch64, macOS), Rust stable, `--release`. Numbers are a single representative run
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> (and are very different on x86 — see the memory-ordering notes)
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> Cross-crate comparison via `cargo bench --bench spsc_compare`, against the recognized fast SPSC/MPSC options (`u32`, capacity 1024).
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | **cynosure** | **2.2** |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | std::mpsc | 6.3 | | crossbeam | 8.5 | | flume | 11.1 | | tokio mpsc | 12.1 |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | **cynosure** | **~420** |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | std::mpsc | ~130 |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | **cynosure** | **~450** |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | std::mpsc | ~140 |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | std::mpsc | ~250 | | **cynosure** | **~240** |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | **cynosure** | **~90** | | kanal | ~68 | | tokio mpsc | ~15 |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> | **cynosure** | 3.82 µs | | tokio mpsc | 3.87 µs |
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> A full back-to-back `cargo bench` run thermally throttles the later benches by ~15% on this hardware
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/BENCHMARKS.md)

> It uses the cached-index, cache-line-padded   design of the fastest SPSC rings
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/README.md)

> let (tx, rx) = std::sync::mpsc::sync_channel::<u32>(CAP);
>
> — [git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f30…](https://git.zk2u.com/zk2u/cynosure/raw/commit/fb96695d2f727eb595b8f407e8f300be3bd46176/benches/spsc_compare.rs)

</details>
