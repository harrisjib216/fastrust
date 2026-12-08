# fliplru (two-generation LRU cache with a sizing signal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Two-generation LRU: 2.2x faster puts and 1.2x faster gets than the lru crate, but a lower hit ratio at equal memory.

| | |
|---|---|
| **Beats** | The lru crate (lru 0.18, LruCache with its default hasher) |
| **Claimed result** | ns per operation at cap 100,000, fliplru vs lru 0.18: get (all hits) 7.1 vs 8.7, put 16.3 vs 36.5, Zipf read-through with integer keys 15.4 vs 16.7, with String keys 90.2 vs 102.1, loop of String keys 84.7 vs 106.4. That is 1.23x on gets, 2.24x on puts and 1.08x to 1.26x on read-through (ratios derived from page data). With an Fx hasher: get 5.3, put 6.0. Hit ratio at equal memory, Zipf 0.99: 78.7% vs 82.0%; Zipf 0.7: 41.0% vs 48.1%. |
| **Workload** | Single-threaded cache of 100,000 entries: 4 million gets that all hit, puts, read-through over a Zipf(0.99) trace of 1 million integer or String keys, and a loop over 1.5x the capacity. Median of 9 rounds, with every cache run in each round in a rotating order. A separate table compares hit ratio when each cache holds at most 200,000 entries. |
| **Metric** | ns per operation (and hit ratio) |
| **Hardware** | Apple M1 |
| **Toolchain** | Stable Rust, cargo run --release with opt-level 3, lto = "fat", codegen-units = 1; lru 0.18.5 (hashbrown 0.17.1) from the lockfile |
| **Measured** | 2026-10-07 |
| **Last commit** | 2026-10-07 |
| **Platforms** | All Rust targets; no_std; MSRV 1.85 |
| **Install** | cargo add fliplru |
| **Links** | [repository](https://github.com/ddalton/fliplru) · [documentation](https://docs.rs/fliplru) · [benchmark](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md) |

## Verdict

In the author's run fliplru was faster than lru 0.18 on every workload. Puts were 2.2x faster and gets 1.2x. Read-through on Zipf traffic was only 1.08x to 1.13x faster, inside the ±10% noise the author states. fliplru can hold up to twice its capacity, and at equal memory it kept fewer useful keys than lru (78.7% vs 82.0% hit ratio).

**Why tier A:** Public benchmark code in the repository, with release flags (opt-level 3, fat LTO, one codegen unit), a lockfile pinning lru 0.18.5 and the machine (Apple M1) stated. It is the author's own run.

## Use it when

- A single-threaded LRU cache whose puts or misses are on the hot path, where the 2.2x put gap over lru shows
- You want to know whether the cache is sized right: it counts generation flips and gives a verdict on the capacity

## Skip it when

- Memory is tight: it can hold up to twice its capacity, and at equal memory it kept fewer useful keys than lru
- You need exact LRU eviction order: a flip drops a whole generation at once
- Hit ratio matters more than per-operation cost: quick_cache's S3-FIFO had the best hit ratio in the same run
- Many threads share the cache: it needs a Mutex around it

## How it is fast

Instead of a linked recency list, fliplru keeps two hash maps, the current generation and the previous one. A hit in the current generation is one hash lookup with no list update. When the current map reaches the capacity it becomes the previous one and the old previous map is dropped whole, so there is no per-entry eviction work and no node allocation on insert. A key found in the previous generation is moved into the current one.

## What it costs

- Up to 2x capacity in memory
- Generational approximation of LRU, not strict LRU order
- get takes &mut self, because a hit in the previous generation moves the key
- Depends on hashbrown 0.17 and polonius-the-crab

## Problems with the evidence

- First-party numbers on one Apple M1 laptop. The author warns of about ±10% between runs, which covers the 1.08x and 1.13x read-through results
- In the speed table fliplru may hold up to 200,000 entries against lru's 100,000, which explains its higher hit ratios there (79% vs 76% on Zipf, 49% vs 0% on the loop)
- Small user base (about 1,000 downloads in the last 90 days); the benchmark lockfile still lists fliplru 0.2.0 for the path dependency while the crate is 0.3.0

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> A fast LRU cache for Rust with a built-in signal for sizing it.
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> From `bench/` (stable Rust: `cd bench && cargo run --release`), on an Apple M1, cap 100,000.
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | cache | get (all hits) | put | Zipf, integer keys | Zipf, String keys | loop, String keys |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | **fliplru** | 7.1 | **16.3** | 15.4 (79%) | 90.2 (78%) | 84.7 (49%) |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | **fliplru + Fx hasher** | **5.3** | **6.0** | **14.2** (79%) | 90.3 (78%) | 85.2 (49%) |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | lru 0.18 | 8.7 | 36.5 | 16.7 (76%) | 102.1 (76%) | 106.4 (0%) |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | cache | Zipf 0.99 | Zipf 0.7 | Zipf + scans | loop |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | fliplru | 78.7% | 41.0% | 20.3% | 0.0% |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | lru 0.18 | 82.0% | 48.1% | 20.3% | 0.0% |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> **A memory cost**: up to `2 * cap` entries can be held (both generations), so plan for `2 * cap`.
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> At equal memory fliplru keeps fewer useful keys than a classic LRU: a flip drops a whole generation at once, where an LRU drops one key at a time.
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> Expect about ±10% between runs on a laptop.
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> lto = "fat"
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/bench/Cargo.toml)

> name = "lru" version = "0.18.5"
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/bench/Cargo.lock)

</details>
