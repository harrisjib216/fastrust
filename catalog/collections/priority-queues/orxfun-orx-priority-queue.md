# orx-priority-queue (d-ary heaps with decrease-key)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Generic d-ary heaps with optional decrease-key; the 4-ary heap ran about 1.34x faster than BinaryHeap in a chart-only, not like-for-like author benchmark.

| | |
|---|---|
| **Beats** | std::collections::BinaryHeap<(N, K)> (Rust of August 2024; version not stated), and priority_queue::PriorityQueue for decrease-key |
| **Claimed result** | No numbers in text; the README says D=4 outperforms D=2 and that push_then_pop further doubles the performance, on queues kept at an average length of 100000. Values printed in the results image (units not stated), push and pop: std BinaryHeap 11.3870, DaryHeap D=2 11.2580, D=4 8.5139, D=8 10.3360, push_then_pop D=2 6.4492 and D=4 4.6460, priority_queue::PriorityQueue 42.6990, and with decrease_key: BinaryHeapOfIndices 9.3064, QuaternaryHeapOfIndices 6.7305, QuaternaryHeapWithMap 26.5930 vs priority_queue 27.3200, so about 1.34x faster than std for D=4 and 1.01x for D=2 (derived from page data). |
| **Workload** | basic_queue: push 100,000 (node, random u64 key) pairs, pop 80,000, push another 100,000 and pop everything, so the queue averages about 100,000 entries. A second benchmark adds decrease_key_or_push calls; a third replaces push-then-pop pairs with push_then_pop. |
| **Metric** | time per run (Criterion; units not shown in the image) |
| **Toolchain** | cargo bench (Criterion 0.5); rustc not stated |
| **Measured** | 2024-08-29 |
| **Last commit** | 2026-08-28 |
| **Platforms** | All Rust targets; no_std with alloc |
| **Install** | cargo add orx-priority-queue |
| **Links** | [repository](https://github.com/orxfun/orx-priority-queue) · [documentation](https://docs.rs/orx-priority-queue) · [benchmark](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md) |

## Verdict

In the author's results image, the 4-ary heap runs a push/pop workload about 1.34x faster than std's BinaryHeap, and the binary variant matches std. But the std side orders entries by node index rather than by the random key the crate's heaps use, so the two sides do different heap work. The README's doubling claim for push_then_pop compares against a separate push and pop, not against std's peek_mut replace. The large decrease-key wins are against priority-queue's hashed queue, which std cannot do at all.

**Why tier B:** An independent 2026 benchmark by the SimdQuickHeap authors (EPYC 9684X, orx-priority-queue 1.7.0) times the crate's 4-ary and 8-ary heaps against std's BinaryHeap on the same keys; the author's own figures exist only in a unitless PNG.

## Use it when

- Push/pop-heavy priority queues where a different arity is worth benchmarking; the crate lets you pick D
- Dijkstra-style algorithms over dense integer node ids that need decrease-key: DaryHeapOfIndices avoids the hash map priority-queue uses
- Code that should be generic over several queue implementations through the PriorityQueue and PriorityQueueDecKey traits

## Skip it when

- You only need a binary heap: the crate's D=2 heap matched std's in its own chart
- You want push_then_pop's gain: std's BinaryHeap::peek_mut can replace the top and sift down once as well
- You need the exact numbers for a decision: they exist only in an image, from one unnamed machine

## How it is fast

A 4-ary heap is half as deep as a binary heap, so a push sifts up through at most half as many levels; a pop compares four children per level, but they sit next to each other in memory. For power-of-two arities the tree is padded at the front so each node's children start at an aligned index found with shifts. push_then_pop replaces the root and sifts down once instead of doing a separate push and pop. DaryHeapOfIndices tracks each node's heap position in a plain array indexed by node id, so decrease-key needs no hashing.

## What it costs

- A different API from std's BinaryHeap: items are (node, key) pairs ordered by key as a min-heap.
- DaryHeapOfIndices needs node ids from a closed set with a known upper bound and allocates a positions array of that size.
- Higher arities make each pop compare more children; the README found D=8 no better than D=4.

## Problems with the evidence

- Numbers are only in a PNG image (docs/bench_results.PNG), with no units, hardware or toolchain; the image dates from August 2024.
- The std BinaryHeap side is BinaryHeap<(N, K)>, a max-heap ordered by node index first, and nodes are pushed in increasing order, while the crate's heaps are min-heaps on the random key; the two sides do not perform the same sifts.
- push_then_pop is measured against separate push and pop calls only; std's peek_mut replacement was not tried.
- The author's figures are first-party.
- Independent run (2026, SimdQuickHeap authors Breitling, Groot Koerkamp and Williams, who sell a competing priority queue; AMD EPYC 9684X, orx-priority-queue 1.7.0, monotone push+pop pairs on a queue of constant size n of u64 keys, both heaps keyed the same way): the 4-ary DaryHeap took 20.3, 35.3, 64.0 and 348.4 ns per push+pop at n = 2^10, 2^15, 2^20 and 2^25 against 27.3, 45.8, 104.1 and 439.5 ns for std's BinaryHeap, and the 8-ary heap 25.6, 33.2, 73.4 and 297.6 ns, so 1.3x to 1.6x faster for D=4 (ratios derived from page data).

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> It is advantageous to have a parametrized d; as for instance, in the benchmarks defined here, `D=4` outperforms `D=2`.
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md)

