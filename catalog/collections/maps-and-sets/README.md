# Maps and sets

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** std HashMap, HashSet and BTreeMap.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**std BTreeMap and BTreeSet from_iter by sort and bulk build (Rust 1.57)**](std-collections-btreemap-bulk-build.md) | Since Rust 1.57, collecting into a BTreeMap or BTreeSet sorts the items and builds the tree in bulk: 3.3x faster for 10,000 sorted keys, 1.3x for random. | C | ✅ Holds up |
| [**std HashMap and HashSet (hashbrown SwissTable, Rust 1.36)**](std-collections-hashmap.md) | Since Rust 1.36, std's HashMap is the hashbrown SwissTable, about 2x faster on lookups than the old Robin Hood table with the same hasher. | C | ✅ Holds up |
| [**hashbrown crate (SwissTable with foldhash as default hasher)**](rust-lang-hashbrown.md) | The SwissTable crate behind std's HashMap; on today's toolchains its speed edge over std is only its foldhash default hasher. | A | 🟡 Holds up in part |
| [**indexset (two-level order-statistic B-tree)**](brurucy-indexset.md) | Ordered set and map built from fixed-capacity Vec leaves; faster scans and rank lookups than std's BTreeMap, slower point lookups and removals. | A | 🟡 Holds up in part |
| [**griddle (HashMap with incremental resizing)**](jonhoo-griddle.md) | hashbrown-based HashMap that moves entries to the new table a few per insert: the worst insert fell 21x (38 ms to 1.8 ms), but the mean insert ran 34% slower. | C | 🟡 Holds up in part |
| [**intmap (IntMap, hash map for integer keys)**](jesperaxelsson-rust-intmap.md) | Integer-key hash map with a multiply-by-prime hash; 3.5x faster than std HashMap's SipHash on u64 lookups, level with hashbrown, and 1.5x slower when grown from empty. | C | 🟡 Holds up in part |
| [**micromap (fixed-capacity linear-scan map)**](yegor256-micromap.md) | Stack-allocated map that scans an array instead of hashing; 5-32x faster than std HashMap up to 16 slots, slower than it at 128. | C | 🟡 Holds up in part |
| [**sweep-bptree (in-memory B+ tree with a last-leaf cache)**](shuoli84-sweep-bptree.md) | B+ tree map with 64-entry leaves; iterates ~4x faster than BTreeMap and does in-order lookups 4x faster, but random gets and removes run 1.44-1.46x slower. | C | 🟡 Holds up in part |
