# defer-drop

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Garbage collection and shared ownership](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (crossbeam-channel, once_cell)` · `MPL-2.0` · ⚪ finished

> Wrapper that sends values to a background thread to be dropped, cutting a 102 ms drop to 178 µs on the calling thread.

| | |
|---|---|
| **Beats** | Dropping the value in place on the current thread (ordinary Drop) |
| **Claimed result** | Duration of deferred drop: 178µs vs foreground drop: 102.5139ms for a 1000x1000 Vec of Strings; about 576x lower drop latency on the calling thread (derived from page data) |
| **Workload** | Drop a Vec<Vec<String>> holding one million short Strings |
| **Metric** | Time spent in the drop call on the calling thread |
| **Measured** | 2020-05 |
| **Last commit** | 2022-11-02 |
| **Platforms** | Anywhere std threads run |
| **Install** | cargo add defer-drop |
| **Links** | [repository](https://github.com/Lucretiel/defer-drop) · [documentation](https://docs.rs/defer-drop) · [benchmark](https://github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf4431039644525b7bf697ad/README.md) |

## Verdict

The README times the drop call of a million-String Vec<Vec<String>> at 178 µs when deferred against 102.5 ms in the foreground. That is latency moved off the caller, not work removed: the same deallocation still runs on one global background thread, which can fall behind with unbounded memory growth, and the article that inspired it ("10000x faster") measured the same handoff.

**Why tier C:** First-party output of an example in the repository (cargo run --example demo); no hardware or toolchain.

## Use it when

- A latency-sensitive thread (UI, request handler) drops large nested structures and profiling shows the drop on the critical path

## Skip it when

- Total throughput matters more than one thread's latency: the work still happens, plus a channel send
- Values must be destroyed before something else happens (file handles, locks): ordering and timing are not guaranteed
- Garbage is produced faster than one thread can free it

## How it is fast

DeferDrop<T> sends its inner value over an unbounded channel to a single global worker thread when it is dropped, so the caller pays only for a channel send while the recursive deallocation happens elsewhere.

## What it costs

- Non-deterministic destruction timing
- Allocator contention between threads can make the background free slower than an in-place one

## Problems with the evidence

- Measures caller latency, not total CPU time
- One global worker thread with an unbounded queue
- Drops still queued when main exits are silently skipped

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Duration of deferred drop: 178µs
>
> — [github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf443103964452…](https://github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf4431039644525b7bf697ad/README.md)

> Duration of foreground drop: 102.5139ms
>
> — [github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf443103964452…](https://github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf4431039644525b7bf697ad/README.md)

> There is only one global worker thread. Dropped values are enqueued in an unbounded channel to be consumed by this thread; if you produce more garbage than the thread can handle, this will cause unbounded memory consumption.
>
> — [github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf443103964452…](https://github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf4431039644525b7bf697ad/README.md)

> Inspired by [this article](https://abramov.io/rust-dropping-things-in-another-thread) by Aaron Abramov.
>
> — [github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf443103964452…](https://github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf4431039644525b7bf697ad/README.md)

> .take(1000)
>
> — [github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf443103964452…](https://github.com/Lucretiel/defer-drop/blob/85daff0b3a809383cf4431039644525b7bf697ad/README.md)

</details>
