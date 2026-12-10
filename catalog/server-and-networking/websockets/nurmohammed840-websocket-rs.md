# web-socket (WebSocket protocol for client and server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [WebSockets](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Small WebSocket framing crate; one in-memory run of 100,000 tiny messages put it 3x ahead of tokio-tungstenite, unmaintained since 2024.

| | |
|---|---|
| **Beats** | tokio-tungstenite, with fastwebsockets 0.4 and soketto in the same benchmark |
| **Claimed result** | README: "This library provides [fastest](https://github.com/nurmohammed840/web-socket-benchmark) and intuitive WebSocket implementation". Benchmark totals on an i9-13900K: web-socket 11.985043ms, fastwebsockets 16.732845ms, soketto 37.08868ms, tokio_tungstenite 35.427836ms; send 2.369528ms vs 7.722288ms for tokio-tungstenite. web-socket is 3.0x tokio-tungstenite and 1.4x fastwebsockets in total (derived from page data). |
| **Workload** | Client sends 100,000 "Hello, World!\n" text frames, server echoes them, client receives them, all through an in-memory Vec-backed stream after the handshake; each phase and the total timed once with Instant. |
| **Metric** | time (single run, Instant) |
| **Hardware** | Intel Core i9-13900K |
| **Toolchain** | cargo run --release (rustc version not stated) |
| **Measured** | 2023-06 |
| **Last commit** | 2024-04-17 |
| **Platforms** | Any target with tokio or futures AsyncRead/AsyncWrite |
| **Install** | cargo add web-socket |
| **Links** | [repository](https://github.com/nurmohammed840/websocket.rs) · [documentation](https://docs.rs/web-socket) · [benchmark](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md) |

## Verdict

The "fastest" link goes to the author's own benchmark, which shows one run contributed on an i9-13900K: 100,000 14-byte text messages sent, echoed and received through an in-memory buffer took 11.99 ms with web-socket, 16.73 ms with fastwebsockets and 35.43 ms with tokio-tungstenite (3.0x). That supports "faster on tiny frames with no network", but it is a single Instant-timed run, competitor versions are unpinned ("*") or old (fastwebsockets 0.4), nothing is measured over sockets or with larger payloads, and both crate and benchmark are untouched since 2023 to 2024.

**Why tier B:** The harness is the author's, but besides the one contributed i9-13900K run, the authors of the competing sockudo-ws reran it independently with CPU, OS and rustc stated; both are single runs on an in-memory stream with competitor versions unpinned.

## Use it when

- You already handle the HTTP upgrade and TLS yourself and want minimal WebSocket framing
- You send very many small messages and framing overhead dominates

## Skip it when

- You need a maintained crate or a handshake implementation (tokio-tungstenite, fastwebsockets)
- Your workload is network-bound or uses large messages, which the benchmark never measured

## How it is fast

It only does framing over any AsyncRead/AsyncWrite: no handshake, TLS or message-queue layer, frames are written straight to the stream and received data is handed back without the per-message allocation and Sink machinery tokio-tungstenite uses.

## What it costs

- No handshake or TLS; you wire those up yourself
- Small user base (about 170,000 downloads) and no releases since May 2023

## Problems with the evidence

- One run per library, timed with Instant, from June 2023; numbers contributed by a third party on the author's harness
- tokio-tungstenite and soketto are "*" in the benchmark manifest, so the measured versions are unknown
- In-memory stream only: no syscalls, sockets, TLS or fragmentation
- Passes the Autobahn test suite per its README
- The authors of the competing sockudo-ws reran the same harness in December 2025 (AMD Ryzen 9 7950X, Linux, target-cpu=native): web-socket took 12.2 ms in total against 12.0 ms for fastwebsockets and 34.8 ms for tokio-tungstenite, so it was 2.9x faster than tokio-tungstenite but no longer ahead of fastwebsockets (ratio derived from page data).

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> This library provides [fastest](https://github.com/nurmohammed840/web-socket-benchmark) and intuitive WebSocket implementation for both client and server-side applications.
>
> — [github.com/nurmohammed840/websocket.rs/blob/a71fde0e0d6d86ead9a5587…](https://github.com/nurmohammed840/websocket.rs/blob/a71fde0e0d6d86ead9a55874e7926a79cfcee8f8/README.md)

> Intel® Core™ i9-13900K Processor
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> fastwebsockets:         16.732845ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> soketto:         37.08868ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> tokio_tungstenite (send):  7.722288ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> tokio_tungstenite:         35.427836ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> web-socket (send):  2.369528ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> web-socket:         11.985043ms
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> const ITER: usize = 100000; const MSG: &str = "Hello, World!\n";
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/src/main.rs)

> let mut stream = bench::Stream::new(CAPACITY);         let total = Instant::now();
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/src/main.rs)

> fastwebsockets    = "0.4" soketto           = "*" tokio-tungstenite = "*"
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/Cargo.toml)

> Benchmarked using [web-socket-benchmark](https://github.com/nurmohammed840/web-socket-benchmark) (100,000 iterations of "Hello, World!" message):
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> | fastwebsockets | 3.3ms | 5.7ms | 3.0ms | 12.0ms |
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> | web-socket | 2.1ms | 6.8ms | 3.3ms | 12.2ms |
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> | tokio-tungstenite | 6.4ms | 18.2ms | 10.2ms | 34.8ms |
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> Environment: AMD Ryzen 9 7950X, 32GB RAM, Linux 6.18, Rust 1.82
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

</details>
