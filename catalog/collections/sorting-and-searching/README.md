# Sorting and searching

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** slice::sort, sort_unstable and binary_search.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**std slice::sort (driftsort, Rust 1.81)**](std-slice-sort.md) | Since Rust 1.81, slice::sort is driftsort: about 2.4x faster on random u64 and far faster on inputs with many duplicates. | A | ✅ Holds up |
| [**std slice::sort_unstable (ipnsort, Rust 1.81)**](std-slice-sort-unstable.md) | Since Rust 1.81, slice::sort_unstable is ipnsort: a faster, smaller pdqsort successor with a sorting-network small-sort. | A | ✅ Holds up |
| [**turbosort (radix sort with SIMD sorting networks)**](ampactor-labs-turbosort.md) | Radix sort with SIMD sorting networks for primitive numbers; 1.8x to 2.4x faster than Rust 1.100's sort_unstable on a million random u32, but slower on few distinct values. | A | ✅ Holds up |
| [**voracious_radix_sort (MSD/LSD radix sorts)**](lakwet-voracious-sort.md) | Radix sorts for Rust primitives; 2.x beats Rust 1.100's sort_unstable about 2.6x to 3.7x on random u32 and char and about 30x on u16 at a million keys. | A | ✅ Holds up |
| [**i_key_sort (iKeySort bin sort)**](ishape-rust-ikeysort.md) | Single-pass bin sort keyed by an extracted integer; 1.2x to 3.1x faster than std sort_unstable on the author's segment-sorting runs. | C | ✅ Holds up |
| [**libsais (Rust bindings to the libsais suffix array library)**](feldroop-libsais-rs.md) | Safe Rust wrapper around Ilya Grebnov's C libsais; 4.4x faster than the suffix crate single-threaded, and 13x with 8 threads, on a 2 GB genome. | C | ✅ Holds up |
| [**std slice::binary_search with conditional moves and a fixed loop count (Rust 1.76 and 1.82)**](std-slice-binary-search.md) | Since Rust 1.76 std's binary_search updates its bounds with conditional moves instead of branches: about 2x faster on cache-resident slices, 30% on 1M elements. | C | ✅ Holds up |
| [**blazing-radix (adaptive hybrid radix sort)**](metacircu1ar-blazing-radix.md) | Adaptive radix sort for integers and f32; about 1.5x to 2.8x faster than Rust 1.100's sort_unstable on a million random u32 and 9x to 22x on u16, slower on skewed duplicates. | A | 🟡 Holds up in part |
| [**divsufsort-rs (pure-Rust libdivsufsort port, against the C library)**](hirosassa-divsufsort-rs.md) | Faithful pure-Rust libdivsufsort with optional rayon parallelism: 1.3-1.9x faster than single-threaded C on 16 threads, but about 1.2x slower than C on one thread. | A | 🟡 Holds up in part |
| [**pgm-extra (PGM learned index)**](itsfoxstudio-pgm-extra-rs.md) | PGM learned index with BTreeSet/BTreeMap-like wrappers; 1.3x to 1.7x faster lookups than BTreeSet with a third of the memory, but about 2x slower than binary search on the same sorted keys. | A | 🟡 Holds up in part |
| [**radsort (stable LSD radix sort by scalar keys)**](jakubvaltar-radsort.md) | Stable LSD radix sort for scalar keys; about 1.8x to 4x faster than Rust 1.100's sort_unstable on random i16 and char, but far slower on sorted, few-valued and bool input. | A | 🟡 Holds up in part |
| [**afsort (American flag sort for strings)**](antonha-afsort.md) | American flag (in-place MSD radix) sort for strings and bytes; about 1.4x faster than 2017's sort_unstable on random words, slower on sorted input and most integers. | C | 🟡 Holds up in part |
| [**crumsort-rs (parallel crumsort port)**](google-crumsort-rs.md) | Parallel Rust port of crumsort for Copy integer types; 20-76% more throughput than rayon's par_sort_unstable on uniform random u32 and u64 on an M1 Pro. | C | 🟡 Holds up in part |
| [**dmsort (drop-merge sort for nearly sorted data)**](emilk-drop-merge-sort.md) | Adaptive unstable sort for nearly sorted data: 2-5x faster than std's 2017 sorts with over 80% of elements in order, unmeasured against today's std sorts. | C | 🟡 Holds up in part |
| [**is_sorted (SIMD is_sorted for iterators)**](gnzlbg-is-sorted.md) | 2019 nightly-only SIMD is_sorted: 1.5-10x over a scalar loop on small types, nothing on 64-bit integers; std has had slice::is_sorted since Rust 1.82. | C | 🟡 Holds up in part |
| [**lazysort (lazily sorted iterators)**](benashford-rust-lazysort.md) | Iterator adaptor that sorts lazily with a depth-first quicksort, so taking the first k of n items skips most of the sort; slower than slice::sort for a full sort. | C | 🟡 Holds up in part |
| [**partial_sort (C++ std::partial_sort for slices)**](sundy-li-partial-sort.md) | Heap-based partial sort for slices: 12x faster than a full sort_unstable for the top 20 of 10,000, but slower than a full sort from about the top 20%. | C | 🟡 Holds up in part |
| [**radix256_sort (LSD radix sort for u32, against slice::sort)**](tanep3-radix256sort.md) | Byte-wise LSD radix sort for u32: 3.6x faster than stable slice::sort on 100M values, but not compared with sort_unstable. | C | 🟡 Holds up in part |
| [**rdxsort (LSD radix sort)**](crepererum-rdxsort-rs.md) | LSD radix sort for primitive types; 3x to 22x faster than std's 2016 stable sort on 100k narrow keys, but slower than pdqsort on 64-bit keys. | C | 🟡 Holds up in part |
| [**glidesort (stable hybrid merge/quick sort)**](orlp-glidesort.md) | Stable sort mixing powersort run merging with stable quicksort; its ideas now ship in std's driftsort, which narrows the gap. | D | 🟡 Holds up in part |
| [**rust-countingsort**](carlomilanesi-rust-countingsort.md) | A 2016 unsafe counting-sort routine claimed 5x faster than quicksort for 250 numbers, with no published benchmark and no license. | D | 🟡 Holds up in part |
| [**pdqsort (pattern-defeating quicksort crate)**](crates-io-crates-pdqsort.md) | Rust port of pdqsort that beat std's 2017 stable sort by about 1.8x; it became std's sort_unstable in Rust 1.20, since replaced by the faster ipnsort. | C | ❌ Doesn't hold up |
| [**timsort (rust-timsort)**](rustpython-rust-timsort.md) | Port of Python's TimSort; its only benchmarks, from 2015, beat std's sort only on already-sorted input, and std has since adopted run detection itself. | C | ❌ Doesn't hold up |
