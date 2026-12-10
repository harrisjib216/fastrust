# radix-heap (monotone priority queue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Monotone priority queue for Dijkstra and A*; 2x faster than BinaryHeap on the author's A* search and 5.2x on a best-case push/pop loop.

| | |
|---|---|
| **Beats** | std::collections::BinaryHeap (Rust of late 2021; version not stated) |
| **Claimed result** | Criterion means, radix heap vs BinaryHeap: A* search 2.6622 µs vs 5.3762 µs; push/pop loop 97.784 µs vs 507.44 µs (2.0x and 5.2x, ratios derived from page data). |
| **Workload** | astar: one A* search on the den203d map from the 2D Pathfinding Benchmarks (expected path cost 85), keyed by u32 f-cost. pushpop: starting from one i32 key, 10,000 rounds of popping the maximum n and pushing n, n-1, n-2 and n-3, so the heap grows to about 30,000 entries and every key is within 3 of the top. |
| **Metric** | time (Criterion) |
| **Toolchain** | cargo bench (Criterion 0.3.5); rustc not stated |
| **Measured** | 2021-11 |
| **Last commit** | 2022-10-03 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add radix-heap |
| **Links** | [repository](https://github.com/mpdn/radix-heap) · [documentation](https://docs.rs/radix-heap) · [benchmark](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md) |

## Verdict

The author's Criterion run has the radix heap 2.0x faster than BinaryHeap on an A* search and 5.2x faster on a push/pop loop. The 5.2x comes from the radix heap's best case, where every pushed key is within 3 of the last popped one. The A* run is one short search on one small map. Both numbers come from one 2021 run on an unnamed machine, and only fit monotone workloads.

**Why tier B:** An independent 2026 benchmark by the SimdQuickHeap authors (EPYC 9684X, radix-heap 0.4.2) measures the same monotone push/pop use against std's BinaryHeap; the author's own 2021 Criterion run names no machine or toolchain.

## Use it when

- Dijkstra, A* or event simulation with integer (or ordered-float) keys where each new key is no better than the last one popped
- Searches where new keys stay close to the current top, the case the push/pop loop measures

## Skip it when

- Keys can arrive out of order: the radix heap requires every push to be at most the last popped key and panics otherwise
- You need a general priority queue, peek at arbitrary keys, or decrease-key
- You want a maintained dependency: no release since February 2022

## How it is fast

A radix heap keeps one bucket per bit of the key (33 for u32) and files each pushed key by the highest bit where it differs from the last popped key, so a push is an append to a Vec with no sifting. Pop takes from bucket 0, which holds keys equal to the top; when it is empty, the lowest non-empty bucket is redistributed around its new top key. Each element moves to a lower bucket at most once per bit, so pop cost depends on the gap between keys, not on the heap's size. Equal keys come out last-in-first-out, which acts as tie-breaking in pathfinding.

## What it costs

- Only monotone use: keys must never be pushed above the last popped key.
- Keys need the crate's Radix trait (integers, and floats through ordered-float), not just Ord.
- Popping can redistribute a whole bucket at once, so individual pops have uneven latency.

## Problems with the evidence

- The author's numbers are from November 2021 with no CPU, OS or rustc version.
- The 5.2x push/pop result is the radix heap's best case: each popped key is followed by four pushes within 3 of it, which the README itself says makes pop O(1).
- The A* benchmark is one search taking about 2.7 µs on a single small map, so it says little about large graphs.
- The author's run used the Rust of late 2021; the independent run below used a 2026 toolchain.
- Independent run (2026, SimdQuickHeap authors Breitling, Groot Koerkamp and Williams, who sell a competing priority queue; AMD EPYC 9684X, radix-heap 0.4.2, monotone push+pop pairs on a queue of constant size n of u64 keys): this crate's RadixHeapMap took 44.1, 45.9, 48.5 and 51.1 ns per push+pop at n = 2^10, 2^15, 2^20 and 2^25 against 27.3, 45.8, 104.1 and 439.5 ns for BinaryHeap, so it was 1.6x slower at 1,024 elements, level at 32,768, and 2.1x and 8.6x faster at a million and 33 million (ratios derived from page data).

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-10</summary>

> Here is a summary of the benchmarks from running them on my machine:
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md)

> astar_radix             time:   [2.6594 us 2.6622 us 2.6651 us]
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md)

> astar_binary            time:   [5.3698 us 5.3762 us 5.3827 us]
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md)

> pushpop_radix           time:   [97.601 us 97.784 us 97.987 us]
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md)

> pushpop_binary          time:   [507.28 us 507.44 us 507.60 us]
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md)

> Note that this is independent of the number of elements in the radix heap. This means that for workloads where this difference is bounded by a constant, the radix heap has O(1) pop.
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md)

> Thus any value pushed onto the heap must be less than or equal to the top key.
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/README.md)

> for _ in 0..10000 {             let (n, _) = heap.pop().unwrap();              for i in 0..4 {                 heap.push(n - i, ());             }         }
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/benches/bench.rs)

> let expected_distance = 85;
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/benches/bench.rs)

> criterion = "0.3.5"
>
> — [github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96…](https://github.com/mpdn/radix-heap/blob/8d3ccc17789ca0717b2520bbb19486c2c96f0d04/Cargo.toml)

> In this `MonotoneConstantSize` bench, we first push `n` elements and then measure how long it takes on average to do a pair of push and pop operations.
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> | BinaryHeap             |     27.3 |     45.8 |    104.1 |    439.5 |     13.25 |
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> | RadixHeapMap           |     44.1 |     45.9 |     48.5 |     51.1 |      0.05 |
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> Below you can see the results on an AMD Zen 4 EPYC 9684X for 32-bit and 64-bit data.
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> pub type RadixHeap<T> = radix_heap::RadixHeapMap<Reverse<T>, ()>;
>
> — [github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebf…](https://github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/quickheap-dev/bench/src/impls.rs)

> radix-heap = "0.4.2"
>
> — [github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebf…](https://github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/quickheap-dev/bench/Cargo.toml)

</details>
