# index-map (map with generated usize keys)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Slab-style map that hands out usize keys; its 1.3-3.7x lead over HashMap is a slab against a hash table, and slab itself was not compared.

| | |
|---|---|
| **Beats** | std HashMap with FxHash (hashbrown's benchmark suite) |
| **Claimed result** | insert 38,395 vs 52,829 ns/iter (1.38x); grow_insert 11,970 vs 44,681 (3.73x); lookup 1,479 vs 4,202 (2.84x) |
| **Workload** | hashbrown's benchmark operations on 1000 entries: insert, grow_insert, insert_erase, lookup, lookup_fail, iteration, clone |
| **Metric** | ns per iteration (Criterion) |
| **Last commit** | 2021-02-12 |
| **Platforms** | Any Rust target |
| **Install** | cargo add index-map |
| **Links** | [repository](https://github.com/lutetium-vanadium/index-map) · [documentation](https://docs.rs/index-map) · [benchmark](https://github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7111712f8cff6ee7cd/README.md) |

## Verdict

The table has IndexMap 1.33-3.73x faster than HashMap, but IndexMap is a slab: insert returns the next free index and lookups are Vec indexing, while the HashMap side hashes caller-chosen keys. The fair baseline is slab or a Vec<Option<T>>, which do the same job and were not measured. The crate is a single 0.1.0 release from February 2021.

**Why tier C:** First-party Criterion table adapted from hashbrown's benches; no hardware or toolchain.

## Use it when

- Never in preference to slab, which does the same and is maintained

## Skip it when

- You choose your own keys: you need a real map
- You want a maintained slab: use slab

## How it is fast

Stores values in a Vec with a free list and uses the index as the key, so there is no hashing or probing.

## What it costs

- Keys are generated, not chosen

## Problems with the evidence

- Compared with a hash map, not with slab
- Single 2021 release

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Due to its simplicity nature, it performs slightly better than `HashMap`.
>
> — [github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7…](https://github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7111712f8cff6ee7cd/README.md)

> | insert       | 38,395             | 52,829            | -14,434        | -27.32% | 1.38x   | | grow_insert  | 11,970             | 44,681            | -32,711        | -73.21% | 3.73x   |
>
> — [github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7…](https://github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7111712f8cff6ee7cd/README.md)

> | lookup       | 1,479              | 4,202             | -2,723         | -64.80% | 2.84x   |
>
> — [github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7…](https://github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7111712f8cff6ee7cd/README.md)

> let mut m = HashMap::with_capacity_and_hasher(SIZE, FxBuildHasher::default());
>
> — [github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7…](https://github.com/lutetium-vanadium/index-map/blob/12c86472150d0af48821dc7111712f8cff6ee7cd/benches/bench.rs)

</details>
