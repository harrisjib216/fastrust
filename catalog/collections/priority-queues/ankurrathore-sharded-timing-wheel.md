# sharded-timing-wheel (hierarchical timer wheel, against a BinaryHeap timer queue)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟡 stale

> Hierarchical timing wheel whose 1,700x cancel win is against a heap that is cloned and rebuilt per cancel; it inserts 3.7x slower than BinaryHeap.

| | |
|---|---|
| **Beats** | std::collections::BinaryHeap<Reverse<u64>> used as a timer queue, with cancellation by cloning, scanning and rebuilding the heap |
| **Claimed result** | Insert 1,000,000 random deadlines: BinaryHeap 15.3 ms vs wheel 57.0 ms (~3.7x slower). Cancel 10,000: heap 51.6 ms vs wheel 0.029 ms (1,700x FASTER, against a clone-scan-rebuild heap cancel) |
| **Workload** | Inserting 1M timers with random deadlines; cancelling 10,000 timers by handle |
| **Metric** | time per batch (Criterion) |
| **Last commit** | 2026-03-06 |
| **Platforms** | Any Rust target (edition 2024); not on crates.io |
| **Install** | git dependency: sharded-timing-wheel = { git = "https://github.com/AnkurRathore/sharded-timing-wheel" } |
| **Links** | [repository](https://github.com/AnkurRathore/sharded-timing-wheel) · [benchmark](https://github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6a09d4803fe16038e8ce3180/README.md) |

## Verdict

The 1,700x cancellation figure comes from a heap baseline that, for every single cancel, clones the whole heap into a Vec, scans it, removes the entry and rebuilds the heap, so each cancel costs several O(N) passes; timer heaps in practice cancel lazily (flag the entry and skip it on pop) or keep an index for O(log N) removal. On the one operation measured fairly, inserting 1M random deadlines, the wheel took 57.0 ms against 15.3 ms for BinaryHeap (about 3.7x slower). The crate is not published on crates.io.

**Why tier C:** First-party Criterion benchmarks in the repository, but no hardware or toolchain is stated and the cancellation baseline is a deliberately naive helper.

## Use it when

- Studying a Varghese and Lauck hierarchical wheel with a slab-backed layout

## Skip it when

- Production timers: use tokio's timer wheel or a heap with lazy cancellation
- Insert-heavy workloads, where BinaryHeap measured about 3.7x faster

## How it is fast

Timers live in a slab with an intrusive free list and are hashed into four 64-slot wheels, so cancellation unlinks a node by its slab index in constant time instead of searching a heap.

## What it costs

- Insertion is slower than BinaryHeap because of scattered slab writes

## Problems with the evidence

- The heap cancellation baseline clones and rebuilds the heap on every cancel
- Cancellation measured at N = 10,000 only

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | **Insert** | 1,000,000 | **15.3 ms** | 57.0 ms | (Slower, see analysis below) | | **Cancel** | 10,000 | 51.6 ms | **0.029 ms** | **1,700x FASTER** 🚀 |
>
> — [github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6…](https://github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6a09d4803fe16038e8ce3180/README.md)

> *Verdict:* Accept slower insertion (~3.7x slower) to gain massive cancellation speed.
>
> — [github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6…](https://github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6a09d4803fe16038e8ce3180/README.md)

> The **Heap** requires an $O(N)$ linear scan to find a task to cancel.
>
> — [github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6…](https://github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6a09d4803fe16038e8ce3180/README.md)

> fn heap_cancel(heap: &mut BinaryHeap<Reverse<u64>>, target: u64) {     let mut vec = heap.clone().into_vec();     if let Some(pos) = vec.iter().position(|x| x.0 == target) {         vec.remove(pos);     }     *heap = BinaryHeap::from(vec); }
>
> — [github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6…](https://github.com/AnkurRathore/sharded-timing-wheel/blob/7c3b54ca6e0c40ae6a09d4803fe16038e8ce3180/benches/wheel_benchmark.rs)

</details>
