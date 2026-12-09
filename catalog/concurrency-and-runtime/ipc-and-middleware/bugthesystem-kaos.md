# Kaos (Disruptor-style ring buffers, shared-memory IPC and reliable UDP, against Aeron)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Preview Rust take on Disruptor and Aeron; its UDP numbers against Aeron contradict each other between READMEs, and only driver mode is consistently ahead.

| | |
|---|---|
| **Beats** | Aeron 1.47.3 (Java, run with jbang) for the UDP and driver numbers; disruptor-rs for the ring buffer, without published results |
| **Claimed result** | Apple M1 Pro: RUDP (500K events) Kaos 2.9-3.4 M/s vs Aeron 3.5 M/s; driver mode (IPC→UDP) 5-6.5 M/s vs 3.5 M/s. kaos-rudp README: 3.7 M/s vs Aeron UDP 2.6 M/s. Ring buffer (batch) 3.2-3.6 G/s in the README, 2.2 G/s in ext-benches |
| **Workload** | 500,000 8-byte messages over localhost UDP with NAK-based reliability; batched single-producer ring-buffer publishing |
| **Metric** | messages per second |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Toolchain** | Aeron 1.47.3 via jbang |
| **Last commit** | 2026-01-05 |
| **Platforms** | Linux and macOS (io_uring, AF_XDP and sendmmsg paths on Linux) |
| **Install** | Git dependency (the kaos name on crates.io is an unrelated crate) |
| **Links** | [repository](https://github.com/bugthesystem/Kaos) · [benchmark](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/README.md) |

## Verdict

Against Aeron the top-level README shows Kaos's reliable UDP at 2.9-3.4 M msg/s against Aeron's 3.5 M/s, so slower, while the kaos-rudp README reports 3.7 M/s against 2.6 M/s for what it calls the same conditions. Only the IPC-to-UDP driver mode is consistently ahead (5-6.5 M/s vs 3.5 M/s, about 1.4-1.9x, derived from page data). The disruptor-rs comparison bench exists but no results are published, and the ring-buffer figure differs between pages (3.2-3.6 G/s vs 2.2 G/s).

**Why tier C:** First-party; benches and the Aeron harness are in the repository and the machine (M1 Pro) is named, but the published numbers disagree between READMEs and no run output is committed.

## Use it when

- Experimenting with Disruptor-style messaging in Rust where a preview API is acceptable

## Skip it when

- Production low-latency messaging: Aeron is mature, and Kaos's own numbers do not show it consistently faster
- You need a crates.io release

## How it is fast

Cache-line-padded ring buffers with producers that cache the consumer position, mmap-shared buffers for IPC, and batched sendmmsg/recvmmsg (or io_uring) with NAK-based retransmission for UDP.

## What it costs

- Preview API; not published to crates.io under its own name

## Problems with the evidence

- Contradictory Aeron comparisons between the top-level and kaos-rudp READMEs
- No published disruptor-rs results
- Preview release that still uses unsafe in hot paths

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Measured on Apple M1 Pro (`cargo bench`).
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/README.md)

> | Ring buffer (batch) | 3.2-3.6 G/s | — |
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/README.md)

> | RUDP (500K events) | 2.9-3.4 M/s | 3.5 M/s | | Driver mode (IPC→UDP) | 5-6.5 M/s | 3.5 M/s |
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/README.md)

> > **Note:** Preview release. APIs may change.
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/README.md)

> | Throughput | **3.7 M/s** | 2.6 M/s |
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/kaos-rudp/README.md)

> Same conditions: 500K messages, 8 bytes, localhost, M1 Pro.
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/kaos-rudp/README.md)

> | Ring buffer (batch) | 2.2 G/s |
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/ext-benches/README.md)

> Compares Kaos ring buffer against [disruptor-rs](https://crates.io/crates/disruptor).
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/ext-benches/README.md)

> //DEPS io.aeron:aeron-all:1.47.3
>
> — [github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395…](https://github.com/bugthesystem/Kaos/blob/59f444aa7ad80c6423304d3833ca7d395c07795d/ext-benches/aeron-java-bench/AeronUdpBench.java)

</details>
