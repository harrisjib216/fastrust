# ring-alloc (ring-buffer allocator for short-lived allocations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Ring-of-chunks allocator for short-lived objects: 4.65x faster than Global on small allocations, but up to 31x slower when a Vec grows by reserve_exact(1).

| | |
|---|---|
| **Beats** | The Global (system) allocator through allocator-api2, and bumpalo::Bump |
| **Claimed result** | Global vs RingAlloc: alloc 23.99 ns vs 5.15 ns (4.65x faster); alloc 4 bytes x 65535 2.79 ms vs 209.38 us (13.31x faster); push x 10 97.75 ns vs 32.31 ns (3.03x faster); push x 2134 5.05 us vs 5.23 us (1.04x slower); reserve_exact(1) x 17453 432.89 us vs 13.44 ms (31.04x slower); bumpalo::Bump alloc 7.39 ns |
| **Workload** | Single small allocations, a 65535 x 4-byte warm-up, and Vec push / reserve_exact(1) growth to 10, 146, 2134 and 17453 elements |
| **Metric** | time per operation (criterion) |
| **Last commit** | 2023-12-17 |
| **Platforms** | Any Rust target with std; stable Rust through allocator-api2, nightly allocator_api behind a feature |
| **Install** | cargo add ring-alloc |
| **Links** | [repository](https://github.com/zakarumych/ring-alloc) · [documentation](https://docs.rs/ring-alloc) · [benchmark](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md) |

## Verdict

Small allocations are much faster than Global (5.15 ns vs 23.99 ns per alloc, 4.65x; 13.31x on a 65535-allocation warm-up) and RingAlloc beats bumpalo in most rows. But the same table shows growing a Vec one element at a time with reserve_exact(1) is 4.16x slower than Global at 2134 elements and 31.04x slower at 17453, because grow is not optimized, and large pushes are a wash.

**Why tier C:** First-party criterion-table output with the bench code in the repository, but no hardware, OS, toolchain or date.

## Use it when

- Many short-lived small allocations freed soon after (per-frame or per-request scratch data)
- You want arena-like speed without arena lifetimes

## Skip it when

- Vectors grow incrementally to thousands of elements (grow is not optimized)
- Any allocation may live long: one leaked or long-lived block stops the ring from reusing chunks

## How it is fast

Allocates by bumping a pointer in the front chunk of a ring; chunks are recycled when all their blocks have been freed, so steady-state allocation touches neither the system allocator nor a free list.

## What it costs

- Memory is reclaimed only when whole chunks become free
- Needs allocator-api2 or nightly allocator_api collections

## Problems with the evidence

- No hardware, OS or toolchain stated
- Numbers from 2023; the crate has not changed since December 2023
- Large allocations are passed to the underlying allocator, so large pushes show no gain

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | **`alloc 4 bytes x 65535`** | `2.79 ms` (✅ **1.00x**) | `209.38 us` (🚀 **13.31x faster**)
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

> | **`alloc`** | `23.99 ns` (✅ **1.00x**) | `5.15 ns` (🚀 **4.65x faster**)   | `11.18 ns` (🚀 **2.15x faster**)     | `7.39 ns` (🚀 **3.25x faster**)
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

> | **`push x 10`**                | `97.75 ns` (✅ **1.00x**)  | `32.31 ns` (🚀 **3.03x faster**)
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

> | **`push x 2134`**              | `5.05 us` (✅ **1.00x**)   | `5.23 us` (✅ **1.04x slower**)
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

> | **`reserve_exact(1) x 2134`**  | `50.44 us` (✅ **1.00x**)  | `209.66 us` (❌ *4.16x slower*)
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

> | **`reserve_exact(1) x 17453`** | `432.89 us` (✅ **1.00x**) | `13.44 ms` (❌ *31.04x slower*)
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

> `Global` allocator shows better results on `reserve_exact(1)` tests because it provides optimized `Allocator::grow`, not yet implemented in `RingAlloc`.
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

> `RingAlloc` is faster than `bumpalo` in most cases.
>
> — [github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70…](https://github.com/zakarumych/ring-alloc/blob/6d43eec2fb385f01a5a719c796c70693f466f487/README.md)

</details>
