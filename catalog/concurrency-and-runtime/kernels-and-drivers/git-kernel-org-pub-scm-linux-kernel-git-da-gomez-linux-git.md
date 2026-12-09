# Rust XArray (rxarray, a Rust reimplementation of the kernel's XArray)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Operating-system kernels and drivers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (kernel library code in rust/kernel/rxarray.rs)` · `GPL-2.0` · 🟢 active

> A Rust rewrite of the kernel XArray whose sequential pointer stores ran about 1.6x faster than the C XArray via bindings, with most XArray features missing.

| | |
|---|---|
| **Beats** | The C XArray (lib/xarray.c) called from Rust through the kernel's existing Rust XArray bindings |
| **Claimed result** | 1000 samples x 100000 entries, ns per sample (median / mean): store_ptr_rxarray6 1713935 / 1744127; store_ptr_rxarray4 2339906 / 2381492; store_ptr_xarray (C through bindings) 2763015 / 2867016; store_int_rxarray6 822036 and store_int_rxarray4 1366102 with no C counterpart. Cover letter: store_ptr_rxarray6 "is 1.6x faster than through the C XArray bindings". XArray4 vs C about 1.18x on the median (derived from page data). LWN's Kangrejos report: the Rust code is "a bit faster" than the C implementation |
| **Workload** | A new in-kernel benchmark module (lib/xarray_benchmark_rust.rs with a rust/kernel/bench.rs harness) storing 100,000 entries sequentially, repeated for 1000 samples, with pointer entries (KBox) or integer entries, in a QEMU guest with 8 cores and 4 GiB of RAM. The C XArray is driven through the existing Rust bindings, which have no value-entry API, so integer stores have no C comparison. |
| **Metric** | time (ns per sample of 100,000 stores) |
| **Hardware** | QEMU guest with 8 cores and 4 GiB of RAM (host CPU not stated) |
| **OS** | Linux (rxarray series on the 7.4 development tree) |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-12 |
| **Platforms** | Linux with CONFIG_RUST; Rust callers only (no C API yet) |
| **Install** | Out of tree: the rxarray-next branch of the author's tree on git.kernel.org; posted for 7.4 but not in mainline as of 7.4-rc6 |
| **Links** | [repository](https://git.kernel.org/pub/scm/linux/kernel/git/da.gomez/linux.git) · [documentation](https://lwn.net/Articles/1100520/) · [benchmark](https://lwn.net/Articles/1096689/) |

## Verdict

In the posted benchmark, storing 100,000 pointer entries took a median 1,713,935 ns with the 64-slot Rust XArray6 against 2,763,015 ns for the C XArray through bindings, about 1.6x faster (derived from page data), and the 16-slot XArray4 about 1.18x. But it is one sequential-write workload in a QEMU guest, the Rust version lacks RCU, internal locking, marks, multi-index entries and the advanced API, and the author says the C side probably does more work per store and the result only matters to Rust callers.

**Why tier C:** First-party patch cover letter (Samsung), mirrored by LWN and discussed in LWN's Kangrejos 2026 report. It gives sample counts, entry counts, min/median/max/mean and the QEMU guest size, and the benchmark module was posted with the series, but the host CPU, kernel config and rustc version are not stated.

## Use it when

- Rust kernel code (drivers such as rnull or Tyr) that needs an index-to-object map and does its own locking
- Experimenting with safer XArray APIs or A/B benchmarking kernel data structures with the posted bench harness

## Skip it when

- C callers, or anything that needs RCU lock-free reads, search marks, multi-index entries or the advanced xas_*() API
- Memory-sensitive users: the tree only grows and does not shrink yet
- Production kernels: the series is not merged

## How it is fast

rxarray is a fixed-height radix tree of 16- or 64-slot nodes chosen at compile time through const parameters (XArray4, XArray6), with entries stored as tagged pointers or bounded integers. It has no internal locking or RCU (writes need &mut, so callers lock externally) and always walks the full tree depth, so a store does less bookkeeping than the C XArray's locked, RCU-safe, variable-height path; recursive tree code was restructured so LLVM could turn it into loops.

## What it costs

- No internal locking: every writer needs exclusive access, unlike C XArray's built-in spinlock and RCU readers
- Compile-time node size (const generics, currently through type aliases) instead of C's runtime-sized nodes
- Not yet a replacement for C users; adding a C FFI is future work

## Problems with the evidence

- One workload (sequential stores) in a QEMU guest; random, read, erase and multithreaded workloads are planned but not measured
- The author notes the C XArray through bindings is probably doing more work per store (locking, RCU-safe updates), so the comparison is not like-for-like
- rxarray always walks the full tree height, which may cost more than C's variable height for small indices on read paths that were not measured
- LWN's report quotes the author as unwilling to say the Rust version is faster until feature parity
- The benchmark module is not in the author's rxarray-next branch (v2 of the series, October 2026), and no updated numbers have been published since v1

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> The following table is a summary of the benchmark results on a QEMU instance with 8 cores and 4 GiB of RAM:
>
> — [lwn.net/Articles/1096689/](https://lwn.net/Articles/1096689/)

> 1000 samples x 100000 entries, ns per sample: benchmark                   min       median          max         mean      runtime store_int_rxarray4      1347510      1366102      2069508      1389890       2.065s store_int_rxarray6       809970       822036      1327207       840727       1.417s store_ptr_rxarray4      2292776      2339906      3440329      2381492       3.953s store_ptr_rxarray6…
>
> — [lwn.net/Articles/1096689/](https://lwn.net/Articles/1096689/)

> Currently, the benchmark shows that storing pointer entries in the XArray6 configuration (`store_ptr_rxarray6`) is 1.6x faster than through the C XArray bindings. There is no C row for integer entries yet, as the bindings have no value-entry API.
>
> — [lwn.net/Articles/1096689/](https://lwn.net/Articles/1096689/)

> Note that this version does not include all features, so the comparison is against a C XArray (through bindings) doing probably more work per store. And that the result is only significant for Rust callers.
>
> — [lwn.net/Articles/1096689/](https://lwn.net/Articles/1096689/)

> Currently, it has support for sequential write workloads but the idea is to extend it to support read/write sequential/random as well as multithreading workloads.
>
> — [lwn.net/Articles/1096689/](https://lwn.net/Articles/1096689/)

> Currently, his Rust code is "a bit faster" than the C implementation, although not all of the more obscure XArray features are implemented, so he doesn't want to definitively say that the Rust implementation is faster yet.
>
> — [lwn.net/Articles/1100520/](https://lwn.net/Articles/1100520/)

> A naive porting of the C code was noticeably slower, because LLVM was not able to turn recursive calls to tree-handling code into loops.
>
> — [lwn.net/Articles/1100520/](https://lwn.net/Articles/1100520/)

> Right now, the tree only expands and never shrinks.
>
> — [lwn.net/Articles/1100520/](https://lwn.net/Articles/1100520/)

> The C XArray uses RCU for lock-free reads and an internal spinlock for writes. This //! implementation does not provide internal locking.
>
> — [git.kernel.org/pub/scm/linux/kernel/git/da.gomez/linux.git/plain/ru…](https://git.kernel.org/pub/scm/linux/kernel/git/da.gomez/linux.git/plain/rust/kernel/rxarray.rs?id=29f1617aa1dbd0803736403cd63c4965873fa621)

> This implementation always walks //! the full levels, whatever the largest stored index is.
>
> — [git.kernel.org/pub/scm/linux/kernel/git/da.gomez/linux.git/plain/ru…](https://git.kernel.org/pub/scm/linux/kernel/git/da.gomez/linux.git/plain/rust/kernel/rxarray.rs?id=29f1617aa1dbd0803736403cd63c4965873fa621)

> pub type XArray6<T> = XArray<T, 6, 64>;
>
> — [git.kernel.org/pub/scm/linux/kernel/git/da.gomez/linux.git/plain/ru…](https://git.kernel.org/pub/scm/linux/kernel/git/da.gomez/linux.git/plain/rust/kernel/rxarray.rs?id=29f1617aa1dbd0803736403cd63c4965873fa621)

</details>
