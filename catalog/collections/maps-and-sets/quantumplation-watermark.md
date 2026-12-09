# watermark (watermark set for mostly in-order integer IDs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Set for integer IDs that arrive mostly in order, stored as a watermark plus a bitvector; inserts about 5x faster than a default HashSet, but its 32x lookup figure comes from a flawed benchmark.

| | |
|---|---|
| **Beats** | std::collections::HashSet (default SipHash hasher, created with HashSet::new) |
| **Claimed result** | Ryzen 7 3700X: insert in order 7.8101 us vs HashSet 40.340 us; out of order 9.4983 us vs 26.342 us; contains aligned 242.25 ns vs 7.7382 us; contains unaligned 290.39 ns vs 7.9021 us |
| **Workload** | Insert about 1,000 consecutive (or interleaved) integers into a fresh set, and 640 membership tests on a prefilled set |
| **Metric** | Time per batch (Criterion) |
| **Hardware** | AMD Ryzen 7 3700X, 2x16 GB DDR4-3200 |
| **Measured** | 2020-08 |
| **Last commit** | 2020-08-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add watermark |
| **Links** | [repository](https://github.com/Quantumplation/watermark) · [documentation](https://docs.rs/watermark) · [benchmark](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md) |

## Verdict

Inserting 1,000 mostly sequential IDs took 7.8101 µs against 40.340 µs for a HashSet (about 5.2x, derived from page data), and 9.4983 µs vs 26.342 µs out of order, which is plausible for a watermark plus bitvector. The 32x contains() results (242.25 ns vs 7.7382 µs for 640 lookups) are not trustworthy: the benchmark discards every contains() result without black_box, and the watermark lookup is a pure comparison the compiler can delete, so the WatermarkSet loop very likely measures almost nothing. The HashSet baseline also pays SipHash and repeated growth from empty.

**Why tier C:** Public Criterion code and the CPU stated, first-party; no toolchain version, and the contains() benchmarks have a dead-code flaw.

## Use it when

- You deduplicate message or sequence numbers that are dense and arrive nearly in order

## Skip it when

- IDs are sparse or random, where the bitvector grows with the largest gap
- You need removal or iteration, which it does not support

## How it is fast

Everything below the watermark is known to be present, so membership is one comparison; IDs above it are bits in a VecDeque<u64>, and the watermark advances as the low words fill. No hashing and almost no allocation when IDs arrive roughly in order.

## What it costs

- Integers only; memory grows with the distance between the watermark and the highest inserted ID

## Problems with the evidence

- contains() benchmarks drop the result without black_box, so the WatermarkSet loop can be optimized away
- Both insert and contains closures also time dropping the collection
- HashSet used the default SipHash and no preallocated capacity; FxHash or a plain bitset would narrow the gap
- No toolchain version; numbers from 2020

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Here are the results, compared to a hash set, that I got on my machine:
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

>  - AMD Ryzen 7 3700x 8-Core Processor  - 2x16gb DDR4 3200
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> WatermarkSet Insert/In Order                         time:   [7.6194 us 7.8101 us 7.9793 us]                         thrpt:  [125.32 Melem/s 128.04 Melem/s 131.24 Melem/s]  HashSet Insert/In Order time:   [40.319 us 40.340 us 40.372 us]
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> WatermarkSet Insert/Out of Order                         time:   [9.1897 us 9.4983 us 9.7602 us]
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> HashSet Insert/Out of Order                         time:   [26.327 us 26.342 us 26.355 us]
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> WatermarkSet Contains/Aligned                         time:   [242.04 ns 242.25 ns 242.47 ns]
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> HashSet Contains/Aligned                         time:   [7.6920 us 7.7382 us 7.8144 us]
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> WatermarkSet Contains/Unaligned                         time:   [290.21 ns 290.39 ns 290.56 ns]
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> HashSet Contains/Unaligned                         time:   [7.9000 us 7.9021 us 7.9043 us]
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/README.md)

> |coll| {                         for i in 0..64*10 {                             coll.contains(i);                         }
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/benches/benchmark.rs)

> if self.watermark > elem {             return true;         }
>
> — [github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb2…](https://github.com/Quantumplation/watermark/blob/062e6c763e721632b56add6cb226843999caefc6/src/lib.rs)

</details>
