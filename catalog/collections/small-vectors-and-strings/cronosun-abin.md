# abin (stack/static/Arc binaries and strings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Binary/string type that picks stack, static, Rc or Arc storage automatically; 1.8x faster than always-String code but only 1.19x over a hand-tuned Arc<str> mix.

| | |
|---|---|
| **Beats** | String and Arc<str> from std (also a hand-optimized Arc<str>/&'static str mix and the bytes crate) |
| **Claimed result** | abin SStr 67.157 ms vs StdLibStringOnly 121.24 ms (1.8x, derived from page data), StdLibArcStrOnly 118.90 ms, StdLibOptimized 79.765 ms (1.19x, derived from page data), bytes 91.279 ms; bytes allocated 388755346 vs 848171274 (String only) |
| **Workload** | Synthetic two-thread mix of creating, slicing, cloning, concatenating and keeping a rolling set of strings, small strings over-represented |
| **Metric** | time per run (criterion) and bytes allocated (counting allocator) |
| **Measured** | 2020-10 |
| **Last commit** | 2020-10-08 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add abin |
| **Links** | [repository](https://github.com/cronosun/abin) · [documentation](https://docs.rs/abin) · [benchmark](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md) |

## Verdict

On the crate's own synthetic workload, abin's SStr finishes in 67.2 ms, while always using String takes 121.2 ms and always using Arc<str> 118.9 ms, and it allocates 389 MB against 848 MB and 1.2 GB. Against the fair baselines the gap is small: 79.8 ms for the hand-optimized std mix of Arc<str> and &'static str, 91.3 ms for bytes. The README says these 'perform about the same'. No hardware is given, and the crate was published and abandoned in October 2020.

**Why tier C:** First-party criterion and allocation-counting benchmark crate in the repository; no hardware or toolchain.

## Use it when

- Protocol or serde code that clones and slices many byte strings

## Skip it when

- You want a maintained crate: bytes, smol_str, arcstr or hipstr cover the same ground

## How it is fast

Small values live inline on the stack, &'static data is never copied, and larger values are shared reference-counted buffers that can be sliced without copying, cutting allocations from 21,754 (String) to 3,154.

## What it costs

- Custom string/binary types in APIs
- Unmaintained

## Problems with the evidence

- Synthetic benchmark designed by the author
- Gains over hand-optimized std types are about 19%
- Abandoned since 2020

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> As you can see, `abin`, `StdLibOptimized` and `BytesBenchStr` perform about the same (`abin` is slightly better and has fewer outliers); but are almost twice as fast as `StdLibStringOnly` and `StdLibArcStrOnly`.
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

> **Results for `abin` (using `SStr`)** ``` time:   [65.503 ms 67.157 ms 68.869 ms]
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

> **Results for `StdLibOptimized`** ``` time:   [78.972 ms 79.765 ms 80.556 ms]
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

> **Results for `BytesBenchStr`** ``` time:   [89.518 ms 91.279 ms 93.124 ms]
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

> **Results for `StdLibStringOnly`** ``` time:   [118.53 ms 121.24 ms 124.15 ms]
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

> **Results for `StdLibArcStrOnly`** ``` time:   [118.36 ms 118.90 ms 119.56 ms]
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

> { allocations: 3154, deallocations: 3154, reallocations: 12, bytes_allocated: 388755346,
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

> { allocations: 21754, deallocations: 21754, reallocations: 1212, bytes_allocated: 848171274,
>
> — [github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee…](https://github.com/cronosun/abin/blob/ec10d5918d42d6a9221d9ec97d5021bd5b7ee1c7/README.md)

</details>
