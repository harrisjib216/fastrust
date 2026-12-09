# recloser (lock-free circuit breaker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Circuit breakers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Circuit breaker with atomic state instead of a mutex; about 10-17x faster than failsafe under 8-thread contention in a 2019 benchmark that mostly times the open-state rejection path.

| | |
|---|---|
| **Beats** | failsafe (failsafe-rs) CircuitBreaker, whose state machine sits behind a parking_lot Mutex |
| **Claimed result** | i7-6700HQ, one batch of calls per thread: recloser_simple 358.67 us vs failsafe_simple 406.90 us; recloser_concurrent 674.26 us vs failsafe_concurrent 11.613 ms ('10x better performances'; about 17x derived from page data) |
| **Workload** | 10,000 calls per thread to a closure that fails one time in five, through one shared circuit breaker, on 1 thread and on all cores with rayon |
| **Metric** | Time per batch of calls (Criterion) |
| **Hardware** | Intel Core i7-6700HQ (8 threads) |
| **Measured** | 2019-06 |
| **Last commit** | 2026-06-20 |
| **Platforms** | Any Rust target with std; sync and async (futures) APIs |
| **Install** | cargo add recloser |
| **Links** | [repository](https://github.com/lerouxrgd/recloser) · [documentation](https://docs.rs/recloser) · [benchmark](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/README.md) |

## Verdict

With 8 threads hammering one breaker, recloser took 674.26 us against 11.613 ms for failsafe (about 17x, derived from page data; the README says 10x), and single-threaded they are equal (358.67 us vs 406.90 us). The concurrent gap is plausible, since failsafe takes a Mutex on every call while recloser reads its state through a crossbeam-epoch atomic pointer. But the benchmark does not exercise what it seems to: sleep() advances a fake_clock that neither library reads outside cfg(test), the two breakers use different policies (a 1% error rate over 10 calls vs open on the first failure), and with 20% of calls failing both spend nearly the whole run in the open state rejecting calls, so it measures the rejection fast path. The numbers date from June 2019, against failsafe 0.3.

**Why tier C:** Public Criterion code and the CPU stated, first-party; no toolchain or OS, numbers from 2019, and the published code has the inert clock and mismatched policies described above.

## Use it when

- Many threads share one breaker on a hot path and lock contention shows up in profiles

## Skip it when

- Calls are network requests taking milliseconds, where either breaker's overhead is negligible
- You need failsafe's richer backoff and failure-policy combinators

## How it is fast

The breaker state is an atomically swapped pointer (crossbeam-epoch), so checking whether a call is permitted takes no lock; outcomes go into a ring of AtomicBool guarded by a short spin lock. failsafe locks a Mutex around its state machine on every permission check and every recorded outcome.

## What it costs

- Failure-rate policy over a fixed ring of recent calls only; no time-windowed policies

## Problems with the evidence

- sleep() advances fake_clock, which neither library reads in a bench build, so no breaker ever leaves the open state on schedule
- The two breakers are configured with different failure policies
- With 20% failures both breakers are open for most of the run, so the benchmark times rejected calls
- Measured in June 2019 against failsafe 0.3; the bench now depends on failsafe 1, never re-measured
- The README's 10x understates its own numbers (about 17x)

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks for `Recloser` and `failsafe::CircuitBreaker` - Single threaded workload: same performances - Multi threaded workload: `Recloser` has **10x** better performances
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/README.md)

> recloser_simple         time:   [355.17 us 358.67 us 362.52 us] failsafe_simple         time:   [403.47 us 406.90 us 410.29 us] recloser_concurrent     time:   [668.44 us 674.26 us 680.48 us] failsafe_concurrent     time:   [11.523 ms 11.613 ms 11.694 ms]
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/README.md)

> These benchmarks were run on a `Intel Core i7-6700HQ @ 8x 3.5GHz` CPU.
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/README.md)

> fn sleep(time: u64) {     FakeClock::advance_time(time); }
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/benches/recloser.rs)

> Recloser::custom()         .error_rate(0.01)         .closed_len(10)
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/benches/recloser.rs)

> let policy = failure_policy::consecutive_failures(1, backoff);
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/benches/recloser.rs)

> #[cfg(test)] use fake_clock::FakeClock as Instant;
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/src/recloser.rs)

> #[cfg(not(test))] use std::time::Instant;
>
> — [github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d…](https://github.com/lerouxrgd/recloser/blob/435513a4c42f1b0ed3413a9abe53ff9d7ab9a034/src/recloser.rs)

> shared: Mutex<Shared<POLICY>>,
>
> — [docs.rs/crate/failsafe/1.3.0/source/src/state_machine.rs](https://docs.rs/crate/failsafe/1.3.0/source/src/state_machine.rs)

</details>
