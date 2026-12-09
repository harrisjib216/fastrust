# omango (bounded SPSC/MPMC queues)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Lock-free bounded and unbounded SPSC/MPMC queues plus WaitGroup and single-flight helpers; chart-only claims of beating std's sync_channel and crossbeam-channel.

| | |
|---|---|
| **Beats** | std::sync::mpsc::sync_channel (also crossbeam-channel, flume, ringbuf and rtrb) |
| **Claimed result** | 'faster than std::mpsc::sync_channel'; charts: MPSC blocking 1.4 ms vs std 5.7 ms and crossbeam 2.1 ms, MPSC non-blocking 1.7 ms vs std 2.9 ms and crossbeam 2.1 ms, SPSC non-blocking 170 µs vs std 191 µs, SPSC blocking 187 µs vs 191 µs, MPMC 1.3 ms vs crossbeam 1.4-1.5 ms (numbers only in chart images, derived from page data) |
| **Workload** | Sending integers through a bounded queue of capacity 1024 between threads (10,240 to 102,400 messages per run), blocking and try_send/try_recv variants |
| **Metric** | Time per benchmark run (criterion) |
| **Hardware** | Intel Core i7 (4 cores) with Windows 11, and Apple M1 (8 cores) with macOS Big Sur 11.3; the charts do not say which |
| **OS** | Windows 11 or macOS 11.3 |
| **Measured** | 2024-03 |
| **Last commit** | 2024-10-13 |
| **Platforms** | Any (MSRV 1.57) |
| **Install** | cargo add omango |
| **Links** | [repository](https://github.com/tqtrungse/omango) · [documentation](https://docs.rs/omango) · [benchmark](https://github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d0b8b1d/README.md) |

## Verdict

The README says omango's queues are 'faster than std::mpsc::sync_channel' and the other bounded queues, but the evidence is four bar-chart images: MPSC 1.4 ms against 5.7 ms for std when blocking and 1.7 against 2.9 ms when not, and SPSC 170 against 191 µs, within a few percent when blocking. The charts do not say which of the two listed machines produced them, the runs are millisecond-scale, the lead over crossbeam-channel is 10-35%, and std's mpsc has used crossbeam's algorithm since Rust 1.67, a year before these 2024 charts.

**Why tier D:** First-party criterion benchmarks are in the repository, but results are published only as chart images, with two machines listed and no rustc version.

## Use it when

- You also want Go-style WaitGroup or single-flight request coalescing from the same crate

## Skip it when

- General channel use: std::sync::mpsc and crossbeam-channel are maintained, widely used and within noise in these charts
- You need select! over several channels

## How it is fast

Array-based queues following Dmitry Vyukov's bounded MPMC design with per-slot sequence numbers; the MPMC variant waits before retrying under contention while the SPSC variant spins immediately.

## What it costs

- Smaller user base than crossbeam-channel or flume
- No select support

## Problems with the evidence

- Numbers only in chart images, machine not identified per chart
- std::sync::mpsc has been based on crossbeam-channel since Rust 1.67 (January 2023), so the std-vs-crossbeam gap in the charts is suspect
- Microsecond- to millisecond-scale runs

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> It is faster than [std::mpsc::sync_channel](https://github.com/rust-lang/rust/tree/master/library/std/src/sync/mpsc)
>
> — [github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d…](https://github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d0b8b1d/README.md)

> Tests were performed on an Intel Core I7 with 4 cores running Windows 11 and M1 with 8 cores running macOS BigSur 11.3.
>
> — [github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d…](https://github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d0b8b1d/README.md)

> # <img src="./misc/MPSC.png" alt="Omango benchmarks MPSC" width="100%"/>
>
> — [github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d…](https://github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d0b8b1d/README.md)

> Both `SPSC` and `MPMC` queue are implemented based on pseudocode of [Dmitry Vyukov]
>
> — [github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d…](https://github.com/tqtrungse/omango/blob/343abbc3fd19e7b57dc3009c9859f2312d0b8b1d/README.md)

</details>
