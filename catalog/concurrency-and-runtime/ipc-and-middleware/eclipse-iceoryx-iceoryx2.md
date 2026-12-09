# iceoryx2 (zero-copy shared-memory IPC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (C, C++, Python and other bindings)` · `MIT OR Apache-2.0` · 🟢 active

> Zero-copy shared-memory pub-sub, request-response and events between processes; 10-17x a Unix socket's round-trip speed for small and mid-size messages in an independent test, less for large ones.

| | |
|---|---|
| **Beats** | Unix domain sockets and POSIX message queues between processes on one machine; also Eclipse iceoryx 1.x (C++), its predecessor |
| **Claimed result** | First-party chart data (i7-13700H, rustc 1.81.0), one-way latency in µs at 64 B and 4096 KB payloads: iceoryx2 0.098 and 0.094; iceoryx 1.x 1.1 and 1.1; POSIX message queue 1.1 and 980; Unix domain socket 1.6 and 1100. At 64 B on a Ryzen 7 7840S: iceoryx2 0.217 vs UDS 2.1; on a Raspberry Pi 4: 0.922 vs 9.200. Independent ping-pong (sattva9/rust-ipc, iceoryx2 0.4.1, AMD EPYC 7B13 VM), median round trip at 1 KB, 64 KB and 1024 KB: iceoryx2 934.2 ns, 3.466 µs and 55.2 µs vs Unix stream socket 15.68 µs, 37.16 µs and 172.6 µs; a memory-mapped file with raw_sync spin events took 232.3 ns, 3.981 µs and 55.41 µs. So iceoryx2 is 16x UDS at 64 B in its own chart and 16.8x, 10.7x and 3.1x UDS in the independent run, while plain mmap is 4.0x faster than iceoryx2 at 1 KB (derived from page data). |
| **Workload** | First-party: publish-subscribe ping-pong between two busy-waiting participants pinned to cores, 10 million iterations, payload 64 B to 4 MB, latency = total time / (2 x iterations). Independent: request-response ping-pong between two processes (1,000 round trips per sample, Divan, core affinity, 1 s warm-up), random payload written into each message, 1 KB to 1 MB, against Unix stream and datagram sockets, TCP, UDP, pipes, a memory-mapped file and shared_memory with raw_sync. |
| **Metric** | latency |
| **Hardware** | First-party: Intel i7-13700H (also AMD Ryzen 7 7840S and Raspberry Pi 4B). Independent: AMD EPYC 7B13 cloud VM, 32 cores |
| **OS** | First-party: Linux 6.10.10 (Arch). Independent: Ubuntu 20.04.1, kernel 5.15.0 |
| **Toolchain** | First-party: rustc 1.81.0, release build. Independent: cargo bench (Divan 0.1.14), rustc not stated |
| **Measured** | 2024-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (x86_64, aarch64, 32-bit), macOS, Windows and FreeBSD at tier 2; QNX 7.1/8.0 at tier 3; Android, bare metal and VxWorks as proofs of concept |
| **Install** | cargo add iceoryx2 |
| **Links** | [repository](https://github.com/eclipse-iceoryx/iceoryx2) · [documentation](https://docs.rs/iceoryx2) · [benchmark](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/README.md) |

## Verdict

Faster than sockets holds up: an independent cross-process ping-pong measured iceoryx2 0.4.1 at 16.8x a Unix stream socket's speed for 1 KB messages. But the README's flat ~0.1 µs at any payload size comes from a benchmark that runs both sides as threads of one process and never writes the payload. Once the payload is actually written, the independent run shows iceoryx2's time growing with size and its lead over sockets shrinking to 3.1x at 1 MB, and a hand-rolled memory-mapped file with spin flags was 4x faster than iceoryx2 for small messages.

**Why tier B:** An independent ping-pong suite (sattva9/rust-ipc, built on 3tilley's) publishes code, text tables and the machine (AMD EPYC 7B13 cloud VM, Ubuntu 20.04, kernel 5.15) but no rustc version. The project's own chart data is in text .dat files with CPU, OS and rustc stated, but the socket and message-queue side of that comparison is not in the repository.

## Use it when

- Several processes on one machine exchange large or frequent messages (camera frames, point clouds, sensor data) and the payload can be built directly in the loaned buffer
- You want shared-memory speed without hand-writing synchronization, lifetime and crash cleanup

## Skip it when

- Messages must cross machines; iceoryx2 is a same-host transport (a tunnel over Zenoh exists but is a separate component)
- The data is produced elsewhere and has to be copied into the sample anyway, at large sizes where copying dominates and the independent run found iceoryx2 level with a plain memory-mapped file
- A few small messages a second, where a Unix socket's microseconds don't matter

## How it is fast

Publishers loan a slot in a shared-memory segment, write the payload in place and send only an offset through a lock-free queue, so no data is copied and no system call is made on the send/receive path; subscribers can busy-poll or wait on an event. Socket and message-queue latency grows with payload because the kernel copies every byte twice.

## What it costs

- Busy-polling subscribers, as in both benchmarks, burn a core; event-based waiting adds wake-up latency.
- Shared-memory segments, service limits and payload sizes have to be configured up front, and stale resources after a crash need the node cleanup machinery.
- Messages must be self-contained (no heap pointers) to live in shared memory.

## Problems with the evidence

- The README's chart and the benchmark that feeds it run both participants as threads in one process, although the benchmark README describes processes a and b; by default the payload is never written (writing it is an opt-in --send-copy flag).
- The first-party numbers date from September 2024 (v0.4) and have not been redrawn for later releases; the socket and message-queue numbers were not produced by code in the iceoryx2 repository.
- The independent run used iceoryx2 0.4.1 with busy-polling subscribers on a cloud VM; its original post (pranitha.dev) did not load when checked, so hardware details are cited from the Habr translation.
- First-party latency is one-way (half a round trip); the independent numbers are full round trips, so the two sets are not directly comparable.

## Evidence

<details>
<summary>34 quotes from the sources, checked 2026-12-08</summary>

> One of the features of iceoryx2 is its consistently low transmission latency regardless of payload size
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/README.md)

> * **CPU:** Intel i7 13700h * **OS:** Linux 6.10.10-arch1-1 #1 SMP PREEMPT_DYNAMIC * **Compiler:**     * rustc 1.81.0
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/README.md)

