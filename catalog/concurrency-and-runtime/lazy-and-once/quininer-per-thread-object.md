# per-thread-object (per-object thread-local storage)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Lazy statics and one-time init](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Per-object thread-local storage built on std::thread_local!; its README's 1.69x lead over the thread_local crate dates from May 2020 and predates thread_local 1.1.

| | |
|---|---|
| **Beats** | The thread_local crate's ThreadLocal (1.x), with std::thread_local! as the floor |
| **Claimed result** | 500 accesses per worker: per-thread-object 1.6545 us vs thread_local 2.7996 us vs std::thread_local! 1.5725 us vs os-thread-local 1.5708 us, about 1.69x faster than thread_local (derived from page data) |
| **Workload** | Each rayon task reads a per-object thread-local u64 500 times (get_or_init / get_or), timed inside the task with iter_custom |
| **Metric** | Time per iteration (Criterion) |
| **Measured** | 2020-05 |
| **Last commit** | 2025-06-20 |
| **Platforms** | Any target with std (uses std::thread_local! only) |
| **Install** | cargo add per-thread-object |
| **Links** | [repository](https://github.com/quininer/per-thread-object) · [documentation](https://docs.rs/per-thread-object) · [benchmark](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/README.md) |

## Verdict

The README's Criterion numbers have 500 accesses take 1.6545 us with per-thread-object against 2.7996 us with the thread_local crate (about 1.69x) and 1.5725 us with std::thread_local!. That block has not changed since the README was added on 2020-05-10, when thread_local 1.0.1 was current. thread_local 1.1.0 (January 2021) and its later releases replaced that implementation, and this crate moved to a stack-token API in 2022, so the published lead describes neither crate as it is today. The bench code is sound: rayon workers time their own loops through iter_custom and every value goes through black_box.

**Why tier C:** Criterion bench in the repository, but the README numbers are undated and give no hardware or rustc version.

## Use it when

- You need per-object thread-locals whose values are dropped at thread exit rather than when the container is dropped
- Many ThreadLocal objects would exceed PTHREAD_KEYS_MAX with os-thread-local

## Skip it when

- A static std::thread_local! works for your case
- You only want speed: re-run against a current thread_local before choosing

## How it is fast

Each thread caches a small id in a std::thread_local!, and the object keeps a page of slots indexed by that id, so access for up to N threads is a lock-free O(1) index; values are freed when their thread exits.

## What it costs

- Access needs a stack token created per scope
- Slightly slower than std::thread_local! by its own admission

## Problems with the evidence

- README numbers were added on 2020-05-10 against thread_local 1.0.1 and never re-run; thread_local 1.1.0 (2021-01-07) and later changed its implementation
- The crate's own API changed to stack tokens in 2022 after the numbers were taken
- No hardware or rustc version

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> std::thread_local!      time:   [1.5702 us 1.5725 us 1.5751 us]
>
> — [github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c9…](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/README.md)

> per-thread-object       time:   [1.6411 us 1.6545 us 1.6697 us]
>
> — [github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c9…](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/README.md)

> thread_local            time:   [2.7854 us 2.7996 us 2.8142 us]
>
> — [github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c9…](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/README.md)

> os-thread-local         time:   [1.5628 us 1.5708 us 1.5801 us]
>
> — [github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c9…](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/README.md)

> But since we store thread id in `std::thread_local!`, so we will be slightly slower than `std::thread_local!`.
>
> — [github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c9…](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/README.md)

> const N: usize = 500;
>
> — [github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c9…](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/benches/tls.rs)

> black_box(*tl.get_or_init(token, || 0x42));
>
> — [github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c9…](https://github.com/quininer/per-thread-object/blob/a7e3f1985cf59449ee3a26c94322698bd32774b5/benches/tls.rs)

> thread_local            time:   [2.7854 us 2.7996 us 2.8142 us]
>
> — [github.com/quininer/per-thread-object/blob/473fc2effaed223d25710b02…](https://github.com/quininer/per-thread-object/blob/473fc2effaed223d25710b0280644b56b73c28ed/README.md)

</details>
