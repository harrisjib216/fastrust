# smol

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Async runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Small async runtime from the smol-rs crates; 2.5-3.6x lower ping-pong latency than Tokio's multi-threaded runtime at high message rates in third-party tests, no gain at low rates.

| | |
|---|---|
| **Beats** | Tokio's default multi-threaded runtime (Runtime::new / #[tokio::main]): Tokio 1.17 in Zenoh's 2022 test, Tokio 1.47.1 in the 2025 rerun |
| **Claimed result** | Laptop rerun (net-benchmark), median RTT of a 64-byte TCP ping-pong in microseconds, smol vs Tokio: unthrottled 14.33 vs 35.31, 10 kHz 23.77 vs 36.18, 1 kHz 31.14 vs 112.44, 100 Hz 243.60 vs 265.34, 10 Hz 317.84 vs 296.08. Zenoh's original test: async_std and smol 'quite close to the standard library', while 'Tokio introduces 8µs additional latency in localhost and 10µs over the network' and reaches 'its limit ~18µs with 100 msg/s'. Tokio's median is 2.5x, 1.5x, 3.6x, 1.09x and 0.93x smol's at those five rates (derived from page data). |
| **Workload** | Single-connection TCP (and UDP) ping-pong with 64-byte messages: the ping side sends, waits for the echo and records the round trip, at fixed message rates from 10 Hz to back to back; 2022 runs also added 10 to 1000 CPU-bound tasks and ran over a 100 GbE link. |
| **Metric** | latency |
| **Hardware** | 2025: AMD Ryzen 7 7840U laptop. 2022: two AMD Ryzen 5800X @ 4.0GHz workstations, 32 GB, 100GbE (Mellanox ConnectX-6 Dx) |
| **OS** | 2025: NixOS 25.11 x86_64. 2022: Ubuntu 20.04.3 LTS, kernel 5.4.0-96-generic |
| **Toolchain** | Release profile with lto = "fat", codegen-units = 1, opt-level = 3, panic = "abort"; smol 2.0.2 vs Tokio 1.47.1 (2025), smol 1.2.5 vs Tokio 1.17.0 (2022); rustc version not stated |
| **Measured** | 2025-09-16 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Linux, macOS, Windows, BSDs (epoll, kqueue, IOCP/wepoll through polling) |
| **Install** | cargo add smol |
| **Links** | [repository](https://github.com/smol-rs/smol) · [documentation](https://docs.rs/smol) · [benchmark](https://ithelp.ithome.com.tw/articles/10381523) |

## Verdict

In Zenoh's 2022 ping-pong latency test and a 2025 rerun adapted from it, smol's median round trip was 2.5x lower than Tokio's when messages were sent back to back and 3.6x lower at 1,000 messages a second, but the gap narrowed to 1.09x at 100 messages a second and Tokio was lower at 10. Only one-connection latency was measured, against Tokio's multi-threaded runtime rather than its current-thread one; there is no throughput comparison, and smol itself claims only parity. Zenoh later moved to Tokio anyway.

**Why tier B:** Independent of smol's authors: Zenoh's team (rust-async-net-eval) and the 2025 rerun's author (net-benchmark) published the ping-pong code with release flags in Cargo.toml, crate versions and the machines stated. No rustc version is stated, the 2022 results for smol are only in charts, and the 2025 rerun is one laptop.

## Use it when

- Latency-sensitive request-response loops on a few connections, especially when driven from block_on
- Libraries or small binaries that want a small, runtime-agnostic dependency tree (the async-std maintainers point users here)

## Skip it when

- Low message rates: at 10 Hz Tokio's median RTT was lower (296.08 vs 317.84 µs)
- Code built on the Tokio ecosystem (hyper, tonic, axum) that would need the async-compat adapter
- Many-connection throughput work, which no published test compared

## How it is fast

smol is a thin layer over async-executor, async-io and blocking. block_on runs the main future on the calling thread and lets that thread drive the epoll/kqueue reactor itself, so a single-connection request-response loop wakes on the same thread that polls I/O. Tokio's default multi-threaded runtime polls I/O on worker threads and hands wakeups across threads, which adds microseconds per round trip in this kind of test.

## What it costs

- Smaller ecosystem than Tokio; Tokio-based crates need async-compat.
- The global executor behind smol::spawn runs on one thread unless SMOL_THREADS is set, so CPU-heavy tasks need explicit configuration.
- Fewer built-in tools (tracing integration, task metrics, console) than Tokio.

## Problems with the evidence

- Both tests compare Tokio's multi-threaded runtime with smol's block_on; Tokio's current_thread runtime, the like-for-like single-threaded setup, was not tested.
- Latency of one connection only; no throughput, fan-out or many-connection measurement.
- The 2022 per-runtime results are in chart images; the text gives only Tokio's gap to async_std.
- The 2025 numbers are from one laptop and one run, and the repository's README table from a separate run differs slightly.
- smol's own README has only ever claimed parity ('On par with async-std and Tokio' in 2020), and its last crates.io release, 2.0.2, is from September 2024.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-05</summary>

> 頻率 async-std smol std tokio
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> 10 Hz 340.75 317.84 229.98 296.08
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> 100 Hz 239.11 243.60 238.42 265.34
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> 1 KHz 31.42 31.14 25.43 112.44
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> 10 KHz 22.30 23.77 23.37 36.18
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> 無限 Hz 14.43 14.33 11.00 35.31
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> 64 bytes 負載的 P50 (中位數) RTT (微秒)
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> CPU: AMD Ryzen 7 7840U w/ Radeon 780M Graphics (16) @ 5.132GHz
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> Zenoh 最終還是轉向 Tokio
>
> — [ithelp.ithome.com.tw/articles/10381523](https://ithelp.ithome.com.tw/articles/10381523)

> This test is adapted from this [blog](https://zenoh.io/blog/2022-04-14-rust-async-eval/)
>
> — [github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a35…](https://github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a353dc09c6809bb7c/README.md)

> tokio = { version = "1.47.1", features = ["full"] } async-std = "1.13.1" smol = "2.0.2"
>
> — [github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a35…](https://github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a353dc09c6809bb7c/Cargo.toml)

> lto="fat" codegen-units=1 opt-level=3
>
> — [github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a35…](https://github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a353dc09c6809bb7c/Cargo.toml)

> Our evaluation shows async_std and smol are quite close to the standard library and outperform it on some workloads. On the other hand, Tokio seems to reach very soon its limit ~18µs with 100 msg/s and it shows no differences between TCP and UDP.
>
> — [zenoh.io/blog/2022-04-14-rust-async-eval/](https://zenoh.io/blog/2022-04-14-rust-async-eval/)

> As it stands, Tokio introduces 8µs additional latency in localhost and 10µs over the network.
>
> — [zenoh.io/blog/2022-04-14-rust-async-eval/](https://zenoh.io/blog/2022-04-14-rust-async-eval/)

> AMD Ryzen 5800X @ 4.0GHz, 32 GB of RAM, running Ubuntu 20.04.3 LTS with Kernel 5.4.0-96-generic
>
> — [zenoh.io/blog/2022-04-14-rust-async-eval/](https://zenoh.io/blog/2022-04-14-rust-async-eval/)

> smol = "1.2.5"
>
> — [github.com/ZettaScaleLabs/rust-async-net-eval/blob/335cd3909e8f34f2…](https://github.com/ZettaScaleLabs/rust-async-net-eval/blob/335cd3909e8f34f2db333974b9b18c21d5008d96/smol-ping-tcp/Cargo.toml)

> tokio = { version = "1.17.0", features = ["full"] }
>
> — [github.com/ZettaScaleLabs/rust-async-net-eval/blob/335cd3909e8f34f2…](https://github.com/ZettaScaleLabs/rust-async-net-eval/blob/335cd3909e8f34f2db333974b9b18c21d5008d96/tokio-ping-tcp/Cargo.toml)

> fn run_tokio(args: Args, flag: Arc<AtomicBool>) {     tokio::runtime::Runtime::new()
>
> — [github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a35…](https://github.com/YuanYuYuan/net-benchmark/blob/f9b35954838d499f17f8b76a353dc09c6809bb7c/src/main.rs)

> * Fast - On par with async-std and Tokio.
>
> — [github.com/smol-rs/smol/blob/d0201f388528c91373b808a5f03521d7393be6…](https://github.com/smol-rs/smol/blob/d0201f388528c91373b808a5f03521d7393be6e5/README.md)

</details>
