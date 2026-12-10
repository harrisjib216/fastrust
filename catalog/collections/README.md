# Collections

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Hashers for maps and sets](hashers/README.md)

**The default:** std HashMap's RandomState (SipHash-1-3).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fnv (Fowler-Noll-Vo hasher)**](hashers/servo-rust-fnv.md) | Unkeyed, byte-at-a-time FNV-1a Hasher; about 4.6x faster than SipHash on a u64 and ahead up to about 15-byte strings, but far slower on long keys. | A | ✅ Holds up |
| [**foldhash (folded-multiply hasher, hashbrown's default)**](hashers/orlp-foldhash.md) | Portable, seeded hasher built on a folded multiply; about 5x faster than SipHash-1-3 across hash-table workloads. | A | ✅ Holds up |
| [**rapidhash (wyhash successor)**](hashers/hoxxep-rapidhash.md) | Portable rapidhash/wyhash-family hasher with randomized secrets; about 5x faster than SipHash-1-3 and slightly ahead of foldhash. | A | ✅ Holds up |
| [**farmhash (pure-Rust port of Google FarmHash 1.1)**](hashers/seiflotfy-rust-farmhash.md) | Pure-Rust FarmHash: about 3.6x faster than SipHash on dictionary words in its README, and 2.4x to 6x faster than std's DefaultHasher across sizes in a 2026 independent run. | B | ✅ Holds up |
| [**derive_hash_fast (whole-struct hashing, against #[derive(Hash)])**](hashers/shnatsel-rust-derive-hash-fast.md) | Hash a padding-free struct as one byte slice instead of field by field: 1.6-7x faster with std's hasher and up to about 56x on slices of newtypes. | C | ✅ Holds up |
| [**aHash (AES-based keyed hasher)**](hashers/tkaitchuck-ahash.md) | Keyed, randomly seeded hasher for HashMap that uses AES instructions where available; several times faster than SipHash-1-3. | A | 🟡 Holds up in part |
| [**fxhash (the original FxHash crate)**](hashers/cbreeden-fxhash.md) | The original Firefox/rustc FxHasher as a crate: about 25x faster than SipHash on a u64 and 3.7x at 15 bytes, even on long strings, and superseded by rustc-hash 2. | A | 🟡 Holds up in part |
| [**gxhash (AES/SIMD hasher)**](hashers/ogxd-gxhash.md) | AES- and SIMD-based hasher that is fastest on long keys but slower than foldhash or rapidhash on integers, and needs AES at build time. | B | 🟡 Holds up in part |
| [**rustc-hash (FxHasher, rewritten in 2.0)**](hashers/rust-lang-rustc-hash.md) | The rustc compiler's unkeyed FxHasher; fastest on integer keys, with no DoS resistance and known collision patterns. | B | 🟡 Holds up in part |
| [**hash_hasher (pass-through Hasher for already-hashed keys)**](hashers/fraser999-hash-hasher.md) | A Hasher that just XORs the last 8 bytes of the key into a u64, for keys that are already hashes; HashSet inserts of random digests were 2.8x to 4.8x faster than with the default SipHash. | C | 🟡 Holds up in part |
| [**hashers (collection of non-cryptographic Hashers: FNV, FxHash, lookup3, SpookyHash and others)**](hashers/tmmcguire-hashers.md) | Collection of classic non-cryptographic Hashers; in its author's 2018 HashMap test only 32-bit FxHash clearly beat SipHash (1.8x), most were within 12% and some up to 3.4x slower. | C | 🟡 Holds up in part |
| [**ihash (AES-based non-cryptographic hash)**](hashers/atomgit-com-i18n-site-rs-ihash.md) | AES-round hasher that roughly doubles std SipHash on u64 HashMap keys and passes SMHasher3, but FxHash and foldhash match or beat it in HashMaps. | C | 🟡 Holds up in part |
| [**metrohash (MetroHash64/128 Hasher)**](hashers/arthurprs-metrohash-rs.md) | MetroHash64/128 as a Hasher with MetroHashMap aliases; 2.3x to 5.7x faster than SipHash-2-4 in 2017 benchmarks, not measured against std's SipHash-1-3. | C | 🟡 Holds up in part |
| [**int_hash (pass-through integer hasher, every release yanked)**](hashers/alexheretic-int-hash.md) | Pass-through hasher for integer keys; 1.2-21.6x faster than SipHash in 2018 but tied with FxHash, so its author withdrew it and yanked every release. | C | ❌ Doesn't hold up |

## [Maps and sets](maps-and-sets/README.md)

**The default:** std HashMap, HashSet and BTreeMap.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hashify (compile-time perfect-hash maps and sets)**](maps-and-sets/stalwartlabs-hashify.md) | Proc macros that turn string-keyed tables into compile-time perfect-hash lookups, 4.1x to 12.6x faster than phf in its author's benchmark on an M5 Max. | A | ✅ Holds up |
| [**PtrHash (minimal perfect hash function)**](maps-and-sets/ragnargrootkoerkamp-ptrhash.md) | Minimal perfect hash function built for query throughput: at least 2.1x faster to query than PTHash and other MPHFs on 300 M keys, and near one memory access per lookup. | B | ✅ Holds up |
| [**fastset (set for dense bounded integers)**](maps-and-sets/b-vitamins-fastset.md) | Paged sparse-set for dense usize keys: 12-15x faster than std HashSet, 2.6-4x than hashbrown on writes, equal on lookups. | C | ✅ Holds up |
| [**fixed-map (enum-keyed Map and Set)**](maps-and-sets/udoprog-fixed-map.md) | Map and Set keyed by a #[derive(Key)] enum, stored as one slot per variant; lookups ran as fast as an array and 14x faster than hashbrown. | C | ✅ Holds up |
| [**MultiTable (multi-level hash table for very high load factors)**](maps-and-sets/maksympetkus-multitable.md) | Multi-level bucketed hash table; at equal memory 1.9-2.1x hashbrown's throughput on average (3x on misses, 1.3-1.6x on hits and inserts) on an Apple M2 Pro in its 2026 paper. | C | ✅ Holds up |
| [**prefix-trie (IP prefix map and set)**](maps-and-sets/tiborschneider-prefix-trie.md) | TreeBitMap-style IP prefix map with set operations; 1.14x to 1.36x faster longest-prefix match than ip_network_table's TreeBitMap, slower than HashMap on IPv6 updates. | C | ✅ Holds up |
| [**range-set-blaze (integer sets stored as disjoint ranges)**](maps-and-sets/carlkcarlk-range-set-blaze.md) | Integer sets stored as sorted disjoint ranges in a BTreeMap: 18 to 34 times faster than HashSet or BTreeSet on clumpy data, about 2x slower on uniform random integers, by its author's benchmarks. | C | ✅ Holds up |
| [**std BTreeMap and BTreeSet from_iter by sort and bulk build (Rust 1.57)**](maps-and-sets/std-collections-btreemap-bulk-build.md) | Since Rust 1.57, collecting into a BTreeMap or BTreeSet sorts the items and builds the tree in bulk: 3.3x faster for 10,000 sorted keys, 1.3x for random. | C | ✅ Holds up |
| [**std HashMap and HashSet (hashbrown SwissTable, Rust 1.36)**](maps-and-sets/std-collections-hashmap.md) | Since Rust 1.36, std's HashMap is the hashbrown SwissTable, about 2x faster on lookups than the old Robin Hood table with the same hasher. | C | ✅ Holds up |
| [**trie-hard (read-optimized trie for small key sets)**](maps-and-sets/cloudflare-trie-hard.md) | Bulk-loaded trie that beat HashMap 1.65x on Pingora's header-stripping lookups, where most keys miss; HashMap wins below about a 50% miss rate. | C | ✅ Holds up |
| [**xskiplist (unrolled skip-list maps, sets and lists, against BTreeMap)**](maps-and-sets/normano-xskiplist.md) | Unrolled skip-list collections with BTreeMap-style APIs: faster scans and O(log n) split/join, but 1.7-2.4x slower point lookups than BTreeMap. | C | ✅ Holds up |
| [**brie-tree (SIMD B+ tree with integer keys, against BTreeMap)**](maps-and-sets/amanieu-brie-tree.md) | Integer-keyed B+ tree with SIMD node search, charted at 2-4x faster lookups and inserts than std's BTreeMap. | D | ✅ Holds up |
| [**cedarwood (updatable double-array trie)**](maps-and-sets/mno2-cedarwood.md) | Rust port of the C++ cedar double-array trie that stays mutable; 5.7x fst's lookup rate, but no faster than std HashMap for exact matches. | A | 🟡 Holds up in part |
| [**hashbrown crate (SwissTable with foldhash as default hasher)**](maps-and-sets/rust-lang-hashbrown.md) | The SwissTable crate behind std's HashMap; on today's toolchains its speed edge over std is only its foldhash default hasher. | A | 🟡 Holds up in part |
| [**indexset (two-level order-statistic B-tree)**](maps-and-sets/brurucy-indexset.md) | Ordered set and map built from fixed-capacity Vec leaves; faster scans and rank lookups than std's BTreeMap, slower point lookups and removals. | A | 🟡 Holds up in part |
| [**zipora**](maps-and-sets/infinilabs-zipora.md) | Search-engine data-structure toolkit (hash maps, tries, succinct structures, codecs) with a 1.4x faster u64 HashMap than std; faster or tied in 61% of its comparisons. | A | 🟡 Holds up in part |
| [**artmap (concurrent adaptive radix tree)**](maps-and-sets/surrealdb-artmap.md) | Concurrent ordered map on an adaptive radix tree from SurrealDB; 2.5x BTreeMap's point reads and 33x a locked BTreeMap under 8 writers, but 3x slower range scans. | C | 🟡 Holds up in part |
| [**compact-dict**](maps-and-sets/gustawdaniel-compact-dict.md) | An append-only, linear-probing string-key dictionary that beats hashbrown 1.5x-1.8x at 500k-1M keys but loses at other sizes and on random gets and misses. | C | 🟡 Holds up in part |
| [**frozen-collections (read-only maps and sets tuned to their keys)**](maps-and-sets/geeknoid-frozen-collections.md) | Build-once sets and maps that pick a lookup strategy from their keys; 1.9x to 10x faster than std's SipHash HashSet, but much of that is the hasher, and runtime string sets lose to a foldhash HashSet. | C | 🟡 Holds up in part |
| [**griddle (HashMap with incremental resizing)**](maps-and-sets/jonhoo-griddle.md) | hashbrown-based HashMap that moves entries to the new table a few per insert: the worst insert fell 21x (38 ms to 1.8 ms), but the mean insert ran 34% slower. | C | 🟡 Holds up in part |
| [**gtrie (generic trie)**](maps-and-sets/aserebryakov-trie-rs.md) | Generic trie keyed by iterators of symbols that rejected absent keys 3.2x faster than std HashMap but found present keys 1.5x slower in its own 2018 benchmark. | C | 🟡 Holds up in part |
| [**intmap (IntMap, hash map for integer keys)**](maps-and-sets/jesperaxelsson-rust-intmap.md) | Integer-key hash map with a multiply-by-prime hash; 3.5x faster than std HashMap's SipHash on u64 lookups, level with hashbrown, and 1.5x slower when grown from empty. | C | 🟡 Holds up in part |
| [**iprange (IP network sets in a radix trie)**](maps-and-sets/sticnarf-iprange-rs.md) | Set of IPv4/IPv6 networks stored in a radix trie, measured in 2017 at 2.4x faster than the fastest Go equivalent for IPv4 lookups. | C | 🟡 Holds up in part |
| [**iptrie (IP prefix Patricia trie and LC-trie)**](maps-and-sets/orange-opensource-iptrie.md) | IPv4/IPv6 prefix tries whose read-only LC-trie beats the tree-bitmap IpLookupTable on real BGP tables, but not on random prefixes or memory. | C | 🟡 Holds up in part |
| [**micromap (fixed-capacity linear-scan map)**](maps-and-sets/yegor256-micromap.md) | Stack-allocated map that scans an array instead of hashing; 5-32x faster than std HashMap up to 16 slots, slower than it at 128. | C | 🟡 Holds up in part |
| [**nexus-collections (RbTree and BTree)**](maps-and-sets/abso1ut3zer0-nexus.md) | Slab-backed intrusive lists, heaps and sorted maps for low-latency code; RbTree lookups about 2x faster than BTreeMap, inserts slower at the median. | C | 🟡 Holds up in part |
| [**patricia_tree (PatriciaSet/PatriciaMap)**](maps-and-sets/sile-patricia-tree.md) | Radix-tree set and map that stored 13.4M Wikipedia titles in 424 MB vs 978 MB for HashSet, but took about 7x longer to build. | C | 🟡 Holds up in part |
| [**qp-trie (QP-trie map for byte-string keys)**](maps-and-sets/sdleffler-qp-trie-rs.md) | Byte-keyed radix trie with prefix queries; its 2017 benchmark beat BTreeMap 2.2x to 2.7x but lost to FNV-hashed HashMap by 2.4x to 4.3x. | C | 🟡 Holds up in part |
| [**qptrie (QP-trie map)**](maps-and-sets/jedisct1-rust-qptrie.md) | Compact qp-trie map with prefix iteration; its 2016 run matched the pre-SwissTable HashMap on lookups and beat BTreeMap about 2x. | C | 🟡 Holds up in part |
| [**rart**](maps-and-sets/rdaum-rart-rs.md) | Adaptive radix tree map whose point lookups and prefix queries beat std HashMap and BTreeMap, at the cost of much slower full iteration. | C | 🟡 Holds up in part |
| [**ritelinked (LinkedHashMap fork of hashlink)**](maps-and-sets/ritelabs-ritelinked.md) | hashlink fork for ordered/LRU maps: one microbenchmark puts it 5% ahead of hashlink 0.7 and 2.2x ahead of linked-hash-map. | C | 🟡 Holds up in part |
| [**slice-rbtree (red-black tree packed in a byte slice)**](maps-and-sets/crates-io-crates-slice-rbtree.md) | no_std red-black tree stored directly in a byte slice that opens in 13 ns instead of deserializing a BTreeMap, at the cost of 1.7x to 2.3x slower lookups and inserts. | C | 🟡 Holds up in part |
| [**small-map (inline SIMD hash map for small maps)**](maps-and-sets/ihciah-small-map.md) | Inline small hash map with a SIMD fingerprint probe; 5x faster than an FxHash HashMap at 4 entries and about level from 32, with larger wins over std HashMap mostly due to FxHash. | C | 🟡 Holds up in part |
| [**smallmap**](maps-and-sets/notflan-smallmap.md) | Map for tiny keys indexed by a single byte per page; about 4.8x faster than std HashMap at counting characters in its author's benchmark. | C | 🟡 Holds up in part |
| [**sortedvec**](maps-and-sets/marcusklaas-sortedvec.md) | Macro-generated sorted Vec with keyed binary search that beat std HashMap on small integer-keyed tables but lost on string keys. | C | 🟡 Holds up in part |
| [**sparse_set_container**](maps-and-sets/gameraccoon-sparse-set.md) | Sparse-set container with stable generational keys; 5x faster lookups than a HashMap<i32, _> in its README, but not faster than slotmap. | C | 🟡 Holds up in part |
| [**stackmap**](maps-and-sets/deanchalk-stackmap.md) | Fixed-capacity, stack-only map using linear search; reported several times faster than HashMap for 8 small keys, with no benchmark code to check. | C | 🟡 Holds up in part |
| [**static_map (compile-time round-robin hash map, against phf)**](maps-and-sets/cbreeden-static-map.md) | A compile-time round-robin hash map using rustc's Fx hasher that beat phf 0.7 on two of three lookup benchmarks in 2017 and lost on the third. | C | 🟡 Holds up in part |
| [**sweep-bptree (in-memory B+ tree with a last-leaf cache)**](maps-and-sets/shuoli84-sweep-bptree.md) | B+ tree map with 64-entry leaves; iterates ~4x faster than BTreeMap and does in-order lookups 4x faster, but random gets and removes run 1.44-1.46x slower. | C | 🟡 Holds up in part |
| [**teardown_tree**](maps-and-sets/kirillkh-rs-teardown-tree.md) | A pointer-free binary search tree for clone-then-delete-range teardown cycles, claimed ~14x faster than emptying a BTreeSet key by key (2017). | C | 🟡 Holds up in part |
| [**toolshed (arena Set and BloomSet)**](maps-and-sets/ratel-rust-toolshed.md) | Arena allocator with Copy-only Set/Map and a BloomSet that read a five-word set 6.1x faster than std HashSet, but whose plain Set lost to FxHashSet. | C | 🟡 Holds up in part |
| [**watermark (watermark set for mostly in-order integer IDs)**](maps-and-sets/quantumplation-watermark.md) | Set for integer IDs that arrive mostly in order, stored as a watermark plus a bitvector; inserts about 5x faster than a default HashSet, but its 32x lookup figure comes from a flawed benchmark. | C | 🟡 Holds up in part |
| [**beach_map (BeachMap slot map)**](maps-and-sets/leudz-beach-map.md) | A slot map that keeps values in a dense vector; its author reported 8x faster iteration but 3x slower insertion than slotmap's SlotMap in 2019. | D | 🟡 Holds up in part |
| [**fchashmap (fixed-capacity no_std hash map)**](maps-and-sets/simsys-fchashmap.md) | Robin Hood fixed-capacity no_std hash map said to be about 10% faster than heapless's FnvIndexMap on a Cortex-M4, with the evidence only in charts. | D | 🟡 Holds up in part |
| [**flat-veb**](maps-and-sets/hegdahl-flat-veb.md) | Allocation-free van Emde Boas tree for bounded integers, said to be about 10x faster than BTreeSet on predecessor queries, I/O included. | D | 🟡 Holds up in part |
| [**ordnung (insertion-ordered map as a hash-keyed tree over a Vec)**](maps-and-sets/maciejhirsz-ordnung.md) | Insertion-ordered small map whose 2020 charts show faster construction than std HashMap at 5-80 entries, but lookups no faster than aHash or FxHash maps at 80. | D | 🟡 Holds up in part |
| [**rotated-array-set (2-level rotated array ordered set)**](maps-and-sets/senderista-rotated-array-set.md) | Sorted set stored as one array split into √n rotated blocks; by its own README 10x to 1000x faster than a sorted Vec for insert/delete but 100x to 1000x slower than std BTreeSet. | D | 🟡 Holds up in part |
| [**sdset (set operations on sorted deduplicated slices)**](maps-and-sets/kerollmops-sdset.md) | Set operations directly on sorted, deduplicated slices, charted well ahead of BTreeSet and HashSet on 100-element inputs. | D | 🟡 Holds up in part |
| [**thincollections (ThinMap)**](maps-and-sets/mohrezaei-thincollections.md) | Open-addressing maps for small keys, claimed 2x to 5x faster than std HashMap in 2018 charts measured against std's pre-hashbrown implementation. | D | 🟡 Holds up in part |
| [**uset (USet/UMap for small unsigned keys)**](maps-and-sets/makingthematrix-uset.md) | Vec<bool>-backed set and Vec<Option<T>>-backed map for small integer keys; its '3.5-4x faster than HashSet' has no published results. | D | 🟡 Holds up in part |
| [**BWSPI (Bit-Width Sparse Pointer Index)**](maps-and-sets/ariajsarkar-bwspi.md) | An integer set that routes u64 values to 65 buckets by bit-width; its own benchmark shows inserts ~1.3x faster than HashSet but lookups ~450x slower. | A | ❌ Doesn't hold up |
| [**hashmap-entry-ownable**](maps-and-sets/vthriller-hashmap-entry-ownable.md) | Entry API that takes borrowed keys and allocates only on insert, 1.4-2x faster than HashMap::entry(key.to_string()) in 2019. | C | ❌ Doesn't hold up |
| [**index-map (map with generated usize keys)**](maps-and-sets/lutetium-vanadium-index-map.md) | Slab-style map that hands out usize keys; its 1.3-3.7x lead over HashMap is a slab against a hash table, and slab itself was not compared. | C | ❌ Doesn't hold up |
| [**rayon-hash (HashMap/HashSet with native Rayon iterators)**](maps-and-sets/rayon-rs-rayon-hash.md) | Deprecated copy of the pre-2019 std HashMap with native Rayon splitting: 5x faster parallel iteration than std via rayon, but 2.2x slower than hashbrown's. | C | ❌ Doesn't hold up |

## [Graph data structures and algorithms](graphs/README.md)

**The default:** petgraph.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**elk-rs (@openedges/elk-layout)**](graphs/openedges-elk-rs.md) | Rust port of the Eclipse Layout Kernel with an elkjs-compatible API: about 140x-185x faster than elkjs and 11x-15x faster than Java ELK on 26 layouts. | A | ✅ Holds up |
| [**graphrs (parallel betweenness and closeness centrality, against NetworkX, igraph and graph-tool)**](graphs/malcolmvr-graphrs.md) | NetworkX-style graph library in Rust whose Rayon-parallel centrality runs hundreds of times faster than NetworkX and about 12x faster than igraph on 16 vCPUs, a little behind graph-tool. | A | ✅ Holds up |
| [**rust-graph (all_pairs_dijkstra_path_length for Python, against NetworkX)**](graphs/deargen-rust-graph.md) | Single-function Rust replacement for NetworkX's all_pairs_dijkstra_path_length with a cutoff: 12-23x faster on three machines, about 7x of it without multithreading. | C | ✅ Holds up |
| [**Temporal Hypergraph Engine (hypergraph-engine-native, Rust temporal knowledge graph for RAG)**](graphs/divyansh151005-temporal-hypergraph-engine.md) | A Rust temporal hypergraph store for RAG that answers multi-hop as-of queries about 8x faster than the same filter in NetworkX, in its own committed benchmark. | C | ✅ Holds up |
| [**aph_disjoint_set (union-find with parallel unions)**](graphs/crates-io-crates-aph-disjoint-set.md) | Union-find whose parallel unions beat union-find and ena, while its serial path roughly ties union-find. | C | 🟡 Holds up in part |
| [**scene-graph (arena-backed scene graph)**](graphs/sanbox-irl-scene-graph.md) | Parent/child scene graph on a thunderdome arena that iterates about 1.4x faster than a petgraph DFS but adds and removes nodes 6x slower. | C | 🟡 Holds up in part |
| [**ultragraph (DeepCausality's CSR graph library)**](graphs/deepcausality-rs-deep-causality.md) | Graph library whose builder freezes into a dual CSR layout; up to 1,358x faster than its own petgraph-MatrixGraph predecessor, never compared with petgraph's list or CSR types. | C | 🟡 Holds up in part |
| [**webcola-wasm (WebCola graph layout with a Rust/WebAssembly core)**](graphs/ameobea-webcola.md) | Fork of the WebCola graph-layout library with its force computation in Rust/Wasm; 2x faster on the layout step in the author's profile, 'up to 4x' unbenchmarked. | C | 🟡 Holds up in part |

## [Tree data structures](trees/README.md)

**The default:** ego-tree or indextree (arena trees addressed by node ids).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**tree-flat (pre-order tree stored in flat vectors)**](trees/mamcx-tree-flat.md) | A tree stored as three pre-order Vecs; its one published 5x over ego-tree comes from a benchmark where only the ego-tree side does a linear search and both clone the tree. | C | ❌ Doesn't hold up |

## [Small vectors and strings](small-vectors-and-strings/README.md)

**The default:** Vec and String.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**flexstr (LocalStr/SharedStr, borrowed, inline, ref-counted or boxed string)**](small-vectors-and-strings/nu11ptr-flexstr.md) | String replacement that is borrowed, inline, Rc/Arc or boxed: optimized values clone 18x faster than String at 10 bytes and at Rc/Arc speed on the heap. | A | ✅ Holds up |
| [**std Vec growth skips capacities 1 and 2 (Rust 1.45)**](small-vectors-and-strings/std-vec-min-non-zero-cap.md) | Since Rust 1.45, a Vec grown by push starts at capacity 4 (8 for bytes) instead of 1, removing two reallocations for small Vecs. | B | ✅ Holds up |
| [**atone (incrementally resized Vec/VecDeque)**](small-vectors-and-strings/jonhoo-atone.md) | A VecDeque-like vector that spreads each resize across later pushes, cutting the worst single push from 2.4 ms (Vec) to 26 µs at the same mean cost, in its README benchmark. | C | ✅ Holds up |
| [**column (derive-based columnar Vec)**](small-vectors-and-strings/antiguru-column-rs.md) | #[derive(Column)] struct-of-arrays storage that ran single-field loops over 64-byte structs 5.9x to 8.6x faster than a Vec of structs in its own benchmark. | C | ✅ Holds up |
| [**intern-mint (byte-slice interning, against internment)**](small-vectors-and-strings/sweet-security-intern-mint.md) | Byte-slice interner that is 1.2-1.8x faster than internment as a HashMap key under multi-threaded load. | C | ✅ Holds up |
| [**jagged_array (flat jagged 2D array, against Vec<Vec<T>>)**](small-vectors-and-strings/wallacoloo-jagged-array.md) | A jagged 2D array stored in one flat buffer with row offsets that was 1.1x to 1.4x faster than Vec<Vec<u32>> in its own 2017 benchmarks. | C | ✅ Holds up |
| [**nested (flat Vec<String> / Vec<Vec<T>> replacement)**](small-vectors-and-strings/tafia-nested.md) | Stores a list of strings or slices in one buffer plus an index vector; collected words 2.1x faster than Vec<String> in its README bench. | C | ✅ Holds up |
| [**std str::repeat and slice::repeat by doubling memcpy (Rust 1.26)**](small-vectors-and-strings/std-str-repeat.md) | Since Rust 1.26, str::repeat copies the string once and then doubles the filled buffer with memcpy: 8x faster for 100 repeats of a 5-byte string. | C | ✅ Holds up |
| [**std Vec in-place iterate-and-collect specialization (Rust 1.48)**](small-vectors-and-strings/std-vec-in-place-collect.md) | Since Rust 1.48, vec.into_iter().map(..).collect::<Vec<_>>() writes into the source buffer instead of allocating; 1.1-2.5x faster in std's benches, 15x best case. | C | ✅ Holds up |
| [**unchecked-std (capacity-check-free String/Vec pushes, against std push_str and format!)**](small-vectors-and-strings/lincot-unchecked-std.md) | Unsafe unchecked push/extend for String, Vec and heapless types: 9.98 ns vs 14.57 ns for push_str in its one micro-benchmark. | C | ✅ Holds up |
| [**ecow (EcoString, 16-byte clone-on-write string)**](small-vectors-and-strings/typst-ecow.md) | 16-byte clone-on-write string from the Typst compiler: clones in a flat 11 ns at any heap length, or 0.5 ns inline, vs 18 to 24 ns for String. | D | ✅ Holds up |
| [**lean_string (LeanString)**](small-vectors-and-strings/ryota2357-lean-string.md) | Two-word clone-on-write String with 16 bytes inline; clones charted 1.5-3.3x faster than String, though heap strings are about 1.5x slower to create. | D | ✅ Holds up |
| [**seq (stack-allocated cons-list sequence)**](small-vectors-and-strings/frehberg-seq-rs.md) | Immutable cons-list whose cells can live in stack frames; 2.1x faster than Vec at 8 elements in a recursive benchmark but 15.6x slower at 512. | A | 🟡 Holds up in part |
| [**smallbox (inline small Box)**](small-vectors-and-strings/andylokandy-smallbox.md) | A Box that stores values up to a chosen size inline and only heap-allocates larger ones: about 7x faster than Box for small values, slower than Box when it spills. | A | 🟡 Holds up in part |
| [**smol_str (inline immutable string)**](small-vectors-and-strings/rust-lang-rust-analyzer-smol-str.md) | Immutable string type that stores up to 23 bytes inline and clones in O(1); far fewer allocations than String for short tokens. | B | 🟡 Holds up in part |
| [**abin (stack/static/Arc binaries and strings)**](small-vectors-and-strings/cronosun-abin.md) | Binary/string type that picks stack, static, Rc or Arc storage automatically; 1.8x faster than always-String code but only 1.19x over a hand-tuned Arc<str> mix. | C | 🟡 Holds up in part |
| [**beef (compact Cow)**](small-vectors-and-strings/maciejhirsz-beef.md) | Cow replacement whose 2-word lean::Cow halves the size of 2020's std Cow<str> and creates borrowed values 1.8x faster; the 3-word Cow now matches std's size. | C | 🟡 Holds up in part |
| [**bucket_vec (BucketVec, a vector of fixed-capacity buckets)**](small-vectors-and-strings/robbepop-bucket-vec.md) | Pointer-stable vector of fixed buckets; its README has push 9.4x faster than Vec<Box<T>>, from a benchmark whose container keeps growing across iterations. | C | 🟡 Holds up in part |
| [**cold-string (ColdString)**](small-vectors-and-strings/tomtomwombat-cold-string.md) | One-word immutable string, 8 bytes inline: collections 12-75% smaller and short strings 3-6x faster to create, but reads and longer strings are slower. | C | 🟡 Holds up in part |
| [**columnar (columnar containers and #[derive(Columnar)])**](small-vectors-and-strings/frankmcsherry-columnar.md) | Columnar containers (struct-of-arrays for tuples, enums, Vecs and Strings) that store String-heavy records about 21x faster than cloning them into a Vec, but no faster for plain integers. | C | 🟡 Holds up in part |
| [**combo_vec (ComboVec stack array with heap overflow)**](small-vectors-and-strings/virxec-combo-vec.md) | Inline-array vector with a Vec for overflow, usable in const contexts; one first-party push benchmark has it 2.1x faster than SmallVec. | C | 🟡 Holds up in part |
| [**fast-cat (concat_str! macro)**](small-vectors-and-strings/vloldik-fast-cat.md) | A macro that concatenates strings with one pre-sized allocation: 5x faster than format! in its bench, but only 1.5x faster than std's [&str]::concat(). | C | 🟡 Holds up in part |
| [**faststr (cheap-to-clone immutable string)**](small-vectors-and-strings/volo-rs-faststr.md) | Immutable string from the Volo RPC stack whose clone is an inline copy or refcount bump; it beats String::clone, a deep copy, by 5.6x on 13 bytes and thousands of times on large strings. | C | 🟡 Holds up in part |
| [**flexible-string (stack-first String)**](small-vectors-and-strings/spriteovo-flexible-string.md) | String that keeps up to a const-generic capacity inline before spilling to the heap; its 6x-7x wins over String are allocation avoidance on Windows, and half its benchmarks were optimized away. | C | 🟡 Holds up in part |
| [**inlinable_string (InlinableString)**](small-vectors-and-strings/fitzgen-inlinable-string.md) | String that keeps up to 30 bytes inline (14 on 32-bit) to skip heap allocation; 2015 microbenchmarks show 2x-26x wins on small strings, none on large. | C | 🟡 Holds up in part |
| [**maybe_path (const-constructible Path wrapper)**](small-vectors-and-strings/rscarson-maybe-path.md) | A Path wrapper that can be built in a const; its Cow<Path> replacement runs within a nanosecond of Cow either way, and the faster read-only type cannot own data. | C | 🟡 Holds up in part |
| [**path_no_alloc (stack-buffer path joining)**](small-vectors-and-strings/codeinred-path-no-alloc.md) | with_paths! macro that joins paths in a 128-byte stack buffer instead of allocating a PathBuf, 2.4x to 3.7x faster than Path::join in its own Criterion runs. | C | 🟡 Holds up in part |
| [**rle_vec (run-length encoded vector)**](small-vectors-and-strings/veldsla-rle-vec.md) | Vec-like container that stores runs of identical values to save memory; its own benchmarks show it slower than Vec for most operations. | C | 🟡 Holds up in part |
| [**signvec (Vec with sign-indexed lookups)**](small-vectors-and-strings/b-vitamins-signvec.md) | Vec that tracks positive and negative indices: O(1) sign counts and samples, 679-1106x over re-scanning a Vec. | C | 🟡 Holds up in part |
| [**SmolVec (small-vector optimisation, against Vec)**](small-vectors-and-strings/simplysabir-smolvec.md) | Small-vector type whose '23x faster than Vec' is one avoided heap allocation per 4-element vector; no comparison with smallvec. | C | 🟡 Holds up in part |
| [**soa-rs (Vec-like structure-of-arrays container)**](small-vectors-and-strings/tim-harding-soa-rs.md) | Derive-macro structure-of-arrays Vec: one README microbenchmark shows 22 us vs 132 us for Vec<struct> (6x) on a dot-product sum, without saying which Vec loop. | C | 🟡 Holds up in part |
| [**soa_derive (struct-of-arrays derive)**](small-vectors-and-strings/lumol-org-soa-derive.md) | Derive macro that turns a struct into a struct-of-arrays Vec; 4.4x faster than Vec<T> for a two-field scan over large 240-byte structs, no gain for small structs. | C | 🟡 Holds up in part |
| [**str_stack (many small strings in one buffer)**](small-vectors-and-strings/stebalien-str-stack.md) | Appends many small strings into one shared buffer; building 1000 of them was ~2.5x faster than a Vec<String>, but indexing was 0.73x and iterating 0.35x as fast. | C | 🟡 Holds up in part |
| [**water_buffer (byte buffer, against bytes::BytesMut)**](small-vectors-and-strings/hassansharara-water-buffer.md) | Raw-pointer byte buffer whose 6-11x lead over BytesMut is confined to byte-at-a-time pushes; bulk writes tie. | C | 🟡 Holds up in part |
| [**arcstr (ArcStr, thin reference-counted string)**](small-vectors-and-strings/thomcc-arcstr.md) | Thin (8-byte) reference-counted string with const literals: clones in about 15 ns vs 18 to 24 ns for String, but slower than Arc<str>'s 11 ns. | D | 🟡 Holds up in part |
| [**byteview**](small-vectors-and-strings/fjall-rs-byteview.md) | Immutable, cheaply cloneable byte slice that inlines short values (used by the fjall LSM-tree); 2.7x less memory than Arc<[u8]> for 10-byte values, no gain at 10 KB. | D | 🟡 Holds up in part |
| [**compact_str (CompactString, 24-byte inline string)**](small-vectors-and-strings/parkmycar-compact-str.md) | Mutable String replacement that stores strings up to 24 bytes inline in the same 24 bytes; avoids allocations for short strings. | D | 🟡 Holds up in part |
| [**hipstr (HipStr, shared string with 23 bytes inline)**](small-vectors-and-strings/polazarus-hipstr.md) | Shared copy-on-write String alternative with 23 bytes inline: clones in about 0.7 ns vs 18 ns for String, but heap creation costs about 2.5x. | D | 🟡 Holds up in part |
| [**imstr (ImString)**](small-vectors-and-strings/xfbs-imstr.md) | Arc<String> plus a range: clones charted 1.7-2.2x faster than String but no faster than std's Arc<str>, and creation about 2.3x slower. | D | 🟡 Holds up in part |
| [**kstring (KString, inline key string)**](small-vectors-and-strings/cobalt-org-kstring.md) | Deprecated map-key string: 1- to 15-byte keys are created 2.5 to 5x faster than String and clone in 1.3 ns vs 18 ns; longer keys gain little. | D | 🟡 Holds up in part |
| [**ustr (global string interner)**](small-vectors-and-strings/anderslanglands-ustr.md) | Global, never-freed string cache whose handles copy, compare and hash at pointer cost; slower than String::from to create, and its only published comparison is a chart. | D | 🟡 Holds up in part |
| [**persist-o-vec (Vec with stable indices and memory locations)**](small-vectors-and-strings/gitlab-com-flukejones-persist-o-vec.md) | Slot-stable Vec alternative whose only benchmark win over Vec compares slot removal with Vec::remove's element shifting; Vec iterates 4.3x faster. | C | ❌ Doesn't hold up |
| [**stackvec**](small-vectors-and-strings/danielhenrymantilla-stackvec-rs.md) | Stack-allocated vector pitched for performance whose own benchmark shows Vec about 5.6x faster in most cases. | C | ❌ Doesn't hold up |
| [**smartstring (SmartString inline string)**](small-vectors-and-strings/bodil-smartstring.md) | Archived inline-string String replacement; it saves allocations, but an independent benchmark drops it from access tests for being slow. | D | ❌ Doesn't hold up |

## [Sorting and searching](sorting-and-searching/README.md)

**The default:** slice::sort, sort_unstable and binary_search.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**std slice::sort (driftsort, Rust 1.81)**](sorting-and-searching/std-slice-sort.md) | Since Rust 1.81, slice::sort is driftsort: about 2.4x faster on random u64 and far faster on inputs with many duplicates. | A | ✅ Holds up |
| [**std slice::sort_unstable (ipnsort, Rust 1.81)**](sorting-and-searching/std-slice-sort-unstable.md) | Since Rust 1.81, slice::sort_unstable is ipnsort: a faster, smaller pdqsort successor with a sorting-network small-sort. | A | ✅ Holds up |
| [**turbosort (radix sort with SIMD sorting networks)**](sorting-and-searching/ampactor-labs-turbosort.md) | Radix sort with SIMD sorting networks for primitive numbers; 1.8x to 2.4x faster than Rust 1.100's sort_unstable on a million random u32, but slower on few distinct values. | A | ✅ Holds up |
| [**voracious_radix_sort (MSD/LSD radix sorts)**](sorting-and-searching/lakwet-voracious-sort.md) | Radix sorts for Rust primitives; 2.x beats Rust 1.100's sort_unstable about 2.6x to 3.7x on random u32 and char and about 30x on u16 at a million keys. | A | ✅ Holds up |
| [**i_key_sort (iKeySort bin sort)**](sorting-and-searching/ishape-rust-ikeysort.md) | Single-pass bin sort keyed by an extracted integer; 1.2x to 3.1x faster than std sort_unstable on the author's segment-sorting runs. | C | ✅ Holds up |
| [**libsais (Rust bindings to the libsais suffix array library)**](sorting-and-searching/feldroop-libsais-rs.md) | Safe Rust wrapper around Ilya Grebnov's C libsais; 4.4x faster than the suffix crate single-threaded, and 13x with 8 threads, on a 2 GB genome. | C | ✅ Holds up |
| [**std slice::binary_search with conditional moves and a fixed loop count (Rust 1.76 and 1.82)**](sorting-and-searching/std-slice-binary-search.md) | Since Rust 1.76 std's binary_search updates its bounds with conditional moves instead of branches: about 2x faster on cache-resident slices, 30% on 1M elements. | C | ✅ Holds up |
| [**blazing-radix (adaptive hybrid radix sort)**](sorting-and-searching/metacircu1ar-blazing-radix.md) | Adaptive radix sort for integers and f32; about 1.5x to 2.8x faster than Rust 1.100's sort_unstable on a million random u32 and 9x to 22x on u16, slower on skewed duplicates. | A | 🟡 Holds up in part |
| [**divsufsort-rs (pure-Rust libdivsufsort port, against the C library)**](sorting-and-searching/hirosassa-divsufsort-rs.md) | Faithful pure-Rust libdivsufsort with optional rayon parallelism: 1.3-1.9x faster than single-threaded C on 16 threads, but about 1.2x slower than C on one thread. | A | 🟡 Holds up in part |
| [**kth (k-th element selection and partitioning, against select_nth_unstable)**](sorting-and-searching/codyps-kth.md) | A k-th element selection crate whose own CI report has it about 10% behind std's select_nth_unstable on random data, with a u8 histogram path 3.5x ahead. | A | 🟡 Holds up in part |
| [**pgm-extra (PGM learned index)**](sorting-and-searching/itsfoxstudio-pgm-extra-rs.md) | PGM learned index with BTreeSet/BTreeMap-like wrappers; 1.3x to 1.7x faster lookups than BTreeSet with a third of the memory, but about 2x slower than binary search on the same sorted keys. | A | 🟡 Holds up in part |
| [**radsort (stable LSD radix sort by scalar keys)**](sorting-and-searching/jakubvaltar-radsort.md) | Stable LSD radix sort for scalar keys; about 1.8x to 4x faster than Rust 1.100's sort_unstable on random i16 and char, but far slower on sorted, few-valued and bool input. | A | 🟡 Holds up in part |
| [**afsort (American flag sort for strings)**](sorting-and-searching/antonha-afsort.md) | American flag (in-place MSD radix) sort for strings and bytes; about 1.4x faster than 2017's sort_unstable on random words, slower on sorted input and most integers. | C | 🟡 Holds up in part |
| [**crumsort-rs (parallel crumsort port)**](sorting-and-searching/google-crumsort-rs.md) | Parallel Rust port of crumsort for Copy integer types; 20-76% more throughput than rayon's par_sort_unstable on uniform random u32 and u64 on an M1 Pro. | C | 🟡 Holds up in part |
| [**dmsort (drop-merge sort for nearly sorted data)**](sorting-and-searching/emilk-drop-merge-sort.md) | Adaptive unstable sort for nearly sorted data: 2-5x faster than std's 2017 sorts with over 80% of elements in order, unmeasured against today's std sorts. | C | 🟡 Holds up in part |
| [**is_sorted (SIMD is_sorted for iterators)**](sorting-and-searching/gnzlbg-is-sorted.md) | 2019 nightly-only SIMD is_sorted: 1.5-10x over a scalar loop on small types, nothing on 64-bit integers; std has had slice::is_sorted since Rust 1.82. | C | 🟡 Holds up in part |
| [**lazysort (lazily sorted iterators)**](sorting-and-searching/benashford-rust-lazysort.md) | Iterator adaptor that sorts lazily with a depth-first quicksort, so taking the first k of n items skips most of the sort; slower than slice::sort for a full sort. | C | 🟡 Holds up in part |
| [**ordr (Rust sorting algorithms for Python integer lists)**](sorting-and-searching/programmersd21-ordr.md) | Rust sorts for Python int lists; the 4x over sorted() is a parallel sort, single-threaded pdq is 1.7x, and NumPy is not compared. | C | 🟡 Holds up in part |
| [**partial_sort (C++ std::partial_sort for slices)**](sorting-and-searching/sundy-li-partial-sort.md) | Heap-based partial sort for slices: 12x faster than a full sort_unstable for the top 20 of 10,000, but slower than a full sort from about the top 20%. | C | 🟡 Holds up in part |
| [**partition (in-place slice partition)**](sorting-and-searching/llogiq-partition.md) | An in-place, no_std partition of a mutable slice by predicate; 7.6-21x faster than allocating Iterator::partition in its 2017 table, which compares different work. | C | 🟡 Holds up in part |
| [**radix256_sort (LSD radix sort for u32, against slice::sort)**](sorting-and-searching/tanep3-radix256sort.md) | Byte-wise LSD radix sort for u32: 3.6x faster than stable slice::sort on 100M values, but not compared with sort_unstable. | C | 🟡 Holds up in part |
| [**rdxsort (LSD radix sort)**](sorting-and-searching/crepererum-rdxsort-rs.md) | LSD radix sort for primitive types; 3x to 22x faster than std's 2016 stable sort on 100k narrow keys, but slower than pdqsort on 64-bit keys. | C | 🟡 Holds up in part |
| [**static-search-tree (S+ tree)**](sorting-and-searching/ragnargrootkoerkamp-static-search-tree.md) | Static B+-tree-style search tree for sorted u32 keys: about 10x faster than std binary_search one query at a time on large inputs, and 40x with batched, interleaved queries. | C | 🟡 Holds up in part |
| [**timely_sort (LSB radix sort)**](sorting-and-searching/timelydataflow-timely-dataflow-sort.md) | Frank McSherry's cache-aware LSB radix sorter from timely dataflow; 1.6x to 1.7x faster than 2016's Vec::sort() on u32 in its README, against a baseline that sorted pre-sorted input. | C | 🟡 Holds up in part |
| [**glidesort (stable hybrid merge/quick sort)**](sorting-and-searching/orlp-glidesort.md) | Stable sort mixing powersort run merging with stable quicksort; its ideas now ship in std's driftsort, which narrows the gap. | D | 🟡 Holds up in part |
| [**ordsearch (Eytzinger-layout lower-bound search)**](sorting-and-searching/jonhoo-ordsearch.md) | Branch-free lower-bound search over an Eytzinger-ordered array; its 2023 plot shows about 3x faster lookups than binary_search with nightly prefetching and target-cpu=native. | D | 🟡 Holds up in part |
| [**out (top-n min/max via a bounded heap, against sort_unstable)**](sorting-and-searching/evenorog-out.md) | Top-n min and max for slices and iterators using a bounded heap, with README speedups over sort_unstable that are projected from comparison counts, not measured. | D | 🟡 Holds up in part |
| [**rust-countingsort**](sorting-and-searching/carlomilanesi-rust-countingsort.md) | A 2016 unsafe counting-sort routine claimed 5x faster than quicksort for 250 numbers, with no published benchmark and no license. | D | 🟡 Holds up in part |
| [**bitonic (parallel bitonic sort on rayon)**](sorting-and-searching/cristicbz-bitonic-rs.md) | Parallel bitonic sort over rayon that beat single-threaded sort_unstable by 1.5x on 65,536 u32s but lost to rayon's own par_sort_unstable by 1.6x. | C | ❌ Doesn't hold up |
| [**introsort (dual-pivot introsort crate)**](sorting-and-searching/veddan-rust-introsort.md) | Dual-pivot introsort from late 2014 that beat std's then merge sort, slightly on random data and many times over on sorted or low-cardinality data; std's sort_unstable (Rust 1.20) made it obsolete. | C | ❌ Doesn't hold up |
| [**pdqsort (pattern-defeating quicksort crate)**](sorting-and-searching/crates-io-crates-pdqsort.md) | Rust port of pdqsort that beat std's 2017 stable sort by about 1.8x; it became std's sort_unstable in Rust 1.20, since replaced by the faster ipnsort. | C | ❌ Doesn't hold up |
| [**quickersort (introsort fork)**](sorting-and-searching/notriddle-quickersort.md) | Fork of the introsort crate that beat std's stable sort on low-cardinality and sorted inputs; its author deprecated it because slice::sort_unstable does the same job better. | C | ❌ Doesn't hold up |
| [**sortrs (introsort)**](sorting-and-searching/bitshifter-sortrs.md) | 2015 introsort crate that beat std's pre-1.0 merge sort by 1.1-2.7x; slice::sort_unstable has replaced it since Rust 1.20. | C | ❌ Doesn't hold up |
| [**timsort (rust-timsort)**](sorting-and-searching/rustpython-rust-timsort.md) | Port of Python's TimSort; its only benchmarks, from 2015, beat std's sort only on already-sorted input, and std has since adopted run detection itself. | C | ❌ Doesn't hold up |

## [Concurrent maps](concurrent-maps/README.md)

**The default:** Mutex<HashMap> or RwLock<HashMap>.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**DashMap (sharded RwLock hash map)**](concurrent-maps/xacrimon-dashmap.md) | Sharded concurrent HashMap with a HashMap-like &self API; scales far past RwLock<HashMap> under contention but is slower single-threaded. | A | ✅ Holds up |
| [**leapfrog (LeapMap concurrent hash map)**](concurrent-maps/robclu-leapfrog.md) | Lock-free concurrent map using leapfrog probing; about 12x RwLock<HashMap> throughput at 16 threads on reads, with value-type restrictions. | A | ✅ Holds up |
| [**folklore (lock-free fixed-capacity concurrent hash map)**](concurrent-maps/callumbirks-folklore.md) | Lock-free 'folklore' hash map from Maier et al.: 3.5x RwLock<HashMap> at 8 threads, but 2-byte values and fixed capacity only. | C | ✅ Holds up |
| [**whirlwind (async sharded HashMap)**](concurrent-maps/fortress-build-whirlwind.md) | Sharded HashMap with async (tokio RwLock) shard locks; scales far past a single RwLock<HashMap> and edges out DashMap in an async benchmark. | C | ✅ Holds up |
| [**evmap (left-right eventually consistent map)**](concurrent-maps/jonhoo-evmap.md) | Eventually consistent multi-value map built on left-right; lock-free reads that scale, at the cost of slow, batched writes. | A | 🟡 Holds up in part |
| [**flurry (port of Java's ConcurrentHashMap)**](concurrent-maps/jonhoo-flurry.md) | Rust port of Java's ConcurrentHashMap; scales on reads but has memory and write-throughput problems its author acknowledges. | A | 🟡 Holds up in part |
| [**scc (scalable concurrent HashMap)**](concurrent-maps/wvwwvwwv-scalable-concurrent-containers.md) | Concurrent HashMap with sync and async APIs; edges past DashMap only at high thread counts and runs at about half its speed on one thread. | A | 🟡 Holds up in part |
| [**chashmap (bucket-locked concurrent HashMap)**](concurrent-maps/gitlab-redox-os-org-redox-os-chashmap.md) | Concurrent HashMap with a reader-writer lock per bucket: about 6x to 7x the throughput of RwLock<HashMap> under write-heavy contention, but well behind DashMap. | B | 🟡 Holds up in part |
| [**concache (lock-free concurrent hash map)**](concurrent-maps/saligrama-concache.md) | 2018 MIT PRIMES lock-free hash map, 7-18x faster than a 2019 RwLock<HashMap> but matched or beaten by ccl/dashmap in its own log. | C | 🟡 Holds up in part |
| [**Congee (concurrent adaptive radix tree, ART-OLC)**](concurrent-maps/xiangpenghao-congee.md) | Concurrent adaptive radix tree for 8-byte keys with optimistic lock coupling; ordered range scans, and point throughput that trails DashMap until very high thread counts in its own charts. | D | 🟡 Holds up in part |
| [**flashmap (single-writer, eventually consistent concurrent map)**](concurrent-maps/cassy343-flashmap.md) | evmap-style left-right concurrent hash map with near Arc<HashMap>-cost reads that out-scales dashmap on almost read-only workloads and falls well behind it once writes are more than occasional. | D | 🟡 Holds up in part |
| [**Lariv (Linked Atomic Random Insert Vector)**](concurrent-maps/alonely0-lariv.md) | Lock-free growable ring-buffer vector for short-lived shared entries, shown in chart images beating DashMap on 4 KB elements, in a comparison its author calls not apples to apples. | D | 🟡 Holds up in part |
| [**node-replication (NUMA-replicated data structures)**](concurrent-maps/vmware-node-replication.md) | Turns a sequential data structure into a NUMA-aware concurrent one by replicating it per node behind an operation log; charts show big wins on a 4-socket box. | D | 🟡 Holds up in part |
| [**papaya (lock-free read-optimized hash map)**](concurrent-maps/ibraheemdev-papaya.md) | Lock-free concurrent hash table where reads never block; aimed at read-heavy workloads and predictable latency. | D | 🟡 Holds up in part |
| [**sharded (lock-sharded concurrent HashMap)**](concurrent-maps/nkconnor-sharded.md) | Small lock-per-shard HashMap; its only performance evidence is bustle charts in which DashMap was left on SipHash while sharded used ahash. | D | 🟡 Holds up in part |

## [Bloom filters and sketches](probabilistic-filters/README.md)

**The default:** The bloomfilter crate (and hyperloglogplus for cardinality estimation).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cardinality-estimator (Cloudflare HyperLogLog++)**](probabilistic-filters/cloudflare-cardinality-estimator.md) | Cloudflare's HyperLogLog++ with exact small-set modes; far faster estimates and far less heap than hyperloglogplus, with amadeus-streaming close or ahead at mid sizes. | A | ✅ Holds up |
| [**uddsketch-rs (UDDSketch quantile sketch)**](probabilistic-filters/v0y4g3r-uddsketch-rs.md) | UDDSketch quantile sketch with batch ingestion; 5.7x (scalar) to 7.9x (SIMD) faster than TimescaleDB Toolkit's uddsketch at 1K-8K values per batch. | A | ✅ Holds up |
| [**ddsketchy (DDSketch quantile sketch)**](probabilistic-filters/pmcgleenon-ddsketchy.md) | DDSketch quantile sketch bit-exact with Datadog's mapping; merges 7.2x and queries up to 14x faster than sketches-ddsketch on the author's EC2 run. | C | ✅ Holds up |
| [**fastDigest (t-digest quantile sketches, Python package)**](probabilistic-filters/moritzmucha-fastdigest.md) | A Rust t-digest for Python; builds a 1M-value digest and estimates the median 480x faster than the pure-Python tdigest package and 3.3x faster than pytdigest. | C | ✅ Holds up |
| [**quantogram (streaming quantiles with log-sized histogram bins)**](probabilistic-filters/paulchernoch-quantogram.md) | Histogram-based streaming quantile estimator with a relative-error bound that queries about 30x faster than the quantiles crate's CKMS at 50,000 samples on the author's benchmark. | C | ✅ Holds up |
| [**rBloom (Bloom filter, Python package)**](probabilistic-filters/kenanhanke-rbloom.md) | A set-like Bloom filter in Rust for Python; 16-63x faster than pure-Python pybloom3 and bloom-filter2 and 1.8x faster than C-based pybloomfiltermmap3 in its own benchmark. | C | ✅ Holds up |
| [**zw-fast-quantile (Zhang-Wang epsilon-approximate quantiles, against GK01 in the quantiles crate)**](probabilistic-filters/mno2-zw-fast-quantile.md) | Zhang-Wang streaming quantile summaries: 5x faster inserts than Greenwald-Khanna from the quantiles crate, same query speed. | C | ✅ Holds up |
| [**ofilter (Bloom filters, including thread-safe and streaming)**](probabilistic-filters/gitlab-com-liberecofr-ofilter.md) | Bloom filter crate with thread-safe and streaming (aging) variants, about 2.9x faster than bloomfilter 1.0 per insert-and-check in a one-off snapshot. | C | 🟡 Holds up in part |
| [**quickbloom**](probabilistic-filters/rasesh2005-quickbloom.md) | Bloom filter with cache-line-blocked and lock-free atomic variants; reports inserts about 25% faster than fastbloom 0.9, without publishing the comparison code. | C | 🟡 Holds up in part |
| [**fastbloom (single-hash Bloom filter)**](probabilistic-filters/tomtomwombat-fastbloom.md) | Bloom filter that derives every bit index from one hash of the item; charted 2-20x faster than bloomfilter, but with a faster hasher than the crates it beats. | D | 🟡 Holds up in part |
| [**hyperloglockless (HyperLogLog with O(1) count and atomic registers)**](probabilistic-filters/tomtomwombat-hyperloglockless.md) | HyperLogLog with a cached O(1) count and a lock-free atomic variant; claims 5x faster and ~100x more accurate sparse mode than hyperloglogplus, in charts only. | D | 🟡 Holds up in part |
| [**flowerbloom (Bloom filter)**](probabilistic-filters/rauljordan-flowerbloom.md) | Small Bloom filter crate whose README claims a 250x win over bloomfilter; its own benchmark code shows the labels swapped, so the slow figure is flowerbloom. | C | ❌ Doesn't hold up |

## [Priority queues](priority-queues/README.md)

**The default:** std::collections::BinaryHeap.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**winner_tree (tournament tree for k-way merge, against BinaryHeap)**](priority-queues/v0y4g3r-winner-tree.md) | Fixed-capacity tournament tree extracted from GreptimeDB that beat BinaryHeap in all 32 k-way merge configurations measured: 1.6x-2.5x with interleaved streams, 1.02x-1.49x with clustered ones. | C | ✅ Holds up |
| [**pheap (pairing heap with decrease-key)**](priority-queues/1crcbl-pheap-rs.md) | Pairing heap with a built-in Dijkstra that beat hash-indexed priority-queue crates on insert/pop and pathfinding on road graphs, but is 8-10x slower when priorities change. | C | 🟡 Holds up in part |
| [**priority-queue (heap with change_priority)**](priority-queues/garro95-priority-queue.md) | Indexed heap that can change an item's priority in place; 15 ns vs 190 µs for rebuilding a 100,000-entry BinaryHeap, but slower than std at push and pop. | C | 🟡 Holds up in part |
| [**radix-heap (monotone priority queue)**](priority-queues/mpdn-radix-heap.md) | Monotone priority queue for Dijkstra and A*; 2x faster than BinaryHeap on the author's A* search and 5.2x on a best-case push/pop loop. | C | 🟡 Holds up in part |
| [**orx-priority-queue (d-ary heaps with decrease-key)**](priority-queues/orxfun-orx-priority-queue.md) | Generic d-ary heaps with optional decrease-key; the 4-ary heap ran about 1.34x faster than BinaryHeap in a chart-only, not like-for-like author benchmark. | D | 🟡 Holds up in part |
| [**priq (array-backed min/max heap with PartialOrd scores)**](priority-queues/bexxmodd-priq.md) | Min/max heap that accepts PartialOrd scores such as f64; its comparison with BinaryHeap pits a min-heap's best-case input against a max-heap's worst case. | C | ❌ Doesn't hold up |
| [**sharded-timing-wheel (hierarchical timer wheel, against a BinaryHeap timer queue)**](priority-queues/ankurrathore-sharded-timing-wheel.md) | Hierarchical timing wheel whose 1,700x cancel win is against a heap that is cloned and rebuilt per cancel; it inserts 3.7x slower than BinaryHeap. | C | ❌ Doesn't hold up |
| [**mywheel-rs (Dllist, BPQueue, RepeatArray and other special-purpose structures)**](priority-queues/luk036-mywheel-rs.md) | Bucket priority queue and list helpers whose 10-50x speedup claims are unmeasured ranges. | D | ❌ Doesn't hold up |

## [Bitsets and bit vectors](bitsets/README.md)

**The default:** fixedbitset, or bit-vec/bit-set.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bittyset**](bitsets/arucil-bittyset.md) | BitSet that inserted and removed about 3x faster than the bit-set crate in a 2020 benchmark. | C | 🟡 Holds up in part |
| [**bitvec_simd (SIMD bit vector)**](bitsets/gccfeli-bitvec-simd.md) | Bit vector stored as 256-bit SIMD lanes; 4.1x faster than bit-vec on one AND benchmark from 2022, and 1280x faster than a slow bitvec 1.0.0 path. | C | 🟡 Holds up in part |
| [**bitvector (bitset with set operators)**](bitsets/zhaihj-bitvector.md) | Small Vec<u64> bitset with set operators; its README beats std's HashSet and BTreeSet about 5x on tiny sets but never compares other bitset crates. | C | 🟡 Holds up in part |
| [**smol_bitmap (inline-storage bitmap, against bitvec)**](bitsets/can1357-smol-bitmap.md) | 16-byte bitmap that keeps up to 127 bits inline: 2-6x faster than bitvec for small sets and on iteration, slightly slower at random access on larger ones. | C | 🟡 Holds up in part |

## [Space-efficient optional values](optional-values/README.md)

**The default:** std Option<T> (niche-optimized for bool, char, references, Box and NonZero*).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**optional (OptionBool and Optioned<T>)**](optional-values/llogiq-optional.md) | OptionBool and Optioned<T>, space-saving stand-ins for Option; the compiler now packs Option<bool> into one byte itself, and the 2016 speed numbers are mixed. | C | ❌ Doesn't hold up |

