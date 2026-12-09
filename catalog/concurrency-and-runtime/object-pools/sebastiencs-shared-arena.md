# shared_arena (thread-safe memory pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Bitmap-paged free-list pool whose allocations are 6-8x faster than glibc Box::new in an allocation-only microbenchmark from 2020.

| | |
|---|---|
| **Beats** | Box::new through the system allocator (glibc malloc on Clear Linux) |
| **Claimed result** | Single 40-byte allocation: SharedArena 12.423 ns, Arena 9.4895 ns, Pool 8.9305 ns vs Box (System Allocator) 72.995 ns; "6 to 8 times faster than the system allocator" |
| **Workload** | Allocate one small struct (Option<usize>, &str, usize) per iteration; drops happen outside the timed region |
| **Metric** | time per allocation (criterion median) |
| **Hardware** | Intel Core i7-10750H laptop |
| **OS** | Clear Linux OS 33840 |
| **Measured** | 2020-10 |
| **Last commit** | 2020-10-21 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add shared_arena |
| **Links** | [repository](https://github.com/sebastiencs/shared-arena) · [documentation](https://docs.rs/shared_arena) · [benchmark](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/README.md) |

## Verdict

The README's single-allocation criterion run shows SharedArena at 12.4 ns, Arena at 9.5 ns and Pool at 8.9 ns against 73.0 ns for Box::new on an i7-10750H under Clear Linux, the claimed 6 to 8 times. Every case uses iter_with_large_drop, so the frees happen outside the timer and only allocation is measured. The baseline is glibc malloc, the slowest common choice; mimalloc or jemalloc, a one-line swap, were not tried. The numbers are from October 2020 and the crate has not been touched since.

**Why tier C:** First-party criterion benchmark in the repository with CPU and OS stated; no toolchain.

## Use it when

- Many same-typed objects allocated and freed across threads, where the global allocator shows in profiles

## Skip it when

- You can switch the global allocator to mimalloc or jemalloc, which was not benchmarked
- You want a maintained crate

## How it is fast

Pages of 63 slots with a 64-bit occupancy bitfield, so finding a free slot is one trailing-zero count, and no size-class lookup or allocator lock.

## What it costs

- One pool per type; memory held in pages until the arena shrinks
- Custom smart-pointer types (ArenaBox, ArenaArc) instead of Box/Arc

## Problems with the evidence

- Frees excluded from timing for every case
- Only glibc malloc as baseline
- Unmaintained since 2020

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> On my laptop, with Intel i7-10750H, running Clear Linux OS 33840, an allocation with `shared_arena` is 6 to 8 times faster than the system allocator:
>
> — [github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689ae…](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/README.md)

> SingleAlloc/SharedArena              time:   [12.153 ns 12.423 ns 12.724 ns]
>
> — [github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689ae…](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/README.md)

> SingleAlloc/Arena                    time:   [9.2267 ns 9.4895 ns 9.7559 ns]
>
> — [github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689ae…](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/README.md)

> SingleAlloc/Pool                     time:   [8.8624 ns 8.9305 ns 9.0033 ns]
>
> — [github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689ae…](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/README.md)

> SingleAlloc/Box (System Allocator)   time:   [71.042 ns 72.995 ns 74.442 ns]
>
> — [github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689ae…](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/README.md)

> b.iter_with_large_drop(|| Box::new(black_box(MyStruct::default())))
>
> — [github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689ae…](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/benches/mempool.rs)

> b.iter_with_large_drop(|| shared_arena.alloc(black_box(MyStruct::default())))
>
> — [github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689ae…](https://github.com/sebastiencs/shared-arena/blob/84ad0095f4bd5e3981861689aeadd6ab81c1ef53/benches/mempool.rs)

</details>
