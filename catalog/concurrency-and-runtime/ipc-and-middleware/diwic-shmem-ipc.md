# shmem-ipc (memfd-sealed shared-memory ring buffer for untrusted IPC on Linux)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0/MIT` · 🟡 stale

> Linux shared-memory SPSC ring for untrusted processes: 3x faster than a Unix socket pair for 64 KiB messages in its own benchmark.

| | |
|---|---|
| **Beats** | A std UnixStream socket pair (and D-Bus signals through the dbus crate) |
| **Claimed result** | 64K packet: three times faster than unix sockets and 60 times faster than D-Bus |
| **Workload** | Passing a buffer of u64s (40 B to 8 MiB) through the ring, a UnixStream pair or a D-Bus signal and summing it on the receiving side, in one thread. |
| **Metric** | time per transfer |
| **OS** | Linux |
| **Toolchain** | Criterion 0.3 |
| **Last commit** | 2022-11-22 |
| **Platforms** | Linux only (memfd sealing, eventfd) |
| **Install** | cargo add shmem-ipc |
| **Links** | [repository](https://github.com/diwic/shmem-ipc) · [documentation](https://docs.rs/shmem-ipc) · [benchmark](https://github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f13ee4/README.md) |

## Verdict

The README's Criterion chart shows the sharedring SPSC queue ahead of a Unix socket pair at every message size, and the text reads off a 64 KiB packet as three times faster than Unix sockets and 60 times faster than D-Bus. The mechanism is sound: data is written once into sealed shared memory instead of being copied through the kernel. The author is candid that a Unix socket is not that much slower and that D-Bus is a higher-level protocol. The benchmark sends and receives in the same thread of one process with the unsafe trusted send/receive path, so cross-process wake-up latency is not measured, and the numbers come from a 2020-2022 era chart with no hardware stated.

**Why tier C:** First-party; the Criterion benchmark is in the repository, but the figures are read from a log-scale chart and no hardware, kernel or date is given.

## Use it when

- Streaming large buffers (audio, video frames) between processes on Linux where copies dominate
- The peer is untrusted and you still want shared memory

## Skip it when

- Small messages or non-Linux targets: a Unix socket is simpler and, by the author's account, not that much slower

## How it is fast

Sender and receiver map the same memfd, sealed so neither side can shrink it under the other, and pass data through a wait-free ring buffer signalled with eventfd, so each message is written once into shared memory instead of copied into and out of a kernel socket buffer.

## What it costs

- Setup requires passing the memfd and eventfds over another channel (D-Bus or a Unix socket)

## Problems with the evidence

- Measured within one thread using the unsafe trusted send/receive calls; real cross-process use adds wake-ups
- Ratios read from a chart; no hardware stated; no commits since 2022

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Notice the log scale: for a 64K packet, sharedring is a three times faster than unix sockets, and 60 times faster than D-Bus. (D-Bus is a higher level protocol, so that comparison is to some degree comparing apples and oranges.)
>
> — [github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f…](https://github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f13ee4/README.md)

> is easier to set up and is not that much slower (see benchmark below).
>
> — [github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f…](https://github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f13ee4/README.md)

> As for Linux, this crate uses memfd sealing to ensure safety between untrusted processes, and ringbuffer signaling is done using eventfd for best performance.
>
> — [github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f…](https://github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f13ee4/README.md)

> let (mut sender, mut receiver) = net::UnixStream::pair().unwrap();
>
> — [github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f…](https://github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f13ee4/benches/sharedring1.rs)

> s.send_trusted(|p| {
>
> — [github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f…](https://github.com/diwic/shmem-ipc/blob/e99076d2f36d7ad0a34d84187120d5a315f13ee4/benches/sharedring1.rs)

</details>
