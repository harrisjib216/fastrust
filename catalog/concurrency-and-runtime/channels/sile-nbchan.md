# nbchan (non-blocking oneshot channel, against std::sync::mpsc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Channels](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Lock-free non-blocking oneshot and mpsc channels whose oneshot ran 1.5x to 2.8x faster than std::sync::mpsc for single messages in 2017.

| | |
|---|---|
| **Beats** | std::sync::mpsc::channel used for a single message, as of Rust 1.18 nightly (before std's 2023 switch to a crossbeam-channel implementation) |
| **Claimed result** | cargo bench, nbchan oneshot vs std mpsc: channel creation 23 vs 64 ns/iter, send to a dropped receiver 40 vs 85 ns, send then try_recv 35 vs 82 ns, send and receive across threads 71 vs 108 ns; about 1.5x to 2.8x (derived from page data) |
| **Workload** | Create a channel, send one value and receive it (or fail to send), once per iteration; one variant hands the endpoints to other threads |
| **Metric** | time per iteration (libtest #[bench], ns/iter) |
| **Hardware** | Intel Core i7-6600U @ 2.60GHz |
| **OS** | Ubuntu 17.04 |
| **Toolchain** | rustc 1.18.0-nightly (036983201 2017-04-26), cargo bench |
| **Measured** | 2017-05-08 |
| **Last commit** | 2018-07-21 |
| **Platforms** | Any target with std |
| **Install** | cargo add nbchan |
| **Links** | [repository](https://github.com/sile/nbchan) · [documentation](https://docs.rs/nbchan) · [benchmark](https://github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d8/README.md) |

## Verdict

The 2017 numbers show nbchan's oneshot 1.5x to 2.8x faster than std::sync::mpsc, but each benchmark creates a fresh channel per message, so it mostly measures allocation and setup of a general-purpose queue against a one-slot cell. std::sync::mpsc was reimplemented on crossbeam-channel in Rust 1.67, and nbchan hasn't changed since 2018.

**Why tier A:** Benchmark code in the repository at the measured version, with the CPU, OS and exact nightly rustc printed alongside the output.

## Use it when

- You pass exactly one value between threads and poll for it with try_recv
- You are stuck on an old toolchain where std::sync::mpsc is the pre-1.67 implementation

## Skip it when

- You need blocking receives: nbchan only offers try_recv
- You are on a current toolchain; compare with std::sync::mpsc (now crossbeam-based) or the oneshot crate first

## How it is fast

A oneshot channel is a single shared slot updated with atomics, and each endpoint is one pointer (8 bytes against std's 16). std's mpsc of the time allocated a channel that started in oneshot mode but carried the machinery to upgrade to a stream or shared queue, which made creation and first send dearer.

## What it costs

- Non-blocking API only
- Unmaintained since 2018

## Problems with the evidence

- Measured with a 2017 nightly against the old std::sync::mpsc, which Rust 1.67 replaced
- Each iteration includes channel allocation, which dominates these tiny benchmarks
- The README numbers are from v0.1.0, before the mpsc channels were added
- Single laptop CPU

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> DISTRIB_DESCRIPTION="Ubuntu 17.04"
>
> — [github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d…](https://github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d8/README.md)

> model name      : Intel(R) Core(TM) i7-6600U CPU @ 2.60GHz
>
> — [github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d…](https://github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d8/README.md)

> rustc 1.18.0-nightly (036983201 2017-04-26)
>
> — [github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d…](https://github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d8/README.md)

> test create_nbchan_oneshot                ... bench:          23 ns/iter (+/- 1) test create_std_mpsc                      ... bench:          64 ns/iter (+/- 6) test failure_send_nbchan_oneshot          ... bench:          40 ns/iter (+/- 1) test failure_send_std_mpsc                ... bench:          85 ns/iter (+/- 6) test multithread_send_recv_nbchan_oneshot ... bench:          71 ns/iter (+/…
>
> — [github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d…](https://github.com/sile/nbchan/blob/461ff410838337f4941ac55f95d9bec3132aa2d8/README.md)

> let (tx, rx) = std_mpsc::channel();                tx.send(1).unwrap();                assert!(rx.try_recv().is_ok());
>
> — [github.com/sile/nbchan/blob/9fc539d102a9821ab7b927f6e4471f5070e47e0…](https://github.com/sile/nbchan/blob/9fc539d102a9821ab7b927f6e4471f5070e47e0c/benches/lib.rs)

> in this release the implementation is switched out to be based on crossbeam-channel
>
> — [blog.rust-lang.org/2023/01/26/Rust-1.67.0/](https://blog.rust-lang.org/2023/01/26/Rust-1.67.0/)

</details>
