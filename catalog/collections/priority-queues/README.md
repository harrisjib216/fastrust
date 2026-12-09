# Priority queues

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** std::collections::BinaryHeap.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**winner_tree (tournament tree for k-way merge, against BinaryHeap)**](v0y4g3r-winner-tree.md) | Fixed-capacity tournament tree extracted from GreptimeDB that beat BinaryHeap in all 32 k-way merge configurations measured: 1.6x-2.5x with interleaved streams, 1.02x-1.49x with clustered ones. | C | ✅ Holds up |
| [**pheap (pairing heap with decrease-key)**](1crcbl-pheap-rs.md) | Pairing heap with a built-in Dijkstra that beat hash-indexed priority-queue crates on insert/pop and pathfinding on road graphs, but is 8-10x slower when priorities change. | C | 🟡 Holds up in part |
| [**priority-queue (heap with change_priority)**](garro95-priority-queue.md) | Indexed heap that can change an item's priority in place; 15 ns vs 190 µs for rebuilding a 100,000-entry BinaryHeap, but slower than std at push and pop. | C | 🟡 Holds up in part |
| [**radix-heap (monotone priority queue)**](mpdn-radix-heap.md) | Monotone priority queue for Dijkstra and A*; 2x faster than BinaryHeap on the author's A* search and 5.2x on a best-case push/pop loop. | C | 🟡 Holds up in part |
| [**orx-priority-queue (d-ary heaps with decrease-key)**](orxfun-orx-priority-queue.md) | Generic d-ary heaps with optional decrease-key; the 4-ary heap ran about 1.34x faster than BinaryHeap in a chart-only, not like-for-like author benchmark. | D | 🟡 Holds up in part |
| [**priq (array-backed min/max heap with PartialOrd scores)**](bexxmodd-priq.md) | Min/max heap that accepts PartialOrd scores such as f64; its comparison with BinaryHeap pits a min-heap's best-case input against a max-heap's worst case. | C | ❌ Doesn't hold up |
| [**sharded-timing-wheel (hierarchical timer wheel, against a BinaryHeap timer queue)**](ankurrathore-sharded-timing-wheel.md) | Hierarchical timing wheel whose 1,700x cancel win is against a heap that is cloned and rebuilt per cancel; it inserts 3.7x slower than BinaryHeap. | C | ❌ Doesn't hold up |
| [**mywheel-rs (Dllist, BPQueue, RepeatArray and other special-purpose structures)**](luk036-mywheel-rs.md) | Bucket priority queue and list helpers whose 10-50x speedup claims are unmeasured ranges. | D | ❌ Doesn't hold up |
