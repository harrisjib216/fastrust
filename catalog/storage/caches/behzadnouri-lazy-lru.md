# lazy-lru (LRU cache with lazy eviction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> LRU cache that lets itself grow to 2x capacity and evicts in batches: about 1.3x faster gets and 1.6x faster puts than the lru crate in its own benchmark.

| | |
|---|---|
| **Beats** | The lru crate 0.12.5 (LruCache, hash map plus doubly linked list) |
| **Claimed result** | get: 16,514 vs 21,434 ns/iter for the lru crate; put: 33,117 vs 52,277 ns/iter (about 1.3x and 1.6x, ratios derived from page data). The lazy cache may grow to 2 times its capacity before it evicts. |
| **Workload** | Each iteration does 1,024 random get or put calls with usize keys drawn from 2^20 keys, on a cache of capacity 2^17 that was first filled with 5x capacity random puts; unit values. |
| **Metric** | time per iteration of 1,024 operations (ns/iter, libtest #[bench]) |
| **Toolchain** | nightly libtest #[bench]; version not stated |
| **Measured** | 2024-03 |
| **Last commit** | 2025-01-06 |
| **Platforms** | Any Rust target; no_std with alloc (hashbrown) |
| **Install** | cargo add lazy-lru |
| **Links** | [repository](https://github.com/behzadnouri/lazy-lru) · [documentation](https://docs.rs/lazy-lru) · [benchmark](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/README.md) |

## Verdict

The README's numbers show get about 1.3x and put about 1.6x faster than the lru crate, but the two caches are not the same size: lazy-lru keeps up to twice its capacity before evicting, then drains and rebuilds the whole map in one pass. The benchmark reports mean time only, so the cost of those periodic rebuilds on tail latency and the different hit ratio are not shown.

**Why tier C:** First-party numbers from public #[bench] code in the repository; no CPU, rustc version or date given beyond the commit.

## Use it when

- A cache can afford to hold up to twice its nominal capacity
- Lookups are shared across threads behind an RwLock: get takes &self, so readers can hold a shared lock instead of the exclusive lock lru's get needs

## Skip it when

- Memory is bounded tightly by capacity: the cache holds between capacity and 2x capacity entries
- Latency-sensitive paths cannot tolerate an occasional O(n) pause: every capacity inserts, one insert drains and rebuilds the whole map
- You need strict LRU order or a hit-ratio-tuned policy: quick_cache and moka's TinyLFU/S3-FIFO policies target hit ratio, which this benchmark does not measure

## How it is fast

Instead of moving an entry to the front of a linked list on every access, each entry stores an access ordinal that a get bumps with a relaxed atomic fetch_max, so lookups take &self and touch no list pointers. Eviction is deferred: when the map reaches twice the capacity, it is drained, select_nth_unstable keeps the most recent capacity entries, and the map is rebuilt, which amortizes to O(1) per insert.

## What it costs

- Up to 2x the memory of a strict LRU with the same capacity
- Periodic whole-map rebuilds instead of constant per-operation work
- Approximate LRU: concurrent gets on the same key race on the ordinal, resolved with fetch_max

## Problems with the evidence

- The two caches are compared at the same nominal capacity, but lazy-lru may hold twice as many entries, so the get benchmark also runs at a different hit ratio
- Mean time only, with large variance on the lru put case (+/- 25,473 ns); no tail-latency figures for the rebuild pauses
- No hardware, rustc version or flags stated; measured against lru 0.12.5 (both caches on hashbrown 0.15's default hasher), and lru is now at 0.19

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> The cache is allowed to grow up to 2 times the specified capacity with no evictions, at which point, the excess entries are evicted based on LRU policy in linear time resulting in an _amortized_ `O(1)` performance.
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/README.md)

> test bench_get_eager ... bench:      21,434 ns/iter (+/- 3,565)
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/README.md)

> test bench_get_lazy  ... bench:      16,514 ns/iter (+/- 385)
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/README.md)

> test bench_put_eager ... bench:      52,277 ns/iter (+/- 25,473)
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/README.md)

> test bench_put_lazy  ... bench:      33,117 ns/iter (+/- 5,057)
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/README.md)

> With lazy eviction, the ordinal values can be updated using atomic operations, allowing shared lock for lookups.
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/README.md)

> const REPS: usize = 1 << 10;
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/benches/benches.rs)

> const NUM_KEYS: usize = 1 << 20;
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/benches/benches.rs)

> const CAPACITY: usize = 1 << 17;
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/benches/benches.rs)

> impl_get_bench!(run_get_bench_eager, lru::LruCache<usize, ()>);
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/benches/benches.rs)

> lru = "0.12.5"
>
> — [github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91de…](https://github.com/behzadnouri/lazy-lru/blob/28235fb29667c93c00fa92d14e91deea7ca75f4b/Cargo.toml)

</details>
