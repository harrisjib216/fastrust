# fastwebsockets (Deno's frame-level WebSocket library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [WebSockets](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Frame-level WebSocket library from Deno: 1.4x tokio-tungstenite's echo rate with one message in flight, but 2.3-2.8x slower when replies are pipelined.

| | |
|---|---|
| **Beats** | tokio-tungstenite 0.30.0 (yawc's comparison run, 2026-10); tokio-tungstenite 0.18.0 (fastwebsockets' own charts and web-socket-benchmark, 2023) |
| **Claimed result** | README: 'a fast WebSocket protocol implementation'. Own charts (2023, Xeon @ 3.10GHz, fastwebsockets 0.4.2 vs tokio-tungstenite 0.18.0), messages per second read from the SVG bar heights: about 211,800 vs 187,100 at 100 connections and 20-byte payloads, 124,200 vs 86,300 at 200 connections and 16 KiB, 114,700 vs 72,000 at 500 connections and 16 KiB, 1.13x, 1.44x and 1.59x (derived from page data). yawc's run (2026-10-02, Unix sockets, one server thread), messages per second, fastwebsockets 0.10.0 vs tokio-tungstenite 0.30.0: echo 20 B, 64 connections, window 1: 319,369 vs 218,543; echo 1 KiB, window 1: 282,914 vs 205,838; telemetry 1 KiB, window 1: 289,386 vs 207,178; echo 1 KiB, window 16: 566,137 vs 1,466,336; fragmented 1 KiB, window 16: 506,162 vs 1,182,136; telemetry 1 KiB, window 16: 607,637 vs 1,636,646; telemetry 20 B, window 16: 719,589 vs 2,026,108. Ratios: 1.46x, 1.37x and 1.40x faster at window 1; 2.59x, 2.34x, 2.69x and 2.82x slower at window 16 (derived from page data). web-socket-benchmark (2023, i9-13900K, in-memory stream, 100,000 messages): 16.732845 ms vs 35.427836 ms in total, 2.1x (derived from page data) |
| **Workload** | fastwebsockets' charts: plaintext echo server driven by uWebSockets' load_test client with 100 to 500 connections and 20-byte or 16 KiB payloads. yawc's run: echo and a small telemetry-aggregation service over Unix sockets, server on one thread on its own core, four client workers; window 1 waits for each reply, window 16 pipelines 16 requests per connection; median of five randomized 2-second samples. web-socket-benchmark: one process sends, echoes and receives 100,000 'Hello, World!' text frames through an in-memory stream, no sockets. |
| **Metric** | throughput |
| **Hardware** | fastwebsockets charts: Intel Xeon @ 3.10GHz (Google Cloud VM), 32 GiB; web-socket-benchmark: Intel Core i9-13900K; yawc run: not named (a machine with 32 logical CPUs) |
| **OS** | Linux 5.19 (Ubuntu 22.04 kernel) for fastwebsockets' charts; Linux for yawc's run; not stated for web-socket-benchmark |
| **Toolchain** | Not stated. yawc's comparison builds with cargo's release profile against locked tokio 1.53.1, tokio-tungstenite 0.30.0 and fastwebsockets 0.10.0 |
| **Measured** | 2026-10-02 |
| **Last commit** | 2026-07-31 |
| **Platforms** | Any target with a Tokio AsyncRead/AsyncWrite stream; HTTP upgrade through hyper with the upgrade feature |
| **Install** | cargo add fastwebsockets (add --features upgrade for hyper-based handshakes) |
| **Links** | [repository](https://github.com/denoland/fastwebsockets) · [documentation](https://docs.rs/fastwebsockets) · [benchmark](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md) |

## Verdict

When each connection has one message in flight, fastwebsockets is faster than tokio-tungstenite: 1.37x to 1.46x on an echo server in a 2026 run against tokio-tungstenite 0.30, and 1.13x to 1.59x in its own 2023 charts. When 16 messages are pipelined per connection, the same 2026 run has tokio-tungstenite, batching replies with feed and one flush, 2.3x to 2.8x faster, because fastwebsockets writes every frame to the socket as it goes.

**Why tier B:** The tabulated numbers come from two benchmarks run by authors of competing libraries (yawc and web-socket), not by fastwebsockets' authors, with public code and pinned versions; neither states a rustc version, and the 2026 run names no CPU. fastwebsockets' own published results are chart images only.

## Use it when

- Request-response WebSocket servers where each client waits for a reply before sending the next message
- You want frame-level control (manual fragmentation, borrowed payloads) and are happy to build message handling on top

## Skip it when

- Clients pipeline many messages per connection or the server pushes bursts: tokio-tungstenite with feed and flush was 2.3-2.8x faster there, unless you add your own write buffering
- You need permessage-deflate compression, which fastwebsockets does not support
- You want message-level Stream/Sink APIs and strict spec handling out of the box

## How it is fast

It works on frames rather than messages: read_frame hands back a frame whose payload can borrow the read buffer, unmasked a 32-bit word at a time, with simdutf8 validating text, and fragments are only joined if you wrap the socket in FragmentCollector. Large payloads go out with vectored writes so header and payload need no copy. The flip side is that write_frame writes every frame to the stream immediately; there is no feed-then-flush batching, which is what lets tokio-tungstenite and yawc answer pipelined requests with far fewer system calls.

## What it costs

- Lower-level API: you handle frames, control frames and fragmentation yourself unless you opt into FragmentCollector and the auto_* settings
- No permessage-deflate
- Borrowed frame payloads tie a frame's lifetime to the next read

## Problems with the evidence

- fastwebsockets' own benchmark exists only as SVG charts from May 2023 (fastwebsockets 0.4.2, tokio-tungstenite 0.18.0); the per-library figures above are read from the bar heights, not published as text
- tungstenite has changed a lot since 0.18: 0.20 added write buffering with explicit flush, and 0.25 removed copies on read and added a 128 KiB read buffer, so the 2023 gaps overstate the current one
- The 2026 run is published by yawc's authors and the 2023 table by the web-socket crate's author; both compete with fastwebsockets
- In yawc's run tokio-tungstenite used a batched adapter (feed up to 32 messages, then flush) for window 16, while fastwebsockets wrote one frame per response; that reflects the APIs as shipped, but a BufWriter around the fastwebsockets stream was not tried
- web-socket-benchmark runs client and server in one process over an in-memory buffer, so it measures framing code only, not sockets or the event loop
- tokio-websockets' benchmark README describes fastwebsockets as unsound and not thread-safe, linking an issue about it

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> _fastwebsockets_ is a fast WebSocket protocol implementation.
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/README.md)

