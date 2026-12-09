# mempool

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense OR MIT` · 🔴 abandoned

> A deprecated per-thread value pool whose owner-thread fast path took 1 ns against 46 ns for a Mutex pool in 2016; its author points users to thread_local instead.

| | |
|---|---|
| **Beats** | A Mutex-protected pool, an MPMC queue, and crossbeam 0.2's MsQueue, SegQueue and Treiber stack |
| **Claimed result** | Single-threaded get-and-return: mempool_get_put_tls 1 ns/iter vs 46 ns/iter for a Mutex pool, 30 ns/iter for an MPMC queue, and 87 to 105 ns/iter for crossbeam's queues. |
| **Workload** | One thread getting a pooled value and dropping it in a loop (libtest) |
| **Metric** | time per get/put (ns/iter) |
| **Toolchain** | Rust nightly with the nightly feature (version not stated) |
| **Measured** | 2016-04 |
| **Last commit** | 2026-06-29 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add mempool (deprecated; use thread_local instead) |
| **Links** | [repository](https://github.com/BurntSushi/mempool) · [documentation](https://docs.rs/mempool) · [benchmark](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/README.md) |

## Verdict

The 1 ns vs 46 ns gap is real for what it measures, a single thread repeatedly fetching its own cached value, but the fast path only returns a reference to the owner thread's value while the Mutex pool actually pops and pushes, every other thread goes through a global Mutex<HashMap>, and the author deprecated the crate 11 days after switching to this approach in favour of thread_local.

**Why tier C:** First-party README with libtest output and public benchmark code; no hardware, OS or compiler version.

## Use it when

- Not for new code; the same owner-thread fast path idea is worth knowing when one thread dominates access to a per-thread cache, and thread_local provides it maintained

## Skip it when

- Always: the crate is deprecated and its description says do not use
- Many threads use the pool, since every non-owner thread takes a global mutex

## How it is fast

The first thread to call get becomes the owner: its value is stored inline and returned after one relaxed atomic load and a thread-id comparison, with no lock and no queue operation. Other threads look up their own boxed value in a Mutex<HashMap> keyed by thread id.

## What it costs

- Values are per thread and cannot be shared across threads
- Uses unsafe pointer casts to hand out references into the map

## Problems with the evidence

- Not like for like: the TLS approach returns a reference to an existing value, while the Mutex and queue pools remove and reinsert a value
- Single-threaded only; the README itself says the multithreaded case is probably slower than it needs to be
- 2016 numbers against crossbeam 0.2 on an unstated machine
- Deprecated by the author in favour of thread_local's CachedThreadLocal (since folded into ThreadLocal)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> **THIS CRATE IS DEPRECATED**. Instead, you should prefer the [`thread_local`](https://github.com/Amanieu/thread_local-rs) crate.
>
> — [github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4…](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/README.md)

> This crate currently uses the `mempool_get_put_tls` approach.
>
> — [github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4…](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/README.md)

> test bench::crossbeam_ms_get_put      ... bench:         105 ns/iter (+/- 4) test bench::crossbeam_seg_get_put     ... bench:          87 ns/iter (+/- 25) test bench::crossbeam_treiber_get_put ... bench:          93 ns/iter (+/- 1) test bench::mempool_get_put_tls       ... bench:           1 ns/iter (+/- 0) test bench::mpmc_get_put              ... bench:          30 ns/iter (+/- 0) test bench::mu…
>
> — [github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4…](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/README.md)

> The current implementation is very fast for single threaded use, but probably slower than it needs to be for multithreaded use.
>
> — [github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4…](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/README.md)

> // If the owner has already been assigned and this thread is the owner,         // then just return a reference to the owner's cache.
>
> — [github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4…](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/src/lib.rs)

> let mut global = self.global.lock().unwrap();
>
> — [github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4…](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/src/lib.rs)

> description = "UNMAINTAINED AND DEPRECATED, DO NOT USE, SEE `thread_local` instead"
>
> — [github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4…](https://github.com/BurntSushi/mempool/blob/b3691c1d18330c542db5d096ed5d3aa4ffbf304e/Cargo.toml)

</details>
