# shared_memory + raw_sync (hand-rolled shared-memory ping-pong)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Named shared-memory segments plus spin events in them; a hand-rolled ping-pong on these beat pipes and sockets by 28-65x for small messages in two independent tests, 2.7x at 1 MB.

| | |
|---|---|
| **Beats** | Pipes (child stdin/stdout), Unix domain sockets and loopback TCP/UDP between two processes on one machine |
| **Claimed result** | 3tilley, 8-byte ping-pong on Linux, µs per round trip: shared_memory 0.173 vs stdin_stdout 4.802, tcp_nodelay 10.930 and udp 9.120, which the post lists as 27.7x, 63.1x and 52.6x; on Windows 0.189 vs 28.450 for pipes (150.2x). sattva9's rerun with larger payloads (AMD EPYC 7B13 VM), median round trip at 1 KB, 64 KB and 1024 KB: shared_memory 242.4 ns, 4.227 µs and 64.74 µs vs Unix stream socket 15.68 µs, 37.16 µs and 172.6 µs and stdin/stdout 16.36 µs, 46.83 µs and 1.342 ms. Against the Unix stream socket that is 65x, 8.8x and 2.7x (derived from page data). |
| **Workload** | Two processes alternate a request and a response over the transport (ping-pong), with the consumer started as a child process; 3tilley sends 8 bytes, sattva9 sends random payloads of 1 KB to 1 MB with core pinning and a 1 s warm-up. Timed with Divan, 1,000 round trips per sample. |
| **Metric** | latency |
| **Hardware** | 3tilley: 'a PC with a 4GHz processor' (Linux and Windows on different machines). sattva9: AMD EPYC 7B13 cloud VM, 32 cores |
| **OS** | 3tilley: Linux and Windows, versions not stated. sattva9: Ubuntu 20.04.1, kernel 5.15.0 |
| **Toolchain** | cargo bench with Divan, release profile; rustc not stated; shared_memory 0.12.4, raw_sync 0.1.5 |
| **Measured** | 2024-06-12 |
| **Last commit** | 2023-01-30 |
| **Platforms** | Linux, macOS, FreeBSD and Windows (shm_open/mmap or file mappings) |
| **Install** | cargo add shared_memory raw_sync |
| **Links** | [repository](https://github.com/elast0ny/shared_memory-rs) · [documentation](https://docs.rs/shared_memory) · [benchmark](https://3tilley.github.io/posts/simple-ipc-ping-pong/) |

## Verdict

Two independent ping-pong benchmarks agree that a shared_memory segment with raw_sync spin events beats every kernel transport they tried: 28x pipes and 63x TCP for 8-byte messages on Linux, and 65x a Unix stream socket at 1 KB. The lead narrows with payload size, to 2.7x at 1 MB, and the win is bought by busy-waiting in a single buffer slot, not by a faster messaging library.

**Why tier B:** Both measurements are by people unconnected to the crates' author, with public code (3tilley/rust-experiments, sattva9/rust-ipc) and text tables. 3tilley states only 'a PC with a 4GHz processor' and uses different machines for Linux and Windows; sattva9's machine is stated, neither gives a rustc version.

## Use it when

- Two cooperating processes you control exchange small fixed-size messages at high rates, and each can dedicate a core to spinning
- You are prototyping to see how much a shared-memory transport would buy before adopting a maintained one such as iceoryx2

## Skip it when

- You need queues, multiple readers or writers, variable-size messages, back-pressure or crash recovery; the benchmarks use a single buffer and a handshake
- CPU time matters more than microseconds: both sides busy-wait
- Large payloads, where the copy dominates and the gap to a Unix socket fell to 2.7x at 1 MB

## How it is fast

shared_memory maps one named segment into both processes; raw_sync's BusyEvent is a flag in that memory that each side spins on. A round trip is a memory write and a cache-line transfer, with no system call or kernel copy, so it costs about 1,000 cycles instead of the four read/write syscalls a socket or pipe ping-pong needs.

## What it costs

- All layout, synchronization and lifetime handling is hand-written unsafe code; a crashed peer leaves the segment and flags in an unknown state.
- Two cores pinned at 100% while waiting.

## Problems with the evidence

- Neither crate makes a performance claim; the numbers come from blog benchmarks that use them, and both crates are unmaintained.
- 3tilley's numbers are for 8-byte messages, and the Linux and Windows rows come from different machines with no CPU model stated.
- BusyEvent is a spin wait. The comparison is spinning shared memory against blocking kernel calls, which also explains why it uses far more CPU.
- 3tilley's post is from June 2024 and sattva9's rerun from October 2024; sattva9's original post (pranitha.dev) did not load when checked, so the machine is cited from the Habr translation.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> Linux 1 - stdin_stdout 4.802 208k 27.7x Linux 2 - tcp_nodelay 10.930 92k 63.1x
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> Linux 3 - udp 9.120 110k 52.6x Linux 4 - shared_memory 0.173 5770k 1.0x Windows 1 - stdin_stdout 28.450
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> Windows 4 - shared_memory 0.189 5280k 1.0x
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> 150.2x
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> With shared memory we can perform a ping-pong in under 200ns, or around 1000 processor cycles.
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> given we only have 8 bytes
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> I'm working on a PC with a 4GHz processor.
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> take these with a significant grain of salt as they are different machines.
>
> — [3tilley.github.io/posts/simple-ipc-ping-pong/](https://3tilley.github.io/posts/simple-ipc-ping-pong/)

> use raw_sync::events::{BusyEvent, EventImpl, EventInit, EventState};
>
> — [github.com/3tilley/rust-experiments/blob/bae128aafd69617aad07fc0641…](https://github.com/3tilley/rust-experiments/blob/bae128aafd69617aad07fc0641ca05575e904451/ipc/src/shmem.rs)

> raw_sync = "0.1.5" shared_memory = "0.12.4"
>
> — [github.com/3tilley/rust-experiments/blob/bae128aafd69617aad07fc0641…](https://github.com/3tilley/rust-experiments/blob/bae128aafd69617aad07fc0641ca05575e904451/ipc/Cargo.toml)

> ├─ shared_memory                     │               │               │               │         │ │  ├─ 1                224.2 ns      │ 915.6 ns      │ 242.4 ns      │ 344.9 ns      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ├─ 64               4.127 µs      │ 4.467 µs      │ 4.227 µs      │ 4.245 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ╰─ 1024             64.21 µs      │ 72.53 µs      │ 64.74 µs      │ 65.09 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> ├─ stdin_stdout                      │               │               │               │         │ │  ├─ 1                16.06 µs      │ 31.34 µs      │ 16.36 µs      │ 16.54 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ├─ 64               39.4 µs       │ 61.39 µs      │ 46.83 µs      │ 49.66 µs      │ 100     │ 100
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benchmarks.md)

> │  ╰─ 1024             1.194 ms      │ 1.596 ms      │ 1.342 ms      │ 1.356 ms      │ 100     │ 100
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

> use raw_sync::events::{BusyEvent, EventImpl, EventInit, EventState};
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/src/shmem.rs)

> const LENS: &[usize] = &[1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024];
>
> — [github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef025…](https://github.com/sattva9/rust-ipc/blob/03a3a5c8e59991fb60324a6562dcfef0258d718d/benches/examples.rs)

> Env : Linux Cloud VM Arch : x86_64 CPU : 32 cores Model Name : AMD EPYC 7B13
>
> — [habr.com/en/articles/851788/](https://habr.com/en/articles/851788/)

> OS : Ubuntu 20.04.1 Kernel : 5.15.0
>
> — [habr.com/en/articles/851788/](https://habr.com/en/articles/851788/)

</details>
