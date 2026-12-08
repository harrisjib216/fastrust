# schnellru (LRU map on one hash table)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🟡 stale

> LRU map built into one hashbrown table; 1.06x-1.43x faster than the lru crate in a third-party run, short of the README's 'up to 2x'.

| | |
|---|---|
| **Beats** | The lru crate (lru 0.18, LruCache with its default hasher) |
| **Claimed result** | Up to twice as fast as lru, per the README, with no figures. Third-party run, ns per operation at cap 100,000, schnellru 0.2 vs lru 0.18: get (all hits) 7.3 vs 8.7, put 25.5 vs 36.5, Zipf read-through with integer keys 14.8 vs 16.7, with String keys 82.2 vs 102.1, loop of String keys 100.8 vs 106.4. That is 1.06x to 1.43x faster, 1.43x on puts (ratios derived from page data). |
| **Workload** | Cache of 100,000 entries: 4 million gets that all hit, puts, read-through over a Zipf(0.99) trace of 1 million integer or String keys, and a loop over 1.5x the capacity that makes every LRU request miss. Median of 9 rounds, with every cache run in each round in a rotating order. |
| **Metric** | ns per operation (and hit ratio) |
| **Hardware** | Apple M1 |
| **Toolchain** | Stable Rust, cargo run --release with opt-level 3, lto = "fat", codegen-units = 1; schnellru 0.2.4, lru 0.18.5 (hashbrown 0.17.1) from the lockfile |
| **Measured** | 2026-10-07 |
| **Last commit** | 2025-01-03 |
| **Platforms** | All Rust targets; no_std; MSRV 1.71.1 |
| **Install** | cargo add schnellru |
| **Links** | [repository](https://github.com/koute/schnellru) · [documentation](https://docs.rs/schnellru) · [benchmark](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md) |

## Verdict

schnellru's README says it is up to twice as fast as the lru crate but publishes no numbers. In a third-party run of five workloads it beat lru 0.18 on all of them, by 1.06x to 1.43x. The biggest gap was on puts, and the two kept identical hit ratios, since both evict by plain LRU.

**Why tier A:** Third-party run (the author of fliplru, a competing LRU crate) with public benchmark code, a lockfile pinning schnellru 0.2.4 and lru 0.18.5, release flags (opt-level 3, fat LTO, one codegen unit) and the machine (Apple M1) stated.

## Use it when

- A single-threaded LRU cache whose puts or misses are on the hot path, where the 1.4x put gap over lru shows
- You want to limit an LRU map by memory use or a custom limiter rather than only by entry count

## Skip it when

- Hit ratio matters more than per-operation cost: schnellru and lru had identical hit ratios, and quick_cache's S3-FIFO kept more useful keys at equal memory in the same run
- Many threads share the cache: it needs a Mutex around it, while sharded caches such as quick_cache scale
- Your access pattern cycles through more keys than the capacity: like any LRU it missed every request in the loop test

## How it is fast

Every entry lives in a single hashbrown RawTable together with its key, value and the previous and next links of the recency list, stored as u32 bucket indices. There is no separately allocated node per entry, so an insert is one table write, not a node allocation plus a map insert as in the lru crate. That is why the gap is widest on puts. Lookups go through the same table, and promoting an entry only rewrites a few indices.

## What it costs

- Pins hashbrown =0.13.2 for its raw-table API, so most projects end up compiling a second, older hashbrown
- Uses unsafe code over hashbrown's raw table (the README says it is fuzzed and miri-clean)
- Not Sync for concurrent writers; methods take &mut self

## Problems with the evidence

- schnellru publishes no numbers for its 'up to twice as fast' claim. Its repository has a Criterion benchmark against lru (inserting a million keys into a half-million cap) but no published results
- The only numbers come from the author of fliplru, a competing LRU crate, on one Apple M1 laptop. The author warns of about ±10% between runs, which covers the 1.06x loop result and the 1.13x integer-Zipf result
- The two crates hashed with different defaults (ahash in schnellru, hashbrown's default in lru), so part of the gap is the hasher, not the data structure
- Shopify's archived rust-cache-benchmarks also compares schnellru and lru, but it publishes results only as an image, with both crates behind one mutex on 8 threads

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Blazingly fast. Up to twice as fast as the [`lru`](https://github.com/jeromefroe/lru-rs) crate, and with less memory overhead.
>
> — [github.com/koute/schnellru/blob/492caf9250e7e3f6aae3d1a44e55644f0d2…](https://github.com/koute/schnellru/blob/492caf9250e7e3f6aae3d1a44e55644f0d286ed0/README.md)

> From `bench/` (stable Rust: `cd bench && cargo run --release`), on an Apple M1, cap 100,000.
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | cache | get (all hits) | put | Zipf, integer keys | Zipf, String keys | loop, String keys |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | lru 0.18 | 8.7 | 36.5 | 16.7 (76%) | 102.1 (76%) | 106.4 (0%) |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | schnellru 0.2 | 7.3 | 25.5 | 14.8 (76%) | 82.2 (76%) | 100.8 (0%) |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | lru 0.18 | 82.0% | 48.1% | 20.3% | 0.0% |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> | schnellru 0.2 | 82.0% | 48.1% | 20.3% | 0.0% |
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> Expect about ±10% between runs on a laptop.
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/README.md)

> lto = "fat"
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/bench/Cargo.toml)

> name = "schnellru" version = "0.2.4"
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/bench/Cargo.lock)

> name = "lru" version = "0.18.5"
>
> — [github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb1…](https://github.com/ddalton/fliplru/blob/c66d386eb259b8cbff9a65e6d6838f17cb17855e/bench/Cargo.lock)

> hashbrown = { version = "= 0.13.2", features = ["raw", "inline-more"], default-features = false }
>
> — [github.com/koute/schnellru/blob/492caf9250e7e3f6aae3d1a44e55644f0d2…](https://github.com/koute/schnellru/blob/492caf9250e7e3f6aae3d1a44e55644f0d286ed0/Cargo.toml)

</details>
