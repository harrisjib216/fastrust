# mywheel-rs (Dllist, BPQueue, RepeatArray and other special-purpose structures)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Bucket priority queue and list helpers whose 10-50x speedup claims are unmeasured ranges.

| | |
|---|---|
| **Beats** | std::collections::BinaryHeap and LinkedList, and Vec |
| **Claimed result** | BPQueue insert 10-50x faster than BinaryHeap; Dllist append 2-3x faster than LinkedList (no measurements published) |
| **Workload** | Not stated |
| **Metric** | not stated |
| **Last commit** | 2026-10-09 |
| **Platforms** | Any |
| **Install** | cargo add mywheel-rs |
| **Links** | [repository](https://github.com/luk036/mywheel-rs) · [documentation](https://docs.rs/mywheel-rs) · [benchmark](https://github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9e493a1a/docs/PERFORMANCE_COMPARISON.md) |

## Verdict

The README's '10-50x faster than std::collections' table lists complexity classes and speedup ranges but no measurements, and the 'detailed benchmarks' document it points to contains only the same ranges. A Criterion suite exists in the repository but no results are published. The memory table is wrong on its face: it gives Vec<i32> 24 bytes per element (it is 4).

**Why tier D:** First-party ranges with no measured numbers, hardware or method.

## Skip it when

- Choosing on the published speedups, which are not measurements

## How it is fast

BPQueue is a bucket queue over a bounded integer key range, giving O(1) insert instead of a heap's O(log n).

## What it costs

- BPQueue only works for small bounded integer keys

## Problems with the evidence

- No benchmark results published despite a 'detailed benchmarks' link
- Memory table states Vec<i32> uses 24 bytes per element

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - **Performance**: 10-50x faster than std::collections for specific use cases
>
> — [github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9…](https://github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9e493a1a/README.md)

> | BPQueue | Insert | O(1) | O(log n) | 10-50x faster |
>
> — [github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9…](https://github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9e493a1a/README.md)

> | Dllist | Append | O(1) | O(1) | 2-3x faster |
>
> — [github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9…](https://github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9e493a1a/README.md)

> | Vec<i32> | 24 bytes | 24 MB |
>
> — [github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9…](https://github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9e493a1a/README.md)

> - 10-50x faster than std::BinaryHeap for small key ranges
>
> — [github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9…](https://github.com/luk036/mywheel-rs/blob/930d28a6e13579faf603d793c0406fff9e493a1a/docs/PERFORMANCE_COMPARISON.md)

</details>
