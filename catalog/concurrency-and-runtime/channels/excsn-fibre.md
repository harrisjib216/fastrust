# fibre (oneshot channels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Suite of sync/async SPSC, MPSC, SPMC, MPMC and oneshot channels; only its single-sender oneshot is shown beating tokio's, by about 1.3x.

| | |
|---|---|
| **Beats** | tokio::sync::oneshot |
| **Claimed result** | Full cycle, 100 ops: exclusive() 51.615 Melem/s and clonable oneshot() 39.174 vs tokio 40.444; transfer only: exclusive 93.707 vs tokio 68.538; ping-pong 1000 ops: 172.94 vs 163.39 Kelem/s |
| **Workload** | Creating, sending and receiving async oneshot channels; transfer-only, cross-thread and ping-pong variants |
| **Metric** | throughput (elements per second) |
| **Hardware** | MacBook M4 Pro |
| **OS** | macOS |
| **Toolchain** | Criterion |
| **Last commit** | 2026-12-07 |
| **Platforms** | portable |
| **Install** | cargo add fibre |
| **Links** | [repository](https://github.com/excsn/fibre) · [documentation](https://docs.rs/fibre) · [benchmark](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md) |

## Verdict

The only published comparison with another crate is oneshot against tokio: the exclusive single-sender variant is about 1.3x faster (51.615 vs 40.444 Melem/s full cycle at 100 ops), but the default clonable oneshot is level with or slightly behind tokio (39.174 vs 40.444), and the wake-latency ping-pong is within 3%. The SPSC/MPSC/MPMC throughput highlights are absolute numbers with no baseline.

**Why tier C:** First-party Criterion results with the benches in the repository and the machine named (MacBook M4 Pro), but no compiler, flags or date.

## Use it when

- You hand out many single-sender request/reply oneshots and can use exclusive() or pair_pool()
- You want sync and async ends on the same channel types

## Skip it when

- You would use the default clonable oneshot(): it was no faster than tokio's
- You are choosing an MPSC/MPMC channel on speed: no comparison with crossbeam, flume or tokio is published

## How it is fast

Separate algorithms per pattern (lock-free ring buffers for SPSC, lock-free lists for MPSC, cache-padded atomics); the exclusive oneshot drops the clonable sender's bookkeeping, and pooled oneshots reuse slots to avoid allocation.

## What it costs

- MPL-2.0 licence (file-level copyleft)
- Many specialised channel types to choose between instead of one general channel

## Problems with the evidence

- Only the oneshot benchmarks include another crate; the README's headline channel throughputs have no baseline
- No compiler version, flags or date

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> **Test Machine:** MacBook M4 Pro
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> Every group runs the clonable `oneshot()`, the single-sender `oneshot::exclusive()`, and `tokio::sync::oneshot` as reference.
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> | OneshotAsync | 100 | 2.4812 µs / 2.5527 µs / 2.6236 µs | 38.116 Melem/s / 39.174 Melem/s / 40.302 Melem/s |
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> | OneshotExclusiveAsync | 100 | 1.9155 µs / 1.9374 µs / 1.9741 µs | 50.656 Melem/s / 51.615 Melem/s / 52.207 Melem/s |
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> | OneshotTokioAsync | 100 | 2.4402 µs / 2.4726 µs / 2.5080 µs | 39.873 Melem/s / 40.444 Melem/s / 40.981 Melem/s |
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> | OneshotExclusiveAsyncXfer | 100 | 1.0631 µs / 1.0672 µs / 1.0711 µs | 93.364 Melem/s / 93.707 Melem/s / 94.065 Melem/s |
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> | OneshotTokioAsyncXfer | 100 | 1.4398 µs / 1.4590 µs / 1.4797 µs | 67.583 Melem/s / 68.538 Melem/s / 69.453 Melem/s |
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> | OneshotExclusivePingPong | 1000 | 5.5610 ms / 5.7823 ms / 5.8921 ms | 169.72 Kelem/s / 172.94 Kelem/s / 179.82 Kelem/s |
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> | OneshotTokioPingPong | 1000 | 6.0263 ms / 6.1202 ms / 6.2185 ms | 160.81 Kelem/s / 163.39 Kelem/s / 165.94 Kelem/s |
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/docs/benches/oneshot.md)

> Benchmarks on Apple M4 Pro; full results in `docs/benches/`.
>
> — [github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a67…](https://github.com/excsn/fibre/blob/29ba35a52a425e0061317eb83046008cabe2a675/channels/README.md)

</details>
