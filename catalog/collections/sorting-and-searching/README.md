# Sorting and searching

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** slice::sort, sort_unstable and binary_search.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**std slice::sort (driftsort, Rust 1.81)**](std-slice-sort.md) | Since Rust 1.81, slice::sort is driftsort: about 2.4x faster on random u64 and far faster on inputs with many duplicates. | A | ✅ Holds up |
| [**std slice::sort_unstable (ipnsort, Rust 1.81)**](std-slice-sort-unstable.md) | Since Rust 1.81, slice::sort_unstable is ipnsort: a faster, smaller pdqsort successor with a sorting-network small-sort. | A | ✅ Holds up |
| [**turbosort (radix sort with SIMD sorting networks)**](ampactor-labs-turbosort.md) | Radix sort with SIMD sorting networks for primitive numbers; 1.8x to 2.4x faster than Rust 1.100's sort_unstable on a million random u32, but slower on few distinct values. | A | ✅ Holds up |
| [**voracious_radix_sort (MSD/LSD radix sorts)**](lakwet-voracious-sort.md) | Radix sorts for Rust primitives; 2.x beats Rust 1.100's sort_unstable about 2.6x to 3.7x on random u32 and char and about 30x on u16 at a million keys. | A | ✅ Holds up |
| [**blazing-radix (adaptive hybrid radix sort)**](metacircu1ar-blazing-radix.md) | Adaptive radix sort for integers and f32; about 1.5x to 2.8x faster than Rust 1.100's sort_unstable on a million random u32 and 9x to 22x on u16, slower on skewed duplicates. | A | 🟡 Holds up in part |
| [**radsort (stable LSD radix sort by scalar keys)**](jakubvaltar-radsort.md) | Stable LSD radix sort for scalar keys; about 1.8x to 4x faster than Rust 1.100's sort_unstable on random i16 and char, but far slower on sorted, few-valued and bool input. | A | 🟡 Holds up in part |
| [**glidesort (stable hybrid merge/quick sort)**](orlp-glidesort.md) | Stable sort mixing powersort run merging with stable quicksort; its ideas now ship in std's driftsort, which narrows the gap. | D | 🟡 Holds up in part |