## [Succinct data structures (rank/select, wavelet trees)](succinct-data-structures/README.md)

**The default:** sdsl-lite (C++) or the sucds crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qwt (Quad Wavelet Tree)**](succinct-data-structures/rossanoventurini-qwt.md) | Rust wavelet tree on a 4-ary layout that halves cache misses, answering access, rank and select about 2x faster than sdsl-lite and sucds in less space. | A | ✅ Holds up |
| [**rsdict (compressed rank/select bitmap)**](succinct-data-structures/sujayakar-rsdict.md) | Compressed rank/select bitmap after Navarro and Providel; much faster select than binary search over succinct's Rank9 (29.9 us vs 255.8 us per 1,000 queries), with rank between Jacobson and Rank9. | A | ✅ Holds up |
| [**fcsd (front-coded string dictionary)**](succinct-data-structures/kampersanda-fcsd.md) | Front-coded, bucketed string dictionary with ID-to-key decoding; builds about 10x faster than an fst Map and iterates faster at similar size, but looks keys up 1.5-2x slower. | A | 🟡 Holds up in part |

## [Persistent collections](persistent-collections/README.md)

**The default:** im / im-rc 15.1 (or imbl, its maintained fork).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**im_ternary_tree (TernaryTreeList persistent sequence)**](persistent-collections/calcit-lang-ternary-tree-rs.md) | Persistent 2-3 ternary tree list with finger-tree-style shallow ends; 1.4-3.2x faster than rpds' persistent vector at bulk build and tail push/pop, up to 33x slower at random reads. | A | 🟡 Holds up in part |
| [**imbl (maintained fork of the im persistent collections)**](persistent-collections/jneem-imbl.md) | Maintained fork of im; its HashMap is 1.4x-5.6x faster than im's, but its OrdMap only wins on clone-then-mutate and std still beats both when nothing is shared. | A | 🟡 Holds up in part |
| [**perennial (im-compatible persistent collections)**](persistent-collections/avarok-cybersecurity-perennial.md) | im-compatible persistent collections with an RRB Vector; concatenates 28.7x faster than imbl, but its HashMap inserts, lookups and removes are slower than imbl's. | A | 🟡 Holds up in part |
| [**fral (functional random-access lists)**](persistent-collections/lucasem-fral.md) | Okasaki's purely functional random-access list (O(1) cons, O(log n) get); in 2018 it beat im 10's Vector at the front but lost on lookups, and im has since replaced that Vector. | C | 🟡 Holds up in part |
| [**vart**](persistent-collections/surrealdb-vart.md) | SurrealDB's versioned adaptive radix trie: point reads about 2x faster than BTreeMap and 1.6x faster than imbl::OrdMap, but slower inserts and range scans. | C | 🟡 Holds up in part |

