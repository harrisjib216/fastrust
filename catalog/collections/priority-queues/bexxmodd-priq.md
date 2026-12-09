# priq (array-backed min/max heap with PartialOrd scores)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Min/max heap that accepts PartialOrd scores such as f64; its comparison with BinaryHeap pits a min-heap's best-case input against a max-heap's worst case.

| | |
|---|---|
| **Beats** | std::collections::BinaryHeap |
| **Claimed result** | Push 1M: priq 6,728,203 ns vs BinaryHeap 12,946,815 ns; push 100: 488 vs 857 ns. Pop 1M: priq 16,517,047 ns vs BinaryHeap 8,772,066 ns; pop 100k: 291,818 vs 171,071 ns. |
| **Workload** | Pushing 0..n as (score, item) pairs and popping n elements, n from 100 to 1,000,000 |
| **Metric** | time per benchmark iteration (ns/iter) |
| **Measured** | 2022-02 |
| **Last commit** | 2022-04-20 |
| **Platforms** | Any Rust target with alloc |
| **Install** | cargo add priq |
| **Links** | [repository](https://github.com/bexxmodd/priq) · [documentation](https://docs.rs/priq) · [benchmark](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md) |

## Verdict

The README sets priq's table beside BinaryHeap's as a performance comparison, but the benchmarks do not measure like for like. Both sides push ascending keys, which is the best case for priq's min-heap (no sift-up) and the worst case for BinaryHeap's max-heap (a full sift-up on every push). Every b.iter call keeps pushing into the same ever-growing heap, and the pop benchmarks fill the heap once outside the timed loop, so after the first iteration they pop from an empty heap. Even so, priq's pops come out slower at 100k and 1M elements (291,818 vs 171,071 ns; 16,517,047 vs 8,772,066 ns).

**Why tier C:** First-party bencher output with benchmark source in the repository; no hardware or toolchain stated.

## Skip it when

- Choosing a heap for speed: use BinaryHeap with Reverse and an ordered float wrapper (ordered-float) for f64 scores

## How it is fast

A binary heap over a raw allocation that stores (score, item) pairs and compares scores with PartialOrd, sending non-comparable scores (NaN) to the back; algorithmically the same as BinaryHeap.

## What it costs

- Unsafe raw-pointer storage in an unmaintained crate

## Problems with the evidence

- Ascending inserts favour a min-heap and penalise BinaryHeap's max-heap
- Benchmarks reuse one heap across iterations, so pushes grow it without bound and pops after the first iteration operate on an empty heap
- No hardware or compiler details

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> `PriorityQueue` is built using raw array for efficient performance.
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> How it compares to `std::collections::BinaryHeap`:
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | pq_pop_100k     |    291,818 | ns/iter | (+/- 5,686)
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | pq_pop_1mil     | 16,517,047 | ns/iter | (+/- 569,128|
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | pq_put_100      |        488 | ns/iter | (+/- 21)
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | pq_put_1mil     |  6,728,203 | ns/iter | (+/- 76,416)
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | bh_pop_100k |     171,071 | ns/iter | (+/- 6,131)
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | bh_pop_1mil |   8,772,066 | ns/iter | (+/- 611,613)
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | bh_push_100 |         857 | ns/iter | (+/- 50)
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> | bh_push_1mil|  12,946,815 | ns/iter | (+/- 900,347)
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> A `Default` implementation is a Min-Heap where the top node (root) is the
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/README.md)

> let mut bh = BinaryHeap::new(); let n = 100_usize; (0..n).for_each(|i| { bh.push((i, i * 2)); }); b.iter(|| { (0..n).for_each(|_| { bh.pop(); }); });
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/benches/bench_bheap.rs)

> b.iter(|| { (0..n).for_each(|i| { pq.put(i, i * 2); }); });
>
> — [github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e9…](https://github.com/bexxmodd/priq/blob/c9b0c8f6b2731fddc70fc56c14edba27455e99bb/benches/bench_priq.rs)

</details>
