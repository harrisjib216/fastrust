# disruptor (LMAX Disruptor port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of the LMAX Disruptor ring buffer; 2x to 8x crossbeam-channel's SPSC throughput in the author's busy-spin benchmark, the top end with batch publication.

| | |
|---|---|
| **Beats** | crossbeam-channel bounded(128) driven with a busy-spinning try_send/try_recv loop; std::sync::mpsc, which the README also names, was not measured |
| **Claimed result** | 2016 MacBook Pro, 2,6 GHz Quad-Core Intel Core i7, SPSC, no pause between bursts: mean latency per element 65 ns vs 32 ns (burst 1), 68 vs 9 ns (burst 10), 29 vs 8 ns (burst 100); throughput 15.2M / s vs 31.7M / s, 14.5M vs 117.3M, 34.3M vs 119.7M (Crossbeam vs Disruptor; the README's improvements are 109%, 709% and 249%). With a 10 ms pause: 19.5M / s vs 31.6M / s, 14.9M vs 114.5M, 33.6M vs 105.0M (about 1.6x, 7.7x and 3.1x) (ratios derived from page data). |
| **Workload** | One producer thread publishes bursts of 1, 10 or 100 i64 events into a 128-slot buffer and spins until a busy-spinning consumer thread has seen the last one, with 0, 1 or 10 ms pauses between bursts; criterion mean per element. |
| **Metric** | latency and throughput |
| **Hardware** | 2016 MacBook Pro, 2.6 GHz quad-core Intel Core i7 |
| **OS** | macOS |
| **Measured** | 2024-06 |
| **Last commit** | 2026-08-08 |
| **Platforms** | All std targets with threads; core pinning through core_affinity |
| **Install** | cargo add disruptor |
| **Links** | [repository](https://github.com/nicholassm/disruptor-rs) · [documentation](https://docs.rs/disruptor) · [benchmark](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/README.md) |

## Verdict

On the author's SPSC benchmark the Disruptor delivers about 2x crossbeam-channel's throughput for single events and 3x to 8x for bursts of 10 or 100. The larger gains come from batch publication, which the Disruptor bench uses while the crossbeam side sends one message at a time. Both sides spin on a dedicated core, so the numbers say nothing about blocking use, and they are from one 2016 laptop.

**Why tier C:** First-party criterion results with the machine named and the benchmark code in the repository; no rustc version, OS version or flags are given, and the README says threads could not be pinned on that Mac.

## Use it when

- Low-latency pipelines that can dedicate a spinning core per consumer, such as trading or market-data systems
- Producers that can publish events in batches
- Fan-out to several interdependent consumers that all read the same events

## Skip it when

- Consumers should block or sleep when idle: the benchmarked BusySpin wait strategy burns a full core
- Ordinary message passing between tasks where std::sync::mpsc or crossbeam-channel is fast enough
- Async code: the Disruptor manages OS threads, not futures

## How it is fast

Events are preallocated in a ring buffer and written in place, so nothing is allocated or moved per message. Producers claim sequence numbers and consumers track their own cursor, publishing a whole batch with one sequence update; consumers can busy-spin on dedicated, pinned cores instead of sleeping and being woken.

## What it costs

- Trades CPU and memory for latency: preallocated buffer and spinning consumers.
- Event types must be preallocated through a factory and are mutated in place rather than sent by value.

## Problems with the evidence

- First-party benchmark on a 2016 MacBook Pro, last updated in June 2024; no rustc version or flags given.
- The Disruptor side uses batch_publish for each burst while crossbeam sends events one by one with try_send, which explains most of the 10- and 100-event gains.
- Both sides busy-spin; crossbeam-channel's blocking send/recv were not measured, nor was std::sync::mpsc, though the README names it.
- The README says thread pinning and core isolation were not possible on the Mac used.
- An independent criterion run by GitHub user Venkat2811 (May 2024, M1 MacBook Pro, disruptor 1.1.0 with BusySpin against a bounded crossbeam channel, 10 million events per producer) found no clear SPSC gain (314.71 vs 326.99 ms) and the Disruptor about 2.9x slower with two producers (792.41 vs 274.54 ms); a comment in that bench says the Disruptor still won on Intel while crossbeam was faster for MPSC on M1 and AMD (ratios derived from page data).

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> The results below of the SPSC benchmark are gathered from running the benchmarks on a 2016 Macbook Pro running a 2,6 GHz Quad-Core Intel Core i7.
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/README.md)

> To provide a somewhat realistic benchmark not only burst of different sizes are considered but also variable pauses between bursts: 0 ms, 1 ms and 10 ms.
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/README.md)

> |           1 |     65 ns |     32 ns |         51% | |          10 |     68 ns |      9 ns |         87% | |         100 |     29 ns |      8 ns |         72% |
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/README.md)

> |           1 |  15.2M / s |   31.7M / s |        109% | |          10 |  14.5M / s |  117.3M / s |        709% | |         100 |  34.3M / s |  119.7M / s |        249% |
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/README.md)

> |           1 | 19.5M / s |  31.6M / s |         62% | |          10 | 14.9M / s | 114.5M / s |        668% | |         100 | 33.6M / s | 105.0M / s |        213% |
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/README.md)

> Furthermore, it's not possible to isolate cores on Mac and pin threads which would produce even more stable results.
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/README.md)

> const DATA_STRUCTURE_SIZE: usize = 128;
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/benches/spsc.rs)

> producer.batch_publish(*size as usize, |iter| {
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/benches/spsc.rs)

> match s.try_send(event) {
>
> — [github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0…](https://github.com/nicholassm/disruptor-rs/blob/08b469143ac8e2db9bdc7c1aba0b143fefd25807/benches/spsc.rs)

> We use 2 producer threads and 1 consumer thread in MPSC & 1 producer thread and 1 consumer thread in SPSC setup.
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/README.md)

> On my `13-inch, M1, 2020, 16 GB MacBook Pro`:
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/README.md)

> crossbeam_spsc          time:   [319.63 ms 326.99 ms 334.20 ms]
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/README.md)

> disruptor_spsc          time:   [291.63 ms 314.71 ms 337.12 ms]
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/README.md)

> crossbeam_mpsc          time:   [264.37 ms 274.54 ms 286.64 ms]
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/README.md)

> disruptor_mpsc          time:   [782.81 ms 792.41 ms 801.15 ms]
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/README.md)

> disruptor = "1.1.0"
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/Cargo.toml)

> let producer_msg_no = 10_000_000;
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/src/disruptor_demo.rs)

> However, this benchmark proves that, disruptor implementation in rust still beats crossbeam on Intel CPUs.  On M1 & AMD, crossbeam is faster in MPSC.
>
> — [github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb483…](https://github.com/Venkat2811/producer-consumer-rust/blob/f4a264109a6cdb4837a8eb71f8fc00eb51ddc645/benches/spsc_mpsc_event_counters.rs)

</details>
