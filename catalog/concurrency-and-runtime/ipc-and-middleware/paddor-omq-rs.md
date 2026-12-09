# OMQ.rs (pure-Rust ZeroMQ)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `ISC` · 🟢 active

> Wire-compatible pure-Rust ZeroMQ; its write-up shows 1.9x libzmq on 128 B TCP PUSH/PULL but only 1.03x at 8 B, and the repository now publishes charts only.

| | |
|---|---|
| **Beats** | libzmq, the C++ ZeroMQ library (v4.3.5 in the repository's comparison charts); tmq, zmq.rs (zeromq 0.7.0), rzmq and others also charted |
| **Claimed result** | 128 B TCP PUSH/PULL throughput: libzmq 2.95M msg/s, omq-compio (io_uring) 5.11M (1.7x), omq-tokio 5.58M (1.9x); 8 B IPC: 8.72M vs libzmq's 8.44M (1.03x); inproc 8 B 16.8M (1.6x libzmq), inproc 128 B 12.2M (4x libzmq). Starting point before the optimizations: 80k msg/s against libzmq's 3M at 128 B TCP |
| **Workload** | Throughput of PUSH/PULL sockets moving fixed-size messages (8 B to large) between two processes over TCP loopback and IPC, and between threads over inproc, plus PUB/SUB and REQ/REP latency charts. |
| **Metric** | throughput (messages per second) |
| **Hardware** | Linux VM on a 2018 Mac Mini, performance governor, turbo off (from the chart captions) |
| **OS** | Linux (VM) |
| **Measured** | 2026-05-20 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (primary benchmarking platform), macOS; Tokio and compio (io_uring) backends; libzmq-compatible C API and many language bindings |
| **Install** | cargo add omq-tokio (or omq-proto for the sans-I/O codec) |
| **Links** | [repository](https://github.com/paddor/omq.rs) · [documentation](https://docs.rs/omq-tokio) · [benchmark](https://users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimization-journal/140200) |

## Verdict

The May 2026 optimization write-up reports 128-byte TCP PUSH/PULL at 5.58M msg/s for the Tokio backend against libzmq's 2.95M (1.9x) and 8-byte IPC at 8.72M vs 8.44M (1.03x), which supports 'faster than libzmq' only narrowly for small messages. The repository now publishes only SVG charts from a Linux VM on a 2018 Mac Mini, the journal the post links to (doc/performance.md) is no longer in the repository, and the post labels the baseline 'libzmq 5.2.5', a version that does not match the v4.3.5 in the comparison setup.

**Why tier D:** First-party; the benchmark runner is in the repository, but its current results are published only as charts, and the text numbers come from a forum post whose linked journal has been removed.

## Use it when

- You want ZeroMQ patterns in Rust without linking libzmq or a C toolchain, and need throughput at least on par with it
- Large-message or high-rate small-message streams over TCP or IPC where libzmq's separate send calls are the bottleneck

## Skip it when

- You need independently verified latency or throughput numbers: the published comparisons are charts from one VM
- You rely on libzmq draft APIs or exact libzmq behaviour in corner cases; check its compatibility notes first

## How it is fast

Senders push straight into each connection's write queue instead of through a per-socket actor (80k to 4M msg/s), a driver loop batches hundreds of messages into one vectored write or io_uring submission, small messages are stored inline without Arc refcounting, the decode path is fused into a single copy, and inproc uses an SPSC ring and a batch-swapping MPSC channel that wake the consumer once per batch.

## What it costs

- A young reimplementation of a mature C++ library; fewer years of production use
- The fastest small-message results depend on its batching driver loop, which trades a little latency for throughput (the post measured 165 vs 85 µs RTT when bypassing it)

## Problems with the evidence

- The README says the project was built with significant LLM assistance across implementation, tests and benchmark infrastructure
- The forum journal's link to doc/performance.md points to a file no longer in the repository; the numbers above can't be checked against a current text source
- The baseline is labelled 'libzmq 5.2.5' in the post but 'libzmq v4.3.5' in COMPARISONS.md
- Measured in a VM on a 2018 Mac Mini; absolute rates on modern servers will differ

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> 128 B TCP PUSH/PULL throughput: msg/s libzmq 5.2.5 2.95M omq-compio (io_uring) 5.11M (1.7x) omq-tokio 5.58M (1.9x)
>
> — [users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimiza…](https://users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimization-journal/140200)

> Current: 8.72M vs libzmq's 8.44M (1.03x).
>
> — [users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimiza…](https://users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimization-journal/140200)

> Inproc 8 B went from 3.1M to 16.8M (1.6x libzmq). 128 B: 12.2M (4x libzmq).
>
> — [users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimiza…](https://users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimization-journal/140200)

> 128 B TCP: 80k msg/s. libzmq: 3M. Nearly 40x behind.
>
> — [users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimiza…](https://users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimization-journal/140200)

> Latency improved (165 down to 85 µs RTT), but throughput collapsed 7x (830k down to 115k) because every send became its own syscall.
>
> — [users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimiza…](https://users.rust-lang.org/t/how-omq-rs-went-from-80k-to-9m-msg-s-optimization-journal/140200)

> Faster than libzmq at all message sizes.
>
> — [users.rust-lang.org/t/omq-rs-pure-rust-mq-3m-msgs-s/139940](https://users.rust-lang.org/t/omq-rs-pure-rust-mq-3m-msgs-s/139940)

> - `libzmq v4.3.5`
>
> — [github.com/paddor/omq.rs/blob/6f021e375c4e8740230213cd00d0a44f1a08d…](https://github.com/paddor/omq.rs/blob/6f021e375c4e8740230213cd00d0a44f1a08d058/COMPARISONS.md)

> Linux VM on a 2018 Mac Mini, performance governor, turbo off
>
> — [github.com/paddor/omq.rs/blob/6f021e375c4e8740230213cd00d0a44f1a08d…](https://github.com/paddor/omq.rs/blob/6f021e375c4e8740230213cd00d0a44f1a08d058/doc/charts/pushpull/tcp.svg)

> This project was built with significant LLM assistance throughout: architecture, implementation, tests, benchmark infrastructure, and docs.
>
> — [github.com/paddor/omq.rs/blob/6f021e375c4e8740230213cd00d0a44f1a08d…](https://github.com/paddor/omq.rs/blob/6f021e375c4e8740230213cd00d0a44f1a08d058/README.md)

</details>