> set xlabel "payload size [KB]"
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/plot_benchmark_mechanism_comparison.gp)

> set ylabel "latency [µs]"
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/plot_benchmark_mechanism_comparison.gp)

> # i7-13700H # iceoryx2 (index 0) #   X       Y     0.064   0.098
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

>     4096    0.094
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

> # iceoryx (index 1) #   X       Y     0.064   1.1
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

> # message queue (index 2) #   X       Y     0.064   1.1
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

>     4096    980.
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

> # unix domain sockets (index 3) #   X       Y     0.064   1.6
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

>     1024    280.
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

>     4096    1100.
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_i7_13700h.dat)

> # AMD Ryzen 7 7840S # iceoryx2 (index 0) #   X       Y     0.064   0.217
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_ryzen_7_7840s.dat)

>     0.064   2.1     0.128   2.1     0.256   2.2
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_ryzen_7_7840s.dat)

> # Raspberry Pi 4 Model B # iceoryx2 (index 0) #   X       Y     0.064   0.922
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_rp4.dat)

>     0.064   9.200     0.128   9.300     0.256   9.300
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/internal/plots/benchmark_mechanism_comparison_rp4.dat)

> a bidirectional connection is established from process `a` to `b` (service name `a2b`) and back (service name `b2a`).
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/benchmarks/README.md)

> let t1 = ThreadBuilder::new()
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/benchmarks/publish-subscribe/src/main.rs)

> let mut sample = if args.send_copy {
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/benchmarks/publish-subscribe/src/main.rs)

> stop.as_nanos() / (args.iterations as u128 * 2),
>
> — [github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cac…](https://github.com/eclipse-iceoryx/iceoryx2/blob/34fe84877d5f37b702d0870cacca8e031d945ea9/benchmarks/publish-subscribe/src/main.rs)

> ├─ iceoryx2                          │               │               │               │         │ │  ├─ 1               918.2 ns      │ 1.042 µs      │ 934.2 ns      │ 952 ns        │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ├─ 64              3.383 µs      │ 3.703 µs      │ 3.466 µs      │ 3.492 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ╰─ 1024            54.62 µs      │ 72.25 µs      │ 55.2 µs       │ 57.38 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> ├─ memory_mapped_file                │               │               │               │         │ │  ├─ 1                225.3 ns      │ 277.4 ns      │ 232.3 ns      │ 237.7 ns      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ├─ 64               3.788 µs      │ 13.49 µs      │ 3.981 µs      │ 5.391 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ╰─ 1024             54.45 µs      │ 176 µs        │ 55.41 µs      │ 56.92 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> ├─ unix_stream                       │               │               │               │         │ │  ├─ 1                15.43 µs      │ 16.39 µs      │ 15.68 µs      │ 15.69 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ├─ 64               36.76 µs      │ 64.86 µs      │ 37.16 µs      │ 39.25 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ╰─ 1024             171.2 µs      │ 353.4 µs      │ 172.6 µs      │ 193.1 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> iceoryx2 = "0.4.1"
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/Cargo.toml)

> const N: usize = 1000;
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benches/examples.rs)

> Original author: sattva9
>
> — [habr.com/en/articles/851788/](https://habr.com/en/articles/851788/)

> Env : Linux Cloud VM Arch : x86_64 CPU : 32 cores Model Name : AMD EPYC 7B13
>
> — [habr.com/en/articles/851788/](https://habr.com/en/articles/851788/)

> OS : Ubuntu 20.04.1 Kernel : 5.15.0
>
> — [habr.com/en/articles/851788/](https://habr.com/en/articles/851788/)

</details>
