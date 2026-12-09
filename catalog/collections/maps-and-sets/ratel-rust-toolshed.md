# toolshed (arena Set and BloomSet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Arena allocator with Copy-only Set/Map and a BloomSet that read a five-word set 6.1x faster than std HashSet, but whose plain Set lost to FxHashSet.

| | |
|---|---|
| **Beats** | std::collections::HashSet<&str> with the default SipHash hasher, and FxHashSet |
| **Claimed result** | Five-word set, looking up each word of a fixed list of Rust identifiers: Set 440 ns, BloomSet 181 ns, std HashSet 1,105 ns, FxHashSet 312 ns. Building the set: Set 37 ns, BloomSet 49 ns, HashSet 152 ns, FxHashSet 86 ns. BloomSet reads 6.1x faster than HashSet and 1.7x faster than FxHashSet; Set reads 2.5x faster than HashSet but 1.4x slower than FxHashSet (derived from page data). |
| **Workload** | Insert five strings, then call contains for each word of a fixed list of Rust keywords and identifiers (mostly absent); creation benchmark inserts the five strings into a fresh set |
| **Metric** | time per batch (ns/iter) |
| **Toolchain** | nightly cargo bench (version not stated) |
| **Measured** | 2017-11 |
| **Last commit** | 2019-06-12 |
| **Platforms** | Any Rust target |
| **Install** | cargo add toolshed |
| **Links** | [repository](https://github.com/ratel-rust/toolshed) · [documentation](https://docs.rs/toolshed) · [benchmark](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/README.md) |

## Verdict

In the author's self-described 'very biased' benchmark on a five-word set, the arena Set read 2.5x faster than std HashSet but 1.4x slower than a plain FxHashSet, and only BloomSet beat FxHashSet (1.7x). Much of the gain over HashSet is the hasher (the arena map hashes with FxHasher), and set creation reuses a cleared arena, so it skips the allocation HashSet pays for.

**Why tier C:** First-party libtest benchmark with public code; no hardware or rustc version, and a single tiny data set.

## Use it when

- Parser or compiler code that builds many short-lived small sets and maps of Copy data in an arena (it was written for the Ratel JavaScript parser)
- Lookups are mostly for absent short string keys, where the BloomSet filter pays off

## Skip it when

- You just need a faster general-purpose set: FxHashSet or hashbrown beat the plain Set here
- Your values are not Copy or must outlive an arena

## How it is fast

Set and Map are binary trees of nodes allocated in a paginated arena and ordered by FxHash values, so inserting is a bump allocation and lookups avoid SipHash; BloomSet keeps a 64-bit filter built from a key's length and first bytes and rejects most absent keys with one AND.

## What it costs

- Only Copy types; nothing is freed until the arena is dropped or cleared (clear is unsafe)
- Tree lookups are O(log n), so large sets favour a hash table

## Problems with the evidence

- The README calls the benchmark 'very biased': five set members and one fixed query list
- The comparison with std HashSet mixes the data structure with the hasher; the arena map itself uses FxHasher
- set_create clears and reuses the same arena, so it measures no fresh allocation, while HashSet::new allocates every iteration
- 2017 numbers against the pre-hashbrown std HashSet

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Here is a very biased benchmark of the different sets:
>
> — [github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d8544896…](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/README.md)

> test bloom_set_create  ... bench:          49 ns/iter (+/- 0) test bloom_set_read    ... bench:         181 ns/iter (+/- 10) test fxhash_set_create ... bench:          86 ns/iter (+/- 1) test fxhash_set_read   ... bench:         312 ns/iter (+/- 4) test hash_set_create   ... bench:         152 ns/iter (+/- 94) test hash_set_read     ... bench:       1,105 ns/iter (+/- 1) test set_create        ...…
>
> — [github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d8544896…](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/README.md)

> * `hash_set` is the default stdlib `HashSet`.
>
> — [github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d8544896…](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/README.md)

> very simple but very fast bloom filter
>
> — [github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d8544896…](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/README.md)

> static SET_WORDS: &[&str] = &["alloc_bytes", "alloc", "Cell", "String", "yetAnother"];
>
> — [github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d8544896…](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/benches/bloomset.rs)

> unsafe { a.clear() };
>
> — [github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d8544896…](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/benches/bloomset.rs)

> use rustc_hash::FxHasher;
>
> — [github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d8544896…](https://github.com/ratel-rust/toolshed/blob/8cff0c97ab34a70f1d45f39d854489637a0215c5/src/map.rs)

</details>
