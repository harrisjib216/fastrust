# sockudo-ws

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [WebSockets](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> WebSocket library from the Sockudo server; its README's 3.4x lead over tokio-tungstenite comes from an unpublished in-memory run against tokio-tungstenite 0.18.

| | |
|---|---|
| **Beats** | tokio-tungstenite as built by web-socket-benchmark, whose lockfile pins tokio-tungstenite 0.18.0 (2022); the README does not give the version used |
| **Claimed result** | README, 100,000 'Hello, World!' messages through web-socket-benchmark, total time: sockudo-ws 10.2ms, fastwebsockets 12.0ms, web-socket 12.2ms, soketto 33.1ms, tokio-tungstenite 34.8ms; send 1.2ms vs 6.4ms, echo 5.0ms vs 18.2ms, recv 3.1ms vs 10.2ms against tokio-tungstenite. 'sockudo-ws is ~17% faster than the next fastest Rust WebSocket library'. Ratios over tokio-tungstenite: 3.4x total, 5.3x send, 3.6x echo, 3.3x recv (derived from page data) |
| **Workload** | web-socket-benchmark: one process writes 100,000 14-byte text frames as a client into an in-memory buffer, echoes them as a server, then reads the echoes back as a client, timing each phase. No sockets, system calls or event loop are involved. |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 7950X, 32 GB RAM |
| **OS** | Linux 6.18 |
| **Toolchain** | Stated as Rust 1.82 with RUSTFLAGS="-C target-cpu=native"; sockudo-ws is an edition 2024 crate, which needs Rust 1.85 or later |
| **Measured** | 2025-12 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Tokio or Compio runtimes; optional io_uring on Linux; SIMD masking for x86, AArch64 and several other architectures |
| **Install** | cargo add sockudo-ws (the README installs from git) |
| **Links** | [repository](https://github.com/sockudo/sockudo-ws) · [documentation](https://docs.rs/sockudo-ws) · [benchmark](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md) |

## Verdict

The README's table puts sockudo-ws at 10.2 ms against 34.8 ms for tokio-tungstenite, 3.4x faster, and 17% ahead of fastwebsockets. That run used a private copy of a 2023 in-memory benchmark with sockudo-ws added, against a tokio-tungstenite that the benchmark's lockfile pins at 0.18.0, older than the batching and zero-copy reads tungstenite added since. It measures framing code without sockets, and its stated toolchain (Rust 1.82) cannot build the crate (edition 2024 needs 1.85).

**Why tier B:** sockudo-ws's own numbers come from an unpublished modified copy of an in-memory benchmark; a competing crate's authors have since timed sockudo-ws 2.x against tokio-tungstenite 0.29 over loopback sockets with published benches and stated core counts but no CPU model or rustc version, one run per benchmark.

## Use it when

- Building a pub/sub or push server where its built-in topic fan-out, compression and corked writes fit, and you will measure it against your own workload
- You want WebSockets over HTTP/2 or HTTP/3 (RFC 8441, RFC 9220) or an io_uring backend

## Skip it when

- You need a published, reproducible speed comparison before switching: the tokio-tungstenite comparison here cannot be rerun as described
- You want a small, widely used dependency: it is young, and much of its surface (pub/sub, HTTP/3, io_uring) is beyond a WebSocket codec

## How it is fast

Frames are masked with architecture-specific SIMD (AVX2, AVX-512, SSE2, NEON and others), text is validated with simdutf8, parsing works directly on the read buffer, and outgoing frames are corked and written with vectored I/O to cut system calls. Optional io_uring and Compio backends move I/O off epoll.

## What it costs

- Large feature surface and dependency tree for a WebSocket library
- Young project with one main consumer (Sockudo)

## Problems with the evidence

- The README says to add sockudo-ws to web-socket-benchmark and run it; that modified copy is not published, and the README's command (cargo bench) does not match the upstream benchmark, which runs with cargo run
- web-socket-benchmark's lockfile pins tokio-tungstenite 0.18.0, and the README does not say whether it was updated; tungstenite 0.20 and 0.25 added write batching and copy-free reads
- The benchmark runs client and server in one process over an in-memory Vec with no system calls, so it measures framing and masking only
- Built with target-cpu=native, which enables SIMD paths that a portable release build may not use
- The stated Rust 1.82 cannot compile an edition 2024 crate, so the toolchain description is wrong in at least one respect
- The vs-uWebSockets table compares against a C++ library, not a Rust default
- nago-wss's authors, who build a competing WebSocket crate, measured sockudo-ws 2.x against tokio-tungstenite 0.29 on 2026-09-18 over real loopback sockets on a 16-core laptop, one run each: sockudo-ws was 1.17x faster on a 43-byte echo round trip (15.94 vs 18.59 µs), level on 4096-byte streaming echo, level or behind on 256-byte concurrent echo at 1 and 8 connections, and about 1.3x slower at 32 (137k-138k vs 177k-183k msg/s) (ratios derived from page data).

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> Benchmarked using [web-socket-benchmark](https://github.com/nurmohammed840/web-socket-benchmark) (100,000 iterations of "Hello, World!" message):
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> | **sockudo-ws** | **1.2ms** | **5.0ms** | **3.1ms** | **10.2ms** | | fastwebsockets | 3.3ms | 5.7ms | 3.0ms | 12.0ms | | web-socket | 2.1ms | 6.8ms | 3.3ms | 12.2ms | | soketto | 5.8ms | 17.6ms | 9.7ms | 33.1ms | | tokio-tungstenite | 6.4ms | 18.2ms | 10.2ms | 34.8ms |
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> **sockudo-ws is ~17% faster than the next fastest Rust WebSocket library!**
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> # Add sockudo-ws to the benchmark suite, then run: RUSTFLAGS="-C target-cpu=native" cargo bench
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> Environment: AMD Ryzen 9 7950X, 32GB RAM, Linux 6.18, Rust 1.82
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> - **Write Batching (Corking)**: Minimizes syscalls via vectored I/O
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/README.md)

> edition = "2024"
>
> — [github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f…](https://github.com/sockudo/sockudo-ws/blob/2d22da2752acd6a96650440abecbeb8f64a1e4b4/Cargo.toml)

> ```bash cargo r -r ```
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/README.md)

> name = "tokio-tungstenite" version = "0.18.0"
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/Cargo.lock)

> const ITER: usize = 100000; const MSG: &str = "Hello, World!\n";
>
> — [github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe56599831…](https://github.com/nurmohammed840/web-socket-benchmark/blob/2d319fe565998315c50f62120354acaa02f06345/src/main.rs)

> - Eliminate data copies when reading complete messages & optimise read buffer. Improves performance.
>
> — [github.com/snapview/tungstenite-rs/blob/0110ba3bcd13f68624f15190a23…](https://github.com/snapview/tungstenite-rs/blob/0110ba3bcd13f68624f15190a238045ff73fb8cf/CHANGELOG.md)

> Measured 2026-09-18 on an idle laptop: 12 performance cores and 4 efficiency cores, 16 logical. Three arms throughout: this crate, tokio-tungstenite (what the fleet runs today) and sockudo-ws, each through its own public entry point.
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/README.md)

> | echo | round trip 43 B | 19.37 us/op, 51,635 msg/s | 18.59 us/op, 53,795 msg/s | **15.94 us/op, 62,717 msg/s** | sockudo 1.21x faster; tokio within sample overlap |
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/README.md)

> | 1 | 16.0k-16.7k | 42.0k-46.2k | 41.9k-49.2k | **behind, roughly 2.6x** |
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/README.md)

> | 8 | 133k-143k | 181k-201k | 142k-166k | **behind, roughly 1.4x** |
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/README.md)

> | 32 | 174k | 177k-183k | 137k-138k | level with tokio, ahead of sockudo |
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/README.md)

> | echo | streaming 4096 B | 0.65 us/op, 1,528,517 msg/s, 6065 MiB/s | 1.79 us/op, 558,490 msg/s, 2192 MiB/s | 1.82 us/op, 548,647 msg/s, 2269 MiB/s | same caveat |
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/README.md)

> tokio-tungstenite = { version = "0.29.0", default-features = false, features = ["connect", "handshake"] }
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/Cargo.toml)

> sockudo-ws = "2.0.1"
>
> — [github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313…](https://github.com/pathscale/nago-wss/blob/bbfc9e5064f19654c8455a8e03bec313eaa59ec1/Cargo.toml)

</details>
