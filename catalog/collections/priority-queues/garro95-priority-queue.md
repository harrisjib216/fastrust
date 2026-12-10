# priority-queue (heap with change_priority)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-3.0-or-later OR MPL-2.0` · 🟡 stale

> Indexed heap that can change an item's priority in place; 15 ns vs 190 µs for rebuilding a 100,000-entry BinaryHeap, but slower than std at push and pop.

| | |
|---|---|
| **Beats** | std::collections::BinaryHeap (nightly Rust of November 2022), changing a priority by draining and rebuilding the whole heap |
| **Claimed result** | Change one priority, PriorityQueue vs BinaryHeap rebuilt with drain and collect: 15 ns vs 190,345 ns on the large queue and 15 ns vs 1,694 ns on the small one (11 and 10 ns with FxHash). Slower on push then pop: 31 ns vs 4 ns on an empty queue and 84 ns vs 71 ns on the large queue; DoublePriorityQueue 31 and 107 ns. That is about 12,700x and 113x faster at changing a priority and 7.8x and 1.18x slower at push and pop (derived from page data). |
| **Workload** | libtest #[bench] loops on (usize, i32) items: push one item and pop it, on an empty queue and on a large queue pre-filled with 100,000 items; change_priority_by halving the priority of item 50,000 in the large queue, or of item 500 in a small queue of 1,000 items. For BinaryHeap, the priority change drains the heap, edits the entry and collects a new heap. |
| **Metric** | time per iteration (ns) |
| **Hardware** | AMD Ryzen 9 3900X |
| **Toolchain** | nightly rustc with cargo bench --features benchmarks (libtest #[bench]); version not stated |
| **Measured** | 2022-11-11 |
| **Last commit** | 2025-10-15 |
| **Platforms** | All Rust targets; no_std with alloc |
| **Install** | cargo add priority-queue |
| **Links** | [repository](https://github.com/garro95/priority-queue) · [documentation](https://docs.rs/priority-queue) · [benchmark](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md) |

## Verdict

The crate is only faster at changing an item's priority, which BinaryHeap cannot do: 15 ns against 190,345 ns for draining and rebuilding a 100,000-entry std heap. That baseline is the slowest way to do it with std; the common workaround of pushing a duplicate and skipping stale entries on pop was not measured. On plain push and pop the author's own table has BinaryHeap faster, 4 ns vs 31 ns on an empty queue and 71 vs 84 ns at 100,000 entries, and the README says the crate is generally slightly slower.

**Why tier C:** First-party libtest benchmarks with public code and the CPU named (Ryzen 9 3900X), but no rustc version, OS or flags, and no independent run against BinaryHeap.

## Use it when

- Algorithms that need decrease-key or arbitrary priority updates, such as Dijkstra or Prim with in-place updates, schedulers, or LRU-style aging
- You need to look up, remove or update items by key while they sit in the queue
- You need both pop_min and pop_max (DoublePriorityQueue)

## Skip it when

- Plain push and pop: BinaryHeap was faster in the crate's own table (4 ns vs 31 ns, 71 vs 84 ns)
- Lazy deletion (push a duplicate, skip stale entries when popped) works for your algorithm; it was not benchmarked and needs no hash map
- Item ids are dense integers; an index-based heap such as orx-priority-queue's DaryHeapOfIndices avoids hashing

## How it is fast

Items and priorities live in an IndexMap, and the heap is an array of indexes into it with a reverse map from item to heap position. change_priority finds an item's heap slot by hashing the item, rewrites the priority and sifts that one slot up or down, an O(log n) operation; std's BinaryHeap has no handle to an entry, so changing one means rebuilding the heap. Every push and pop pays for the hash map and the extra indirection, which is why plain push and pop are slower than std's.

## What it costs

- Items must be Hash + Eq, and each one carries an IndexMap entry plus slots in two index arrays (the heap and its reverse map), so memory per item is higher than in a plain BinaryHeap.
- Uses std's SipHash by default; the README's faster FxHash option gives up HashDoS resistance.
- Licensed LGPL-3.0-or-later or MPL-2.0, not MIT/Apache.

## Problems with the evidence

- The headline gap compares an O(log n) update with draining and rebuilding the whole std heap, the slowest way to do it with BinaryHeap.
- First-party numbers from November 2022 on one CPU, with no rustc version; no independent run against BinaryHeap was found.
- The std change-priority benchmark orders entries by item index only, so the priority edit does not even move the entry; the time is all rebuild.
- The crate's change-priority benchmarks halve the same item's priority on every iteration, so after about 16 iterations it is 0 and the update no longer moves anything in the heap: the 15 ns is mostly a hash lookup.
- Push-then-pop on an empty queue is a microbenchmark of a few nanoseconds.
- Independent but not against BinaryHeap: the README of pheap 0.3.0 (June 2021, a competing pairing-heap crate) ran criterion on a Ryzen 7 3800X with priority-queue 1.1.1; on 500,500 inserts and pops priority-queue took 116.84 ms against 20.37 ms for pheap and 111.30 ms for keyed_priority_queue, while with a priority update after every insert it took 0.171 s against pheap's 1.399 s, so its hash-indexed updates pay off only when priorities change.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> Some benchmarks have been run to compare the performances of this priority queue to the standard BinaryHeap, also using the FxHash hasher. On a Ryzen 9 3900X, the benchmarks produced the following results:
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> test benchmarks::priority_change_on_large_queue            ... bench:          15 ns/iter (+/- 0) test benchmarks::priority_change_on_large_queue_fx         ... bench:          11 ns/iter (+/- 0) test benchmarks::priority_change_on_large_queue_std        ... bench:     190,345 ns/iter (+/- 4,976)
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> test benchmarks::priority_change_on_small_queue            ... bench:          15 ns/iter (+/- 0) test benchmarks::priority_change_on_small_queue_fx         ... bench:          10 ns/iter (+/- 0) test benchmarks::priority_change_on_small_queue_std        ... bench:       1,694 ns/iter (+/- 21)
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> test benchmarks::push_and_pop                              ... bench:          31 ns/iter (+/- 0) test benchmarks::push_and_pop_double                       ... bench:          31 ns/iter (+/- 0)
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> test benchmarks::push_and_pop_on_large_double_queue        ... bench:         107 ns/iter (+/- 2)
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> test benchmarks::push_and_pop_on_large_queue               ... bench:          84 ns/iter (+/- 1)
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> test benchmarks::push_and_pop_on_large_queue_std           ... bench:          71 ns/iter (+/- 1) test benchmarks::push_and_pop_std                          ... bench:           4 ns/iter (+/- 0)
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> pq = pq.drain().map(|Entry(i, p)| {
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> The interpretation of the benchmarks is that the data structures provided by this crate is generally slightly slower than the standard Binary Heap.
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> Attention: FxHash does not offer any protection for dos attacks.
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/README.md)

> fn cmp(&self, other: &Self) -> std::cmp::Ordering {                 self.0.cmp(&other.0)             }
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/benches/priority_queue.rs)

> pq.change_priority_by(&50_000, |p| *p = *p / 2);
>
> — [github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49…](https://github.com/garro95/priority-queue/blob/95499ebb38f221be34ad343acc49f10c2807f9bc/benches/priority_queue.rs)

> |  | Pairing heap<br>(this crate)  | Addressable pairing heap | Pairing heap <br>(Apasel422) | Priority queue | Keyed priority queue
>
> — [docs.rs/crate/pheap/0.3.0/source/README.md](https://docs.rs/crate/pheap/0.3.0/source/README.md)

> > Each implementation is tasked to execute 1000 insertions / 0 deletes, then 999 insertions / 1 deletes (remove the top element), until the number of deletes is 1000. This means each implementation has to execute 500_500 insertions and 500_500 deletions.
>
> — [docs.rs/crate/pheap/0.3.0/source/README.md](https://docs.rs/crate/pheap/0.3.0/source/README.md)

> |Average time<br>(milliseconds)|20.37|56.6|24.18|116.84|111.30|
>
> — [docs.rs/crate/pheap/0.3.0/source/README.md](https://docs.rs/crate/pheap/0.3.0/source/README.md)

> > Each implementation is tasked to execute 1000 insertions / 1000 priority update / 0 deletes, then 999 insertions / 999 priority updates | 1 deletes (remove the top element), until the number of deletes is 1000.
>
> — [docs.rs/crate/pheap/0.3.0/source/README.md](https://docs.rs/crate/pheap/0.3.0/source/README.md)

> |Average time<br>(seconds)|1.399|No implementation|No implementation|0.171|0.142|
>
> — [docs.rs/crate/pheap/0.3.0/source/README.md](https://docs.rs/crate/pheap/0.3.0/source/README.md)

> > CPU: AMD® Ryzen 7 3800x 8-core processor
>
> — [docs.rs/crate/pheap/0.3.0/source/README.md](https://docs.rs/crate/pheap/0.3.0/source/README.md)

> priority-queue = "1.1.1"
>
> — [docs.rs/crate/pheap/0.3.0/source/Cargo.toml.orig](https://docs.rs/crate/pheap/0.3.0/source/Cargo.toml.orig)

</details>
