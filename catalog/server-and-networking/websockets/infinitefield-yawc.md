# yawc (Yet Another WebSocket Crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [WebSockets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> WebSocket library with compression and HTTP/2 support; 1.25-1.41x tokio-tungstenite's throughput in its authors' run, with tuned buffers and batched replies.

| | |
|---|---|
| **Beats** | tokio-tungstenite 0.30.0, with its default adapter for one message in flight and a feed-then-flush batched adapter for pipelined messages |
| **Claimed result** | Messages per second, yawc tuned vs tokio-tungstenite 0.30.0 (2026-10-02, Unix sockets, server on one thread): echo 20 B, 64 connections, window 1: 299,871 vs 218,543; echo 1 KiB, 16 connections, window 1: 269,074 vs 205,838; echo 1 KiB, window 16: 1,838,982 vs 1,466,336; echo 1 KiB in two fragments, window 16: 1,527,572 vs 1,182,136; telemetry 1 KiB, window 1: 273,549 vs 207,178; telemetry 1 KiB, window 16: 2,087,904 vs 1,636,646; telemetry 20 B, window 16: 2,865,171 vs 2,026,108. Reusing the acknowledgement buffer took the 20 B telemetry case from 2.60M to 2.87M messages/s. Ratios over tokio-tungstenite: 1.37x, 1.31x, 1.25x, 1.29x, 1.32x, 1.28x and 1.41x (derived from page data) |
| **Workload** | Echo and a small stateful telemetry service (sum 32-bit readings, return a 24-byte acknowledgement) over Unix sockets, binary messages of 20 B or 1 KiB, 16 or 64 connections. Window 1 waits for each reply; window 16 pipelines 16 requests per connection. The server runs one thread on its own physical core, the load generator four workers; values are medians of five randomized 2-second samples after 0.5 s warmup. |
| **Metric** | throughput |
| **Hardware** | Not named; the machine has 32 logical CPUs |
| **OS** | Linux |
| **Toolchain** | Release build of benches/comparison with locked tokio 1.53.1, tokio-tungstenite 0.30.0 and fastwebsockets 0.10.0; rustc version not stated |
| **Measured** | 2026-10-02 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Native targets on Tokio, plus browser WebAssembly with the wasm feature; MSRV 1.82 |
| **Install** | cargo add yawc |
| **Links** | [repository](https://github.com/infinitefield/yawc) · [documentation](https://docs.rs/yawc) · [benchmark](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md) |

## Verdict

In its authors' October 2026 run yawc beats tokio-tungstenite 0.30 in all seven echo and telemetry rows, by 1.25x to 1.41x. The yawc measured there is tuned: a 128 KiB read buffer, a 64 KiB write threshold and a server loop that batches up to 32 ready replies, settings the README says increase memory per connection. yawc with default settings is not in the published table, and with one message in flight it is 5-6% slower than fastwebsockets.

**Why tier C:** First-party: run and published by yawc's maintainers. The benchmark harness, adapters and run commands are public and dependency versions are locked, but the README names no CPU model or rustc version.

## Use it when

- Servers where clients pipeline requests or the server pushes bursts, and you will use feed and flush to batch replies
- You want permessage-deflate, HTTP/2 WebSockets (RFC 8441) or WebAssembly support along with throughput above tokio-tungstenite

## Skip it when

- Memory per connection matters more than throughput: the measured configuration uses a 128 KiB read buffer per connection
- One message in flight per connection is your pattern and frame-level code is acceptable: fastwebsockets was 5-6% faster there in the same run
- Your project cannot take an MPL-2.0 dependency

## How it is fast

Frames are decoded from a reusable read buffer and masked with AVX2 or NEON code paths for larger payloads; after warmup the authors' allocation benchmark counts zero allocations per message for echo and telemetry. On the write side, feed queues frames into a buffer and flush sends them together, so a server that answers every ready request before flushing turns many replies into one write.

## What it costs

- MPL-2.0 licence (file-level copyleft)
- The throughput settings raise memory per connection; the backpressure threshold can be exceeded by a single frame
- Younger and far less widely used than tungstenite

## Problems with the evidence

- First-party numbers; the README names no CPU model and no rustc version
- Only the tuned yawc configuration (yawc-buffered-128k with a 32-message batching loop) is in the README tables; library defaults were not published
- The README says Beast's results and the yawc and uWebSockets telemetry rows were refreshed after an optimisation, while other entries kept the original run's numbers, so rows in one table come from two runs
- Unix sockets on one machine, no TLS or compression; the README warns that TCP, TLS, application work and other hardware change the results
- tokio-tungstenite was given the same feed-and-flush batching for window 16, so the pipelined gap is a library difference rather than an API one

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> Measurements on 2026-10-02 used Unix sockets and four client workers. Values are median messages per second from five randomized repetitions, with 0.5 seconds of warmup and 2 seconds of measurement per sample.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> Beast used all 32 available logical CPUs, including client CPUs; other servers used one thread on a separate physical core.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> Beast's results and yawc/uWebSockets telemetry were refreshed after the acknowledgement buffer change. Other entries retain the original matched run's measurements.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> yawc used a 128 KiB read buffer, a 64 KiB write backpressure threshold, and batches of up to 32 ready messages. Telemetry acknowledgements reuse a per-connection buffer. tokio-tungstenite used its default adapter for window 1 and its batched adapter for window 16.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> The tuned buffers increase memory use per connection.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | Binary workload | yawc tuned | tokio-tungstenite | fastwebsockets | uWebSockets | Boost.Beast |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | 20 B, 64 connections, window 1 | 299,871 | 218,543 | 319,369 | 373,675 | 363,812 |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | 1 KiB, 16 connections, window 1 | 269,074 | 205,838 | 282,914 | 323,312 | 210,303 |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | 1 KiB, 16 connections, window 16 | 1,838,982 | 1,466,336 | 566,137 | 2,292,540 | 213,781 |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | 1 KiB in two fragments, 16 connections, window 16 | 1,527,572 | 1,182,136 | 506,162 | 2,200,804 | 170,840 |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | 1 KiB, 16 connections, window 1 | 273,549 | 207,178 | 289,386 | 313,726 | 220,171 |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | 1 KiB, 16 connections, window 16 | 2,087,904 | 1,636,646 | 607,637 | 2,096,959 | 217,654 |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> | 20 B, 16 connections, window 16 | 2,865,171 | 2,026,108 | 719,589 | 4,479,250 | 297,344 |
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> Reusing yawc's acknowledgement buffer raised the 20 B result from 2.60M to 2.87M messages/s in a matched before/after run.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> The allocation benchmark reported zero allocations and reallocations after warmup in all 20 cases
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> These local plaintext results exclude TLS, compression, and application dependencies; hardware and background load affect them.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> The comparison suite runs yawc, tokio-tungstenite 0.30.0, fastwebsockets 0.10.0, uWebSockets and Boost.Beast. Rust dependencies are locked;
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/benches/README.md)

> The runner selects `yawc-buffered-128k` by default.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/benches/README.md)

> The threshold can be exceeded by a frame; it is not a hard memory limit.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/benches/README.md)

> if buf.len() >= 256 && std::is_x86_feature_detected!("avx2") {
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/src/mask.rs)

> name = "tokio" version = "1.53.1"
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/benches/comparison/Cargo.lock)

</details>
