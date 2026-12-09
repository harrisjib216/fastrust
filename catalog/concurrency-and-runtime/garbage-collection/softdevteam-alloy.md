# Alloy (rustc fork with a tracing garbage-collected Gc<T>)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Garbage collection and shared ownership](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (compiler fork) with BDWGC (C)` · `MIT OR Apache-2.0` · 🟡 stale

> Research rustc fork adding a tracing Gc<T>; about 5% slower than Rc<T> across its paper's suite, 1.3x faster only on an allocation-heavy microbenchmark.

| | |
|---|---|
| **Beats** | Rc<T>/Arc<T> reference counting in the same programs (Alacritty, fd, ripgrep, grmtools, two SOM VMs, Regex-Redux, Binary Trees); also the Rust-GC library and an arena on Binary Trees |
| **Claimed result** | Gc<T> (Alloy) vs Rc<T>: "an overhead on wall-clock time of 5%" across the suite; when controlling for the BDWGC collector, Alloy ranges from 0.74 to 1.17 times the time of reference counting. Binary Trees: around 1.3x faster than Rc<T>, around 3x faster than Rust-GC, around 3.5x slower than Arena<T>. |
| **Workload** | Programs ported from Rc<T>/Arc<T> to Gc<T>: Alacritty, fd and ripgrep benchmark suites, grmtools error recovery on 28 KLoC of mutated Java, som-rs AST and bytecode VMs, Regex-Redux and Binary Trees; Binary Trees also ported to Rust-GC and an arena |
| **Metric** | time (wall clock, mean of 30 runs, geometric mean across suites); heap footprint and RSS |
| **Hardware** | AMD EPYC 7773X 64-core 3.5 GHz, 128 GiB RAM, turbo boost and hyper-threading off |
| **OS** | Debian 12 (bookworm) |
| **Toolchain** | Alloy (a fork of rustc) with the Boehm-Demers-Weiser conservative GC |
| **Measured** | 2025-09 |
| **Last commit** | 2025-08-06 |
| **Platforms** | Built from source like rustc; GC requires setting std::gc::GcAllocator as the global allocator |
| **Install** | Build the fork from source (./x.py build) and use #![feature(gc)] with std::gc::Gc |
| **Links** | [repository](https://github.com/softdevteam/alloy) · [documentation](https://doi.org/10.1145/3763179) · [benchmark](https://arxiv.org/html/2504.01841v4) |

## Verdict

The OOPSLA 2025 paper does not claim Alloy is faster than Rc<T> in general: across its suite Alloy has a 5% wall-clock overhead and usually a larger heap. It is faster on the allocation-heavy Binary Trees microbenchmark (around 1.3x faster than Rc<T>, 3x faster than the Rust-GC library) but 3.5x slower than an arena there, and the authors call it not production ready.

**Why tier C:** First-party, peer-reviewed paper with a stated machine (AMD EPYC 7773X, Debian 12, turbo and SMT off), 30 runs per benchmark and 99% confidence intervals; the compiler is public but the paper does not link the benchmark harness.

## Use it when

- Research or prototyping of cyclic data structures (graphs, VMs, doubly linked lists) where Rc/Weak bookkeeping is the main pain
- Allocation-heavy programs with many short-lived shared nodes, where it beat Rc<T> on Binary Trees

## Skip it when

- Production code: it is a compiler fork, not a crate, and the authors say it is not production ready
- Programs where memory footprint matters: Gc<T> typically kept a larger average heap than Rc<T>
- Phase-structured allocation that an arena handles, which was about 3.5x faster than Alloy on Binary Trees

## How it is fast

Gc<T> is a plain pointer into a heap managed by a conservative tracing collector (BDWGC), so cloning and dropping need no reference-count updates and cycles need no Weak bookkeeping. The compiler reuses destructors as finalizers, runs them on a separate thread, and elides finalizers whose work the GC already does, which removes most of the finalization cost.

## What it costs

- Requires a forked compiler and the GC as global allocator, which also changes allocation for non-GC data
- Conservative, non-moving collection: larger and longer-lived heaps, and finalizers run later and on another thread

## Problems with the evidence

- The faster-than-Rc result is from one microbenchmark; across real programs the paper reports a 5% overhead
- The 0.74-1.17 range controls for BDWGC; BDWGC's allocator on its own was 1.02x to 1.26x slower than jemalloc across the suite (the paper's Table 6), which counts against Alloy in the headline 5%
- Ports were partial in places (some Rc::make_mut/get_mut uses left as Rc), so programs are not fully garbage collected

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Alloy has an overhead on wall-clock time of 5% on our benchmark suite.
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> when we control for the (admittedly somewhat slow) conservative GC ( BDWGC ) Alloy currently uses, the performance of Alloy varies from 0.74 × \times to, in the worst case, 1.17 × \times that of reference counting.
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> Alloy is around 1.3 × \times faster than Rc < T > , but both have similar memory profiles.
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> Alloy is around 3 × \times faster than Rust-GC
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> Alloy is around 3.5 × \times slower than Arena < T >
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> Alloy typically has a larger average heap footprint
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> Although Alloy is not production ready, its performance is already reasonable
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> We ran all benchmarks on an AMD EPYC 7773X 64-Core 3.5GHz CPU with 128GiB RAM, running Debian 12
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> We ran each benchmark in our suite 30 times.
>
> — [arxiv.org/html/2504.01841v4](https://arxiv.org/html/2504.01841v4)

> Alloy is a fork of the Rust language with support for opt-in tracing garbage collection (GC) using the `Gc<T>` type.
>
> — [github.com/softdevteam/alloy/blob/0baf6bc2762b4b23e072a8ef75964017a…](https://github.com/softdevteam/alloy/blob/0baf6bc2762b4b23e072a8ef75964017a09f493d/README.md)

> Alloy is not production-ready.
>
> — [github.com/softdevteam/alloy/blob/0baf6bc2762b4b23e072a8ef75964017a…](https://github.com/softdevteam/alloy/blob/0baf6bc2762b4b23e072a8ef75964017a09f493d/README.md)

</details>
