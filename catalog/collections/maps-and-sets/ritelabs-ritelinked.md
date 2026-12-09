# ritelinked (LinkedHashMap fork of hashlink)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> hashlink fork for ordered/LRU maps: one microbenchmark puts it 5% ahead of hashlink 0.7 and 2.2x ahead of linked-hash-map.

| | |
|---|---|
| **Beats** | hashlink 0.7 (the crate it forks) and linked-hash-map 0.5 |
| **Claimed result** | Insert + pop_front per iteration: 141.06 ns vs 147.87 ns for hashlink and 309.86 ns for linked-hash-map (criterion mean). |
| **Workload** | Criterion loop inserting an incrementing u64 key with a 32-byte value into a LinkedHashMap preallocated for 2^22 entries with std's RandomState, popping the front entry once the map is full. |
| **Metric** | time per iteration |
| **Measured** | 2022-01 |
| **Last commit** | 2025-03-21 |
| **Platforms** | std and no_std |
| **Install** | cargo add ritelinked |
| **Links** | [repository](https://github.com/ritelabs/ritelinked) · [documentation](https://docs.rs/ritelinked) · [benchmark](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/README.md) |

## Verdict

The README's one criterion benchmark, an LRU-style insert plus pop_front on a preallocated map, puts ritelinked at 141.06 ns against 147.87 ns for hashlink, about 5%, and 309.86 ns for linked-hash-map. The gap over linked-hash-map is hashlink's too, the 5% is one microbenchmark with no hardware stated, and it pins hashlink 0.7 and hashbrown 0.11, both long superseded.

**Why tier C:** First-party criterion output with the benchmark code in the repository; no hardware, compiler or date.

## Use it when

- You need an insertion-ordered map or LRU cache and want griddle's incremental resizing to avoid latency spikes on growth

## Skip it when

- Raw speed is the reason: current hashlink delivers the same design, is maintained, and the 5% was measured against its 0.7 release

## How it is fast

Like hashlink, it keeps a doubly linked list of entries whose nodes are indexed by a hashbrown raw table, instead of linked-hash-map's separately boxed nodes and std HashMap. By default it uses griddle, an incrementally resizing hashbrown variant, to spread the cost of growth.

## What it costs

- Depends on hashbrown 0.11 and griddle 0.5, older than what current hashlink and std use

## Problems with the evidence

- One microbenchmark, against hashlink 0.7 and linked-hash-map 0.5; hashlink has had many releases since
- The benchmark preallocates 2^22 slots, so griddle's incremental resizing, the README's selling point, is never exercised
- No hardware or compiler stated; last code change is a 2025 dependency bump, and the crate's last release was in 2021

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> ritelinked              time:   [140.15 ns 141.06 ns 142.15 ns]
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/README.md)

> hashlink                time:   [147.01 ns 147.87 ns 148.75 ns]
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/README.md)

> linked-hash-map         time:   [301.44 ns 309.86 ns 319.40 ns]
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/README.md)

> Especially, it uses `griddle` by default, if you have a lot of data, it can effectively help you reduce the possible tail delay.
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/README.md)

> const CAP: usize = 1 << 22;
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/benches/lru.rs)

> let mut map = LinkedHashMap::with_capacity_and_hasher(CAP, hash_map::RandomState::new());
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/benches/lru.rs)

> hashlink = "0.7"
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/Cargo.toml)

> linked-hash-map = "0.5"
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/Cargo.toml)

> hashbrown = { version = "0.11", default-features = false }
>
> — [github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f…](https://github.com/ritelabs/ritelinked/blob/ba7f676bda4d1927f5afe1b08ddbb4f9aacb9bca/Cargo.toml)

</details>
