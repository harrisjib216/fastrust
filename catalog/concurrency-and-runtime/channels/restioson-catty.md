# catty (oneshot channel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Minimal oneshot channel that creates and sends about twice as fast as futures::oneshot in an uncontended single-thread microbenchmark.

| | |
|---|---|
| **Beats** | futures::channel::oneshot from the futures crate |
| **Claimed result** | create 32.594 ns vs 70.979 ns (2.2x, derived from page data); send + block_on receive 99.065 ns vs 146.76 ns (1.5x, derived from page data); send only 39.206 ns vs 80.384 ns (2.1x, derived from page data) |
| **Workload** | Single-threaded: create a oneshot channel, send a u32, and (in the oneshot case) receive it with pollster::block_on |
| **Metric** | time per operation (criterion median) |
| **Last commit** | 2023-09-28 |
| **Platforms** | Any Rust target with alloc |
| **Install** | cargo add catty |
| **Links** | [repository](https://github.com/Restioson/catty) · [documentation](https://docs.rs/catty) · [benchmark](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md) |

## Verdict

The criterion numbers hold for what they measure: creating a channel 32.6 ns vs 71.0 ns, send-and-await 99.1 ns vs 146.8 ns, send only 39.2 ns vs 80.4 ns. But every case runs on one thread with pollster and no contention, so it times allocation and the uncontended path only; catty guards its slot with a spin mutex, which the benchmark never stresses across threads. The figures date from 2020 against futures 0.3.5, tokio::sync::oneshot is not compared, and the last release was in 2022.

**Why tier C:** First-party criterion benchmark in the repository; no hardware, toolchain or date given.

## Use it when

- Many short-lived oneshot replies (actor-style request/response) where channel creation shows up in profiles

## Skip it when

- Sender and receiver contend on different threads under heavy load: the spin mutex is untested there
- You already depend on tokio: tokio::sync::oneshot was not compared

## How it is fast

One Arc holding a spin-mutex-guarded slot and waker, without the cancellation and extra waker bookkeeping that futures::oneshot carries.

## What it costs

- Fewer features than futures::oneshot (no cancellation notification)
- Spin lock instead of a parking primitive

## Problems with the evidence

- Single-threaded, uncontended benchmark only
- Baseline is futures 0.3.5 from 2020
- No hardware or toolchain stated

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Catty is faster, simpler, and more lightweight than
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md)

> create-futures          time:   [70.934 ns 70.979 ns 71.045 ns]
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md)

> create-catty            time:   [32.549 ns 32.594 ns 32.650 ns]
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md)

> oneshot-futures         time:   [146.45 ns 146.76 ns 147.09 ns]
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md)

> oneshot-catty           time:   [98.497 ns 99.065 ns 99.686 ns]
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md)

> send-futures            time:   [80.163 ns 80.384 ns 80.680 ns]
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md)

> send-catty              time:   [39.064 ns 39.206 ns 39.354 ns]
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/README.md)

> let (tx, rx) = catty::oneshot();         tx.send(black_box(10u32)).unwrap();         assert_eq!(pollster::block_on(rx), Ok(10));
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/benches/basic.rs)

> spin = { version = "0.9.8", default-features = false, features = ["spin_mutex"] }
>
> — [github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a…](https://github.com/Restioson/catty/blob/2e33f3229c47dc70fd20b447eedc5810f1a76629/Cargo.toml)

</details>