> > permessage-deflate is not supported yet.
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/README.md)

> Y-axis is number of messages sent per sec. (size per message = payload size)
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/benches/README.md)

> Linux divy 5.19.0-1022-gcp #24~22.04.1-Ubuntu SMP x86_64 GNU/Linux  32GiB System memory Intel(R) Xeon(R) CPU @ 3.10GHz  fastwebsockets 0.4.2 rust-websocket 0.26.5 uWebSockets (main d043038) tokio-tungstenite 0.18.0
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/benches/README.md)

> Connections: 100, Payload size: 20
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/benches/100-20-chart.svg)

> Connections: 200, Payload size: 16384
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/benches/200-16384-chart.svg)

> Connections: 500, Payload size: 16384
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/benches/500-16384-chart.svg)

> let text = frame.write(&mut self.write_buffer);       stream.write_all(text).await?;
>
> — [github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448…](https://github.com/denoland/fastwebsockets/blob/ed8eea7405fb695ce5c990a6448af5fa6a38c198/src/lib.rs)

> Measurements on 2026-10-02 used Unix sockets and four client workers. Values are median messages per second from five randomized repetitions, with 0.5 seconds of warmup and 2 seconds of measurement per sample.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> Beast used all 32 available logical CPUs, including client CPUs; other servers used one thread on a separate physical core.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/README.md)

> tokio-tungstenite used its default adapter for window 1 and its batched adapter for window 16. fastwebsockets and Beast completed a write per response; uWebSockets batched writes internally.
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

> The comparison suite runs yawc, tokio-tungstenite 0.30.0, fastwebsockets 0.10.0, uWebSockets and Boost.Beast.
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/benches/README.md)

> ws.feed(reply).await?;
>
> — [github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d06…](https://github.com/infinitefield/yawc/blob/18d08f0afcb3f2a026f0d46803c81d068fa6fdd5/benches/comparison/src/bin/server.rs)

> fastwebsockets:         16.732845ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> tokio_tungstenite:         35.427836ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> Intel® Core™ i9-13900K Processor
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> name = "tokio-tungstenite" version = "0.18.0"
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/Cargo.lock)

> - Eliminate data copies when reading complete messages & optimise read buffer. Improves performance.
>
> — [github.com/snapview/tungstenite-rs/blob/0110ba3bcd13f68624f15190a23…](https://github.com/snapview/tungstenite-rs/blob/0110ba3bcd13f68624f15190a238045ff73fb8cf/CHANGELOG.md)

> This allows writing a batch of messages and flushing once, improving performance.
>
> — [github.com/snapview/tungstenite-rs/blob/0110ba3bcd13f68624f15190a23…](https://github.com/snapview/tungstenite-rs/blob/0110ba3bcd13f68624f15190a238045ff73fb8cf/CHANGELOG.md)

> * fastwebsockets ([unsound and not thread-safe](https://github.com/denoland/fastwebsockets/issues/42), *non-strict* spec compliance)
>
> — [github.com/Gelbpunkt/tokio-websockets/blob/86e046e2556f3b67014b43f6…](https://github.com/Gelbpunkt/tokio-websockets/blob/86e046e2556f3b67014b43f6039bf748b308a1a0/benches/README.md)

</details>
