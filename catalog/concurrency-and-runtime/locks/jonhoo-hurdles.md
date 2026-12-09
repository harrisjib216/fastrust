# hurdles (spinning counter-based thread barrier, against std::sync::Barrier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> A counter-based spinning thread barrier that took 7x to 50x less time per round than std::sync::Barrier in its 2017 benchmarks.

| | |
|---|---|
| **Beats** | std::sync::Barrier (a Mutex plus Condvar), as of mid-2017 |
| **Claimed result** | Time per Barrier::wait round, std vs hurdles. i7-5600U laptop: 2 threads 2,054 vs 190 ns/iter, 4 threads 11,913 vs 236 ns/iter. Dual Xeon E5-2660 v3: 4 threads 4,762 vs 689 ns/iter, 8 threads 17,545 vs 1,380, 16 threads 38,215 vs 2,970, 32 threads 94,266 vs 3,838; about 7x to 50x (derived from page data) |
| **Workload** | N threads repeatedly waiting on one shared barrier; the benchmark thread times its own wait calls |
| **Metric** | time per barrier round (libtest #[bench], ns/iter) |
| **Hardware** | Intel Core i7-5600U (2 cores, 4 threads) laptop; Dell server with 2x 10-core Intel Xeon E5-2660 v3 across two NUMA nodes |
| **Toolchain** | nightly (libtest #[bench] behind the nightly feature) |
| **Measured** | 2017-06 |
| **Last commit** | 2018-12-04 |
| **Platforms** | Any target with std threads |
| **Install** | cargo add hurdles |
| **Links** | [repository](https://github.com/jonhoo/hurdles) · [documentation](https://docs.rs/hurdles) · [benchmark](https://github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22de84/README.md) |

## Verdict

In 2017 a barrier round took 7x to 50x less time than std::sync::Barrier on a laptop and a dual-socket Xeon. The gain comes from spinning instead of sleeping, which burns a core per waiting thread, and std's Mutex and Condvar were rebuilt on futexes in Rust 1.62, so the gap today is unmeasured.

**Why tier C:** First-party libtest numbers with the benchmark in the crate and CPUs named, but no compiler version and nothing measured since 2017.

## Use it when

- Threads reach the barrier at nearly the same time and round latency matters, as in lock-step simulations or benchmarks
- You have a spare core per waiting thread

## Skip it when

- Waits are long or staggered: the README says to use std::sync::Barrier then
- Threads outnumber cores, where spinning steals time from the threads you are waiting for

## How it is fast

It implements the centralized sense-reversing barrier from Mellor-Crummey and Scott: each thread decrements a shared atomic counter and spins on a generation flag, yielding only after a while. std::sync::Barrier takes a Mutex and sleeps on a Condvar, so every round pays for lock contention and thread wake-ups.

## What it costs

- Waiting threads spin and never sleep
- Barrier is Clone and wait takes &mut self, so it isn't a drop-in replacement for std's API

## Problems with the evidence

- Measured in 2017; std's Mutex and Condvar moved to a futex-based implementation on Linux in Rust 1.62 (2022), which is not reflected
- Spinning trades CPU time for latency, which the per-round time doesn't show
- No compiler version or OS given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Modern laptop with 2-core (4HT) Intel Core i7-5600U @ 2.60GHz:
>
> — [github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22…](https://github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22de84/README.md)

> test tests::ours_2 ... bench:         190 ns/iter (+/- 24) test tests::std_2  ... bench:       2,054 ns/iter (+/- 822) test tests::ours_4 ... bench:         236 ns/iter (+/- 2) test tests::std_4  ... bench:      11,913 ns/iter (+/- 60)
>
> — [github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22…](https://github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22de84/README.md)

> Dell server with 2x 10-core (20HT) Intel Xeon E5-2660 v3 @ 2.60GHz across two NUMA nodes:
>
> — [github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22…](https://github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22de84/README.md)

> test tests::ours_4  ... bench:         689 ns/iter (+/- 9) test tests::std_4   ... bench:       4,762 ns/iter (+/- 151) test tests::ours_8  ... bench:       1,380 ns/iter (+/- 13) test tests::std_8   ... bench:      17,545 ns/iter (+/- 288) test tests::ours_16 ... bench:       2,970 ns/iter (+/- 33) test tests::std_16  ... bench:      38,215 ns/iter (+/- 469) test tests::ours_32 ... bench:       3…
>
> — [github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22…](https://github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22de84/README.md)

> However, if barriers are staggered and far between, then you may want to use [`std::sync::Barrier`] instead, as it is better about handling long waits.
>
> — [github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22…](https://github.com/jonhoo/hurdles/blob/d225d56968c20d49e8247c2086f2917fca22de84/README.md)

> Rust's standard library now ships with a raw futex-based implementation of these locks on Linux, which is very lightweight and doesn't require extra allocation.
>
> — [blog.rust-lang.org/2022/06/30/Rust-1.62.0/](https://blog.rust-lang.org/2022/06/30/Rust-1.62.0/)

</details>
