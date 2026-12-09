# path_no_alloc (stack-buffer path joining)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> with_paths! macro that joins paths in a 128-byte stack buffer instead of allocating a PathBuf, 2.4x to 3.7x faster than Path::join in its own Criterion runs.

| | |
|---|---|
| **Beats** | std::path::Path::join, which allocates a new PathBuf for every join |
| **Claimed result** | README: "2-3.5 times faster than calling Path.join()" on 131072 random paths, and "20-30%" when followed by a system call. Committed Criterion means, with_paths! vs Path.join: join at mean length 10, 17.820 vs 42.388 ns; at 100, 25.404 vs 94.585 ns; at 110, 30.194 vs 79.801 ns; join plus exists() at 10, 276.58 vs 320.41 ns; at 100, 359.12 vs 428.23 ns. That is 2.38x, 3.72x and 2.64x for join and 1.16x and 1.19x (13.7% and 16.1% less time) with exists() (derived from page data) |
| **Workload** | Joining two paths drawn from 131072 random strings over "abcdef/" with mean combined length 10 to 110 bytes, with and without a Path::exists() call on the result |
| **Metric** | time per join (ns, Criterion mean) |
| **Toolchain** | cargo bench with Criterion (rustc version not stated) |
| **Measured** | 2022-11 |
| **Last commit** | 2022-11-26 |
| **Platforms** | Any target with std::path |
| **Install** | cargo add path_no_alloc |
| **Links** | [repository](https://github.com/codeinred/path_no_alloc) · [documentation](https://docs.rs/path_no_alloc) · [benchmark](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/README.md) |

## Verdict

The committed Criterion data backs the 2-3.5x join claim (2.4x to 3.7x at mean combined lengths of 10 to 110 bytes), but not the 20-30% for joins followed by a filesystem call: the exists() results show 13.7% to 16.6% less time (1.16x to 1.20x). It is a 2022 single-release crate with no commits since.

**Why tier C:** First-party; the Criterion benchmark and its full HTML/JSON output are committed in the repository, but no CPU, OS or rustc version is given.

## Use it when

- Hot loops that join many short paths only to call a filesystem function on the result
- Latency-sensitive code that must avoid allocator calls

## Skip it when

- The joined path must outlive the block (it is only a borrow inside with_paths!)
- Filesystem calls dominate, where the measured saving is about 15%

## How it is fast

When the joined path fits in 128 bytes it is assembled in a stack buffer and borrowed as &Path for the block, so the heap allocation and free that Path::join performs for every call are skipped; longer paths fall back to allocation.

## What it costs

- Macro syntax and block-scoped borrowed paths instead of owned PathBuf values
- Paths over 128 bytes still allocate

## Problems with the evidence

- The README's 20-30% for join plus system call is higher than its own committed data (13.7% to 16.6% less time)
- Microbenchmark only, on paths made of the characters a-f and /
- No hardware or toolchain stated; single 2022 release

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> When tested on a set of 131072 random paths, using the `with_paths!` macro is 2-3.5 times faster than calling `Path.join()`
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/README.md)

> Even when it's necessary to do a system call (such as checking for the existence of a file), using `with_paths!` can still result in a performance improvement of 20-30%.
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/README.md)

> join/Path.join/10 Additional Statistics:
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/Path.join/10/report/index.html)

> join/Path.join/100 Additional Statistics:
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/Path.join/100/report/index.html)

> join/Path.join/110 Additional Statistics:
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/Path.join/110/report/index.html)

> Mean 17.797 ns 17.820 ns 17.843 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/with_paths!/10/report/index.html)

> Mean 42.362 ns 42.388 ns 42.415 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/Path.join/10/report/index.html)

> Mean 25.330 ns 25.404 ns 25.498 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/with_paths!/100/report/index.html)

> Mean 94.479 ns 94.585 ns 94.704 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/Path.join/100/report/index.html)

> Mean 30.156 ns 30.194 ns 30.234 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/with_paths!/110/report/index.html)

> Mean 79.628 ns 79.801 ns 80.018 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/join/Path.join/110/report/index.html)

> Mean 275.30 ns 276.58 ns 277.99 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/exists/with_paths!/10/report/index.html)

> Mean 319.33 ns 320.41 ns 321.63 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/exists/Path.join/10/report/index.html)

> Mean 357.79 ns 359.12 ns 360.57 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/exists/with_paths!/100/report/index.html)

> Mean 426.37 ns 428.23 ns 430.53 ns
>
> — [github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7ca…](https://github.com/codeinred/path_no_alloc/blob/1b1a3841bcb6d52e165f19cc7cab4c967de99c3c/docs/benchmarks/exists/Path.join/100/report/index.html)

</details>
