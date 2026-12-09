# Data parallelism

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md)</sub>

**The default:** std::thread with hand-split work.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ForkUnion (NUMA-aware fork-join pool, Rust API over a C++ core, against Rayon)**](ashvardanian-forkunion.md) | Fork-join thread pool for OpenMP-style parallel-for loops whose Rust API dispatched about 12x faster than Rayon on 128-192-core servers, but only about 1.5x faster, or slower, on desktops. | A | ✅ Holds up |
| [**context-switch (Tokio async tasks vs kernel threads)**](jimblandy-context-switch.md) | Benchmarks of Tokio async tasks against kernel threads: 0.2 vs 1.7 µs switches and 20x less memory, but only 30% faster end to end on a pipe brigade. | B | 🟡 Holds up in part |
| [**chili (heartbeat-scheduled fork-join)**](dragostis-chili.md) | Rust port of Spice's heartbeat fork-join; several times faster than rayon::join on very fine-grained recursion, the case rayon handles worst. | C | 🟡 Holds up in part |
| [**DynQueue**](haraldh-dynqueue.md) | Rayon add-on that drains a worklist in parallel while callbacks enqueue more items; about 4x faster than a static par_iter split on 4 threads. | C | 🟡 Holds up in part |
| [**orx-concurrent-iter (concurrent iterator over a generic Iterator)**](orxfun-orx-concurrent-iter.md) | Thread-safe iterator that many threads pull from; chunked pulls ran 3x to 9x faster than rayon's par_bridge on the author's generic-iterator benchmark. | C | 🟡 Holds up in part |
| [**orx-parallel (parallel iterators on concurrent iterators)**](orxfun-orx-parallel.md) | Parallel iterators where workers pull chunks from a shared concurrent iterator; well ahead of rayon on early-exit and fallible pipelines, behind it on recursion and sorting. | C | 🟡 Holds up in part |
| [**parallel_task**](jravz-parallel-tasker.md) | Small work-stealing parallel-iterator crate that runs within a few percent of Rayon on uneven micro-jobs; a lighter alternative, not a faster one. | C | 🟡 Holds up in part |
| [**rayon (work-stealing data parallelism)**](rayon-rs-rayon.md) | Work-stealing parallel iterators and join; its published speedups are against sequential code, not against hand-split std::thread. | C | 🟡 Holds up in part |
| [**Paralight (parallel iterators over indexed sources)**](gendx-paralight.md) | Lightweight parallel iterators for slices, ranges and Vecs; its rayon comparison was run on the precursor inside the author's vote counter, not on the crate. | D | 🟡 Holds up in part |
