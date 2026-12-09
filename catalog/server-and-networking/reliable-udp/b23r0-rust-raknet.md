# rust-raknet (RakNet reliable UDP for Tokio, against TCP, C KCP and quic-go)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Reliable UDP transports (RakNet, KCP, ENet)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Tokio)` · `MIT` · 🟢 active

> RakNet reliable UDP in Rust: far ahead of TCP and quic-go under packet loss and ahead of C KCP on one link, but TCP wins clean many-connection runs.

| | |
|---|---|
| **Beats** | TCP through Tokio with TCP_NODELAY, the official C KCP core (skywind3000/kcp b1a7a21) and quic-go 0.63.0, each as a reliable ordered echo |
| **Claimed result** | One connection, 800 B, 5% loss: 146.72 MiB/s vs TCP 1.03 MiB/s, C KCP 102.06 MiB/s and quic-go 8.07 MiB/s; no loss: 186.77 vs TCP 155.70 and C KCP 151.63 MiB/s. 64 B, 1,024 connections, no loss: ordinary sends 47.00 MiB/s, batch APIs 142.00 MiB/s, vs TCP 53.63, C KCP 42.64 and quic-go 107.73 MiB/s. 800 B, 1,024 connections, no loss: 372.54 MiB/s vs TCP 467.22, C KCP 286.75 and quic-go 141.31 MiB/s. Sparse 800 B echo, median RTT: 17.90 us vs TCP 13.00 us, C KCP 10.20 us, quic-go 62.50 us |
| **Workload** | Reliable ordered echo over a private loopback namespace with netem loss: single-connection bursts of 64 B, 800 B and 4,096 B messages at 0/1/5% loss, concurrent bursts over 64 to 2,048 connections, sparse request/echo latency and loaded latency; three runs per throughput profile, five for sparse latency |
| **Metric** | throughput (MiB/s per direction), RTT and peak RSS |
| **Hardware** | Intel Core i7-9700F (8 cores) |
| **OS** | Linux x86_64, kernel 7.0.11-76070011-generic |
| **Toolchain** | Rust 1.98.1, Tokio 1.53.2, Go 1.27.2; rust-raknet 1.4.0 default build (and a send-policy build); optimized builds |
| **Measured** | 2026-10-12 |
| **Last commit** | 2026-10-12 |
| **Platforms** | Linux, Windows, macOS and BSD; Rust 1.85+ and Tokio 1.38+ |
| **Install** | cargo add rust-raknet |
| **Links** | [repository](https://github.com/b23r0/rust-raknet) · [documentation](https://docs.rs/rust-raknet) · [benchmark](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html) |

## Verdict

The README's own October 2026 matrix holds up where loss is injected: on one connection with 5% loss rust-raknet 1.4.0 delivers 146.72 MiB/s against TCP's 1.03, C KCP's 102.06 and quic-go's 8.07, and it beats C KCP on every single-connection profile. It is not faster across the board: with no loss and many connections TCP wins (467.22 vs 372.54 MiB/s at 800 B and 1,024 connections), quic-go and TCP beat ordinary sends at 64 B unless the batch APIs are used, and C KCP (10.20 us) and TCP (13.00 us) have lower sparse request/echo latency than rust-raknet (17.90 us).

**Why tier C:** First-party. The README states the date, CPU, kernel, Rust/Tokio/Go versions, network namespace setup, repetitions and ranges, but the benchmark drivers and adapters live in the GitHub repository, which could not be cloned for this check, and the published crate does not include them.

## Use it when

- Real-time or game traffic over lossy links where TCP's head-of-line blocking collapses throughput
- Talking to RakNet peers such as Minecraft Bedrock servers and clients
- Many small messages, using the batch APIs

## Skip it when

- Clean networks with many connections, where TCP delivered more throughput in the same matrix
- Lowest single-request latency: C KCP and TCP answered sparse echoes faster
- You need encryption or congestion fairness: the comparison ran QUIC with TLS and congestion control on, RakNet without

## How it is fast

Message-oriented reliable UDP with ACK/NACK ranges, selective and fast retransmission instead of TCP's in-order stream recovery, so one lost datagram does not stall the whole connection; small messages are packed up to eight per datagram and the batch APIs submit up to 16 messages per call.

## What it costs

- Uses more memory than C KCP (about 3.7 MiB vs 1.75 MiB per process on one connection, 46 vs 20 MiB at 1,024 connections)
- No built-in encryption

## Problems with the evidence

- First-party matrix; the drivers are in the repository, which could not be cloned for this check
- Implementations do not provide identical features (QUIC carries TLS, flow and congestion control)
- Loopback namespace with netem, not a real WAN; throughput runs are not CPU-pinned
- C KCP used one event loop per process while Rust and Go used four workers

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Measured on October 12, 2026. Intel Core i7-9700F (8 cores), Linux x86_64, kernel 7.0.11-76070011-generic ; Rust 1.98.1, Tokio 1.53.2 and Go 1.27.2; optimized builds.
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> These measurements compare this rust-raknet implementation with TCP, the official C KCP core and quic-go.
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> For one connection, 800 B messages and 5% loss, default ordinary sends deliver 146.72 MiB/s. TCP, C KCP and quic-go deliver 1.03 MiB/s, 102.06 MiB/s and 8.07 MiB/s, respectively.
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> At 64 B and 1,024 connections without injected loss, default ordinary sends deliver 47.00 MiB/s, and batch APIs 142.00 MiB/s. TCP, C KCP and quic-go deliver 53.63 MiB/s, 42.64 MiB/s and 107.73 MiB/s, respectively.
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> No injected loss 800 B / 200,000 messages 155.70 MiB/s (153.20–158.29 MiB/s) C: 3.47 MiB (3.20–3.63 MiB) S: 3.40 MiB (3.32–3.42 MiB) 186.77 MiB/s (185.18–187.22 MiB/s)
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> 151.63 MiB/s (146.52–153.23 MiB/s)
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> 800 B 1,024 connections 0% 467.22 MiB/s (455.60–525.70 MiB/s) C: 11.78 MiB (9.52–12.20 MiB) S: 4.89 MiB (4.58–4.89 MiB) 372.54 MiB/s (347.08–487.01 MiB/s)
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> 286.75 MiB/s (268.24–327.30 MiB/s)
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> 141.31 MiB/s (136.13–152.38 MiB/s)
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> TCP 13.00 µs (12.60–13.30 µs) 26.80 µs (18.40–29.70 µs) 66.10 µs (33.20–150.10 µs) C: 3.91 MiB (3.87–3.93 MiB) S: 3.56 MiB (3.49–3.67 MiB) rust-raknet ( send ) 17.90 µs (17.30–18.10 µs)
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> C KCP 10.20 µs (10.10–10.30 µs) 24.00 µs (18.10–24.40 µs) 36.20 µs (33.40–66.60 µs) C: 1.87 MiB (1.87–1.88 MiB) S: 1.87 MiB (1.75–1.99 MiB) quic-go 62.50 µs (62.30–63.90 µs)
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

> QUIC uses one bidirectional reliable ordered stream per connection; TLS encryption, congestion control and flow control remain enabled. These implementations do not provide identical features.
>
> — [static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html](https://static.crates.io/readmes/rust-raknet/rust-raknet-1.4.0.html)

</details>
