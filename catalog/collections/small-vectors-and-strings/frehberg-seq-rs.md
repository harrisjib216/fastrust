# seq (stack-allocated cons-list sequence)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Immutable cons-list whose cells can live in stack frames; 2.1x faster than Vec at 8 elements in a recursive benchmark but 15.6x slower at 512.

| | |
|---|---|
| **Beats** | Vec<u32> (and std::collections::LinkedList) |
| **Claimed result** | Recursive build-and-sum benchmark on a Lenovo x260, rustc 1.27.0-nightly: N=8 Seq 44 ns vs Vec 93 ns vs LinkedList 179 ns; N=16 135 vs 182 vs 396 ns; N=32 648 vs 353 vs 1,053 ns; N=64 2,964 vs 676 vs 3,433 ns; N=512 175,569 vs 11,261 vs 186,391 ns. Seq is 2.1x faster than Vec at N=8 and 1.3x at N=16, but 1.8x slower at N=32 and 15.6x slower at N=512 (derived from page data). |
| **Workload** | A recursive function appends one u32 per call (Vec::push, or a new Seq::ConsRef frame on the stack) and sums all elements at each level, to depth N |
| **Metric** | time per full recursion (ns/iter) |
| **Hardware** | Lenovo x260 laptop |
| **Toolchain** | rustc 1.27.0-nightly (bd40cbbe1 2018-04-14), cargo bench |
| **Measured** | 2018-04 |
| **Last commit** | 2019-08-11 |
| **Platforms** | Any Rust target |
| **Install** | cargo add seq |
| **Links** | [repository](https://github.com/frehberg/seq-rs) · [documentation](https://docs.rs/seq) · [benchmark](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md) |

## Verdict

In the README's recursive benchmark Seq beat Vec only at 8 and 16 elements (44 vs 93 ns and 135 vs 182 ns); from 32 elements on Vec was faster, by 15.6x at 512, and Seq ended up close to LinkedList. The win is real but confined to very short sequences built along a call stack.

**Why tier A:** Benchmark code in the crate (cargo bench --features benchmark), with the rustc nightly version and the laptop model stated; first-party.

## Use it when

- Recursive algorithms that thread a short, immutable path or context (a dozen or so elements) down the call stack

## Skip it when

- Sequences longer than about 16 elements or iterated often: Vec was faster from 32 elements on
- You need mutation or random access

## How it is fast

Each recursion level adds a cell that borrows the previous one (Seq::ConsRef) in its own stack frame, so building the sequence never touches the heap; Vec pays for its first allocation and regrowth, which dominates only while the sequence is tiny.

## What it costs

- About 16 bytes of overhead per element for the discriminant and tail reference
- Linked-list iteration; lifetimes tie each cell to its stack frame

## Problems with the evidence

- One synthetic benchmark from 2018 on rustc 1.27 nightly
- The Vec variant starts from Vec::new() with no capacity, so it includes growth that with_capacity would avoid
- The README attributes the slowdown past 32 elements to page faults from stack growth; iterating a linked list is also cache-unfriendly

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> The test-environment is using a Lenovo-x260 laptop using `rustc 1.27.0-nightly (bd40cbbe1 2018-04-14)`.
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> The benchmark is performed for N= 8, 16, 32, 64, 128, 256, 512.
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> test benchmark::bench_list_008   ... bench:         179 ns/iter (+/- 8) test benchmark::bench_list_016   ... bench:         396 ns/iter (+/- 17) test benchmark::bench_list_032   ... bench:       1,053 ns/iter (+/- 58) test benchmark::bench_list_064   ... bench:       3,433 ns/iter (+/- 173)
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> test benchmark::bench_list_512   ... bench:     186,391 ns/iter (+/- 4,401) test benchmark::bench_seq_008    ... bench:          44 ns/iter (+/- 1) test benchmark::bench_seq_016    ... bench:         135 ns/iter (+/- 10) test benchmark::bench_seq_032    ... bench:         648 ns/iter (+/- 41) test benchmark::bench_seq_064    ... bench:       2,964 ns/iter (+/- 75)
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> test benchmark::bench_seq_512    ... bench:     175,569 ns/iter (+/- 4,009) test benchmark::bench_vec_008    ... bench:          93 ns/iter (+/- 4) test benchmark::bench_vec_016    ... bench:         182 ns/iter (+/- 4) test benchmark::bench_vec_032    ... bench:         353 ns/iter (+/- 13) test benchmark::bench_vec_064    ... bench:         676 ns/iter (+/- 8)
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> test benchmark::bench_vec_512    ... bench:      11,261 ns/iter (+/- 425)
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> These benchmarks show, the collection `Seq` shows better performance than `Vec` for 16 elements or less
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> When `N>32` the performance drops, probably caused by page-faults and the need to request additional stack memory-pages from OS, getting similar to the performance of linked-lists.
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/README.md)

> let ext_s = Seq::ConsRef(cnt, s);
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/src/lib.rs)

> let mut v = vec::Vec::new();
>
> — [github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a9424…](https://github.com/frehberg/seq-rs/blob/01af8e8f58f6117f8e2690ea282e72a942453d1a/src/lib.rs)

</details>