## [Entity component systems](ecs/README.md)

**The default:** bevy_ecs (used standalone or through Bevy).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hecs (archetypal ECS library)**](ecs/ralith-hecs.md) | Minimal archetypal ECS world; 1.1x-7.9x faster than bevy_ecs on construction, entity operations, random access and iteration in a 2026 suite, but slower on most fragmented queries. | B | 🟡 Holds up in part |
| [**shipyard (sparse-set ECS)**](ecs/leudz-shipyard.md) | Sparse-set ECS; 3x faster add/remove and 8x faster fragmented iteration than bevy_ecs in a 2026 suite, but 1.8x slower plain iteration and far slower multi-component fragmented queries. | B | 🟡 Holds up in part |
| [**specs (parallel ECS with bitset joins)**](ecs/slide-rs-specs.md) | Parallel ECS with per-component storages joined by hierarchical bitsets; 15x faster add/remove than bevy_ecs 0.5 in 2021, but slower at insert, iteration and scheduling, and unmeasured since. | B | 🟡 Holds up in part |
| [**legion (archetypal ECS)**](ecs/amethyst-legion.md) | Archetypal ECS with a parallel system scheduler; 1.7x-3.5x faster than bevy_ecs 0.5 on insert, iteration and scheduling in 2021, but unmaintained since and never measured against a current bevy_ecs. | C | 🟡 Holds up in part |
