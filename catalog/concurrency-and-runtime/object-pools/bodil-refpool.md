# refpool (pooled Box and Rc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0+` · 🔴 abandoned

> Box and Rc replacements that recycle memory through a thread-local pool; claimed 2x faster than the system allocator on Linux and 5-6x on Windows, with no published numbers.

| | |
|---|---|
| **Beats** | Box::new and Rc::new on the system allocator |
| **Claimed result** | No measurements published. The docs say preliminary benchmarks show it approximately twice as fast as the system allocator on Linux and 5-6 times as fast on Windows when the pool is non-empty. |
| **Workload** | Allocating values through a non-empty pool vs the system allocator (the repo's bench allocates batches of 1,024 to 131,072 values) |
| **Metric** | allocation time (relative, unquantified) |
| **OS** | Linux and Windows |
| **Last commit** | 2021-06-03 |
| **Platforms** | Any Rust target with std; single-threaded pools only |
| **Install** | cargo add refpool |
| **Links** | [repository](https://github.com/bodil/refpool) · [documentation](https://docs.rs/refpool) · [benchmark](https://github.com/bodil/refpool/blob/647f4c824c507f167d7bfcf662fd4a8a8124e3df/src/lib.rs) |

## Verdict

The speedup is stated only in prose ('approximately twice as fast on Linux, and 5-6 times as fast on Windows', 'preliminary benchmarks'); the repo has a criterion bench but no published results, the claim dates from 2019-2020, and the crate has had no commits since 2021.

**Why tier D:** First-party prose with no published measurements, hardware or toolchain.

## Use it when

- Single-threaded code repeatedly allocates and frees many values of one type (for example persistent data structure nodes) on a slow system allocator such as Windows'

## Skip it when

- Values cross threads: there is no Arc equivalent, by design
- You already use a fast general-purpose allocator such as mimalloc or jemalloc, which the docs say leaves less to gain
- You need trait objects (Pool only takes Sized types)

## How it is fast

Freed allocations go onto a per-type free list instead of back to the allocator, so the next allocation is a pop; PoolDefault/PoolClone can also skip initialising memory the type doesn't need.

## What it costs

- Pool memory stays reserved up to the pool's maximum size
- Constructors need a pool argument, so it isn't a drop-in replacement for Box::new/Rc::new

## Problems with the evidence

- No benchmark results published, only 'preliminary benchmarks' in prose
- Unmaintained since 2021
- The README says six times on Windows; the crate docs say 5-6 times

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> benchmarks show it's approximately twice as fast on Linux, and 5-6 times as
>
> — [github.com/bodil/refpool/blob/647f4c824c507f167d7bfcf662fd4a8a8124e…](https://github.com/bodil/refpool/blob/647f4c824c507f167d7bfcf662fd4a8a8124e3df/src/lib.rs)

> It's about twice as fast as the system allocator on Linux systems, and six times as fast on Windows systems, when the pool is non-empty. For certain data types, gains can be even higher.
>
> — [github.com/bodil/refpool/blob/647f4c824c507f167d7bfcf662fd4a8a8124e…](https://github.com/bodil/refpool/blob/647f4c824c507f167d7bfcf662fd4a8a8124e3df/README.md)

> equivalent of [`Arc`][Arc] because adding thread safety to the pool turns
>
> — [github.com/bodil/refpool/blob/647f4c824c507f167d7bfcf662fd4a8a8124e…](https://github.com/bodil/refpool/blob/647f4c824c507f167d7bfcf662fd4a8a8124e3df/src/lib.rs)

</details>
