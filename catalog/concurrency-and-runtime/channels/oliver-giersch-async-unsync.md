# async-unsync (thread-local async channels)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT/Apache-2.0` · 🟡 stale

> Single-threaded async channels and semaphores with tokio::sync's API; 6-12x faster than Tokio's mpsc when sender and receiver share a task or thread.

| | |
|---|---|
| **Beats** | tokio::sync::mpsc bounded and unbounded channels (tokio 1.36) |
| **Claimed result** | Version 0.3.0: bounded 51,252 ns/iter vs 340,491 ns/iter for tokio's mpsc channel; unbounded 17,753 ns/iter vs 215,017 ns/iter. Version 0.2.0: bounded 185,203 vs 422,937 ns/iter, unbounded 29,767 vs 280,363 ns/iter. About 6.6x (bounded) and 12.1x (unbounded) at 0.3.0 (derived from page data). |
| **Workload** | libtest bench ported from Tokio's suite: inside block_on on a 6-worker multi-thread Tokio runtime, one task sends 5,000 usize values into a channel of capacity 1,000,000 (or unbounded) and then receives all of them. |
| **Metric** | ns per iteration (5,000 sends + 5,000 receives) |
| **Toolchain** | nightly (libtest bench); tokio 1.36 |
| **Measured** | 2024-03 |
| **Last commit** | 2024-03-12 |
| **Platforms** | Any Rust target; no_std with alloc; runtime-agnostic |
| **Install** | cargo add async-unsync |
| **Links** | [repository](https://github.com/oliver-giersch/async-unsync) · [documentation](https://docs.rs/async-unsync) · [benchmark](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/BENCHMARK.md) |

## Verdict

In the author's port of Tokio's uncontended channel benchmark, sending and then receiving 5,000 messages took 51,252 ns against 340,491 ns for Tokio's bounded mpsc and 17,753 ns against 215,017 ns for the unbounded one at version 0.3.0, so the README's 'up to 10x' is borne out (6.6x and 12.1x). The test has one task and no contention, which is the only setting the crate supports: its channels are not Send.

**Why tier C:** First-party; the benchmark source is in the repository (cargo +nightly bench --features=bench), but no hardware, OS or rustc version is given.

## Use it when

- Producer and consumer always run on the same thread, for example inside a LocalSet, a current-thread runtime or a single-threaded executor
- Channel operations are hot enough for synchronization overhead to show up in a profile

## Skip it when

- The two ends may run on different threads or be moved between worker threads: the types are not Send, so this is a compile error, not a slowdown
- Contended multi-producer workloads, which the benchmark does not cover

## How it is fast

The channel state lives in a RefCell-like cell instead of behind atomics and a semaphore, so a send or receive is a plain queue push or pop plus, when needed, waking one stored Waker. There are no atomic read-modify-writes, no cross-thread memory ordering and no cooperative-scheduling budget bookkeeping.

## What it costs

- !Send handles restrict it to thread-local tasks
- API mirrors tokio::sync but is a separate implementation, so behaviour such as fairness and closing semantics should be checked rather than assumed

## Problems with the evidence

- Only the uncontended, single-task case is benchmarked; the Tokio channels are paying for thread safety that this test never exercises
- No hardware or compiler is stated, and the latest numbers are from March 2024 against tokio 1.36
- The ratio varies a lot between versions of the crate (bounded 2.3x at 0.2.0, 6.6x at 0.3.0)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> By restricting their use to single-threaded/thread-local tasks only, the synchronization overhead can be entirely avoided, resulting in up to 10x faster channel operations.
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/README.md)

> To benchmark the `bounded` and `unbounded` channel performance in comparison with `tokio`'s (synchronized) `mpsc` channels using benchmarks ported from `tokio`'s own benchmark suite run:
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/BENCHMARK.md)

> Version `0.2.0`:  ``` running 4 tests test uncontented_bounded_sync     ... bench:     422,937 ns/iter (+/- 21,798) test uncontented_bounded_unsync   ... bench:     185,203 ns/iter (+/- 2,090) test uncontented_unbounded_sync   ... bench:     280,363 ns/iter (+/- 3,565) test uncontented_unbounded_unsync ... bench:      29,767 ns/iter (+/- 205)
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/BENCHMARK.md)

> Version `0.3.0`:  ``` running 4 tests test uncontented_bounded_sync     ... bench:     340,491 ns/iter (+/- 16,329) test uncontented_bounded_unsync   ... bench:      51,252 ns/iter (+/- 1,413) test uncontented_unbounded_sync   ... bench:     215,017 ns/iter (+/- 11,349) test uncontented_unbounded_unsync ... bench:      17,753 ns/iter (+/- 847)
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/BENCHMARK.md)

> tokio::runtime::Builder::new_multi_thread().worker_threads(6).build().unwrap()
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/benches/tokio.rs)

> let (tx, mut rx) = tokio::sync::mpsc::channel::<usize>(1_000_000);              for i in 0..5000 {                 tx.send(i).await.unwrap();             }
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/benches/tokio.rs)

> let (tx, mut rx) = async_unsync::bounded::channel::<usize>(1_000_000).into_split();
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/benches/tokio.rs)

> version = "1.36.0"
>
> — [github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f7…](https://github.com/oliver-giersch/async-unsync/blob/744913d00159f4b591677f737a345791e0eba011/Cargo.toml)

</details>
