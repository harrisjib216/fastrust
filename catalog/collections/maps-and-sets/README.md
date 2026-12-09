# Maps and sets

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** std HashMap, HashSet and BTreeMap.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hashify (compile-time perfect-hash maps and sets)**](stalwartlabs-hashify.md) | Proc macros that turn string-keyed tables into compile-time perfect-hash lookups, 4.1x to 12.6x faster than phf in its author's benchmark on an M5 Max. | A | ✅ Holds up |
| [**fixed-map (enum-keyed Map and Set)**](udoprog-fixed-map.md) | Map and Set keyed by a #[derive(Key)] enum, stored as one slot per variant; lookups ran as fast as an array and 14x faster than hashbrown. | C | ✅ Holds up |
| [**prefix-trie (IP prefix map and set)**](tiborschneider-prefix-trie.md) | TreeBitMap-style IP prefix map with set operations; 1.14x to 1.36x faster longest-prefix match than ip_network_table's TreeBitMap, slower than HashMap on IPv6 updates. | C | ✅ Holds up |
| [**PtrHash (minimal perfect hash function)**](ragnargrootkoerkamp-ptrhash.md) | Minimal perfect hash function built for query throughput: at least 2.1x faster to query than PTHash and other MPHFs on 300 M keys, and near one memory access per lookup. | C | ✅ Holds up |
| [**range-set-blaze (integer sets stored as disjoint ranges)**](carlkcarlk-range-set-blaze.md) | Integer sets stored as sorted disjoint ranges in a BTreeMap: 18 to 34 times faster than HashSet or BTreeSet on clumpy data, about 2x slower on uniform random integers, by its author's benchmarks. | C | ✅ Holds up |
| [**std BTreeMap and BTreeSet from_iter by sort and bulk build (Rust 1.57)**](std-collections-btreemap-bulk-build.md) | Since Rust 1.57, collecting into a BTreeMap or BTreeSet sorts the items and builds the tree in bulk: 3.3x faster for 10,000 sorted keys, 1.3x for random. | C | ✅ Holds up |
| [**std HashMap and HashSet (hashbrown SwissTable, Rust 1.36)**](std-collections-hashmap.md) | Since Rust 1.36, std's HashMap is the hashbrown SwissTable, about 2x faster on lookups than the old Robin Hood table with the same hasher. | C | ✅ Holds up |
| [**trie-hard (read-optimized trie for small key sets)**](cloudflare-trie-hard.md) | Bulk-loaded trie that beat HashMap 1.65x on Pingora's header-stripping lookups, where most keys miss; HashMap wins below about a 50% miss rate. | C | ✅ Holds up |
| [**cedarwood (updatable double-array trie)**](mno2-cedarwood.md) | Rust port of the C++ cedar double-array trie that stays mutable; 5.7x fst's lookup rate, but no faster than std HashMap for exact matches. | A | 🟡 Holds up in part |
| [**hashbrown crate (SwissTable with foldhash as default hasher)**](rust-lang-hashbrown.md) | The SwissTable crate behind std's HashMap; on today's toolchains its speed edge over std is only its foldhash default hasher. | A | 🟡 Holds up in part |
| [**indexset (two-level order-statistic B-tree)**](brurucy-indexset.md) | Ordered set and map built from fixed-capacity Vec leaves; faster scans and rank lookups than std's BTreeMap, slower point lookups and removals. | A | 🟡 Holds up in part |
| [**zipora**](infinilabs-zipora.md) | Search-engine data-structure toolkit (hash maps, tries, succinct structures, codecs) with a 1.4x faster u64 HashMap than std; faster or tied in 61% of its comparisons. | A | 🟡 Holds up in part |
| [**artmap (concurrent adaptive radix tree)**](surrealdb-artmap.md) | Concurrent ordered map on an adaptive radix tree from SurrealDB; 2.5x BTreeMap's point reads and 33x a locked BTreeMap under 8 writers, but 3x slower range scans. | C | 🟡 Holds up in part |
| [**frozen-collections (read-only maps and sets tuned to their keys)**](geeknoid-frozen-collections.md) | Build-once sets and maps that pick a lookup strategy from their keys; 1.9x to 10x faster than std's SipHash HashSet, but much of that is the hasher, and runtime string sets lose to a foldhash HashSet. | C | 🟡 Holds up in part |
| [**griddle (HashMap with incremental resizing)**](jonhoo-griddle.md) | hashbrown-based HashMap that moves entries to the new table a few per insert: the worst insert fell 21x (38 ms to 1.8 ms), but the mean insert ran 34% slower. | C | 🟡 Holds up in part |
| [**intmap (IntMap, hash map for integer keys)**](jesperaxelsson-rust-intmap.md) | Integer-key hash map with a multiply-by-prime hash; 3.5x faster than std HashMap's SipHash on u64 lookups, level with hashbrown, and 1.5x slower when grown from empty. | C | 🟡 Holds up in part |
| [**iprange (IP network sets in a radix trie)**](sticnarf-iprange-rs.md) | Set of IPv4/IPv6 networks stored in a radix trie, measured in 2017 at 2.4x faster than the fastest Go equivalent for IPv4 lookups. | C | 🟡 Holds up in part |
| [**micromap (fixed-capacity linear-scan map)**](yegor256-micromap.md) | Stack-allocated map that scans an array instead of hashing; 5-32x faster than std HashMap up to 16 slots, slower than it at 128. | C | 🟡 Holds up in part |
| [**nexus-collections (RbTree and BTree)**](abso1ut3zer0-nexus.md) | Slab-backed intrusive lists, heaps and sorted maps for low-latency code; RbTree lookups about 2x faster than BTreeMap, inserts slower at the median. | C | 🟡 Holds up in part |
| [**qp-trie (QP-trie map for byte-string keys)**](sdleffler-qp-trie-rs.md) | Byte-keyed radix trie with prefix queries; its 2017 benchmark beat BTreeMap 2.2x to 2.7x but lost to FNV-hashed HashMap by 2.4x to 4.3x. | C | 🟡 Holds up in part |
| [**rart**](rdaum-rart-rs.md) | Adaptive radix tree map whose point lookups and prefix queries beat std HashMap and BTreeMap, at the cost of much slower full iteration. | C | 🟡 Holds up in part |
| [**small-map (inline SIMD hash map for small maps)**](ihciah-small-map.md) | Inline small hash map with a SIMD fingerprint probe; 5x faster than an FxHash HashMap at 4 entries and about level from 32, with larger wins over std HashMap mostly due to FxHash. | C | 🟡 Holds up in part |
| [**sparse_set_container**](gameraccoon-sparse-set.md) | Sparse-set container with stable generational keys; 5x faster lookups than a HashMap<i32, _> in its README, but not faster than slotmap. | C | 🟡 Holds up in part |
| [**stackmap**](deanchalk-stackmap.md) | Fixed-capacity, stack-only map using linear search; reported several times faster than HashMap for 8 small keys, with no benchmark code to check. | C | 🟡 Holds up in part |
| [**sweep-bptree (in-memory B+ tree with a last-leaf cache)**](shuoli84-sweep-bptree.md) | B+ tree map with 64-entry leaves; iterates ~4x faster than BTreeMap and does in-order lookups 4x faster, but random gets and removes run 1.44-1.46x slower. | C | 🟡 Holds up in part |