> In the first benchmark, we repeatedly call `push` and `pop` operations on a queue while maintaining an average length of 100000:
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md)

> We observe that `BinaryHeap` (`DaryHeap<_, _, 2>`) performs almost the same as the standard binary heap.
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md)

> Experiments on different values of d shows that `QuaternaryHeap` (D=4) outperforms both binary heaps.
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md)

> Further increasing D to 8 does not improve performance.
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md)

> Note that this operation further doubles the performance, and hence, should be used whenever it fits the use case.
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md)

> <img src="https://raw.githubusercontent.com/orxfun/orx-priority-queue/main/docs/bench_results.PNG"
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/README.md)

> impl<N, K> PriorityQueue<N, K> for alloc::collections::BinaryHeap<(N, K)>
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/src/impl_queues/std_binary_heap.rs)

> fn push_then_pop(&mut self, node: N, key: K) -> (N, K) {         alloc::collections::BinaryHeap::push(self, (node, key));         alloc::collections::BinaryHeap::pop(self).expect("queue cannot be empty")
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/src/impl_queues/std_binary_heap.rs)

> for node in 0..n_first {             first_push.push((node, rng.random()));         }
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/benches/basic_queue.rs)

> let treatments = vec![100_000];
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/benches/basic_queue.rs)

> pub(crate) const fn offset<const D: usize>() -> usize {
>
> — [github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3…](https://github.com/orxfun/orx-priority-queue/blob/1caf7b8c5771ef526aefdebe3f97d81e1028c0c5/src/dary/daryheap_const_helpers.rs)

> In this `MonotoneConstantSize` bench, we first push `n` elements and then measure how long it takes on average to do a pair of push and pop operations.
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> | BinaryHeap             |     27.3 |     45.8 |    104.1 |    439.5 |     13.25 |
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> | Orx-8-ary heap         |     25.6 |     33.2 |     73.4 |    297.6 |      8.27 |
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> | Orx-4-ary heap         |     20.3 |     35.3 |     64.0 |    348.4 |      8.03 |
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> Below you can see the results on an AMD Zen 4 EPYC 9684X for 32-bit and 64-bit data.
>
> — [raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec…](https://raw.githubusercontent.com/RagnarGrootKoerkamp/quickheap/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/README.md)

> pub type OrxDaryHeap<T, const N: usize> = orx_priority_queue::DaryHeap<(), T, N>;
>
> — [github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebf…](https://github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/quickheap-dev/bench/src/impls.rs)

> orx-priority-queue = "1.7.0"
>
> — [github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebf…](https://github.com/RagnarGrootKoerkamp/quickheap/blob/2ec22acd8ec1ba02eeebfbf0827c33f0991e8666/quickheap-dev/bench/Cargo.toml)

</details>
