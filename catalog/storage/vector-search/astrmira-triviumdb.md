# TriviumDB (embedded vector, graph and document store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python and Node.js bindings)` · `Apache-2.0` · 🟢 active

> Embedded Rust vector/graph/document store; 6.67x pgvector's QPS on plain vector search and far lower latency under tight RAM caps, but slower on selective filters and hybrid queries.

| | |
|---|---|
| **Beats** | PostgreSQL 17.12 with pgvector 0.8.0 (HNSW m=16, ef_construction=128, prepared statements), plus DuckDB with VSS and SQLite with sqlite-vec 0.1.9 |
| **Claimed result** | Cohere-100K, eight clients: 30,863 QPS vs 4,628 for PostgreSQL+pgvector (6.67x, derived from page data; the abstract's 30.9 kQPS); single-client top-10 P95 0.236 ms vs 15.054 ms. At a 384 MiB RAM cap: P95 11.65 ms vs 123.29 ms. Slower cases: 1%-predicate query P95 20.381 ms vs 3.999 ms; hybrid pipeline at eight clients 3,012 QPS (multi-call API) or 4,134 QPS (TQL) vs 3,525 |
| **Workload** | Cohere-100K (100K x 768-dim) top-10 vector search with and without attribute predicates, a hybrid vector-plus-graph pipeline, and steady-state latency under Linux cgroup v2 memory caps from 2,048 to 256 MiB. |
| **Metric** | throughput (QPS) and P95 latency |
| **Hardware** | Tencent Cloud KVM VM, AMD EPYC 9K85, 8 vCPUs on 4 physical cores, 15.1 GiB RAM, swap disabled |
| **OS** | Linux 6.12 (Debian 13), ext4 |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux, Windows, macOS |
| **Install** | cargo add triviumdb |
| **Links** | [repository](https://github.com/Astrmira/TriviumDB) · [documentation](https://docs.rs/triviumdb) · [benchmark](https://arxiv.org/html/2612.11517v1) |

## Verdict

On plain top-10 vector search over Cohere-100K the in-process Rust engine served 30,863 QPS at eight clients against 4,628 for relational pgvector (6.67x), and under a 384 MiB cgroup cap kept P95 at 11.65 ms against 123.29 ms. The same table shows the lead is not general: with a 1% selective predicate its single-client P95 was 20.381 ms against PostgreSQL's 3.999 ms, and on the hybrid pipeline at eight clients its multi-call API delivered 3,012 QPS against relational PostgreSQL's 3,525. PostgreSQL is a server reached over a connection while TriviumDB runs in the benchmark's process.

**Why tier C:** First-party paper; the VM, kernel, commit and baseline versions and index parameters are stated, but no Rust toolchain or build flags.

## Use it when

- An agent or desktop app needs embedded vector search over about 100K vectors under a tight memory budget

## Skip it when

- Queries carry highly selective attribute filters, where PostgreSQL's planner was faster
- Many processes must write concurrently: writes take a process-exclusive file lock

## How it is fast

Runs in the application's process with no client-server hop, routes queries through a compact QuIVer graph index, keeps full vectors in an mmap'd file the OS can reclaim, and under memory caps reranks from centered-INT8 rows read with direct I/O instead of page-faulting.

## What it costs

- Single-writer model with a process-level file lock

## Problems with the evidence

- First-party benchmark at 100K vectors only
- PostgreSQL is accessed over a connection while TriviumDB is in-process, so part of the gap is the transport
- The 384 MiB result uses TriviumDB's compressed SSD reranker, a mode with different recall tuning from its mmap mode

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Evaluations on Cohere-100K and LongMemEval-S demonstrate 30.9 kQPS concurrent vector search
>
> — [arxiv.org/html/2612.11517v1](https://arxiv.org/html/2612.11517v1)

> TriviumDB API 14.57 0.236 (95.00%) 30,863 / 0.361 20.381 0.575 (93.47%) 2.631 3,012 / 3.308 (93.43%) TriviumDB TQL 14.57 0.533 (92.50%) 5,292 / 1.687 7.916 318.06 (100.00%) 1.335 4,134 / 2.051 (90.67%) PG (relational) 29.89 15.054 (94.87%) 4,628 / 2.401 3.999 1.557 (93.50%) 2.571 3,525 / 3.216 (93.23%)
>
> — [arxiv.org/html/2612.11517v1](https://arxiv.org/html/2612.11517v1)

> Q1 and Q2 apply an active predicate in addition to the 1% and 50% bucket predicates.
>
> — [arxiv.org/html/2612.11517v1](https://arxiv.org/html/2612.11517v1)

> The multi-call API delivered 3,012 QPS at 93.43% overlap, and relational PG delivered 3,525 QPS at 93.23%.
>
> — [arxiv.org/html/2612.11517v1](https://arxiv.org/html/2612.11517v1)

> 11.65 ms vs. 123.29 ms P95 latency against PostgreSQL at 384 MiB RAM where DuckDB+VSS OOMs
>
> — [arxiv.org/html/2612.11517v1](https://arxiv.org/html/2612.11517v1)

> We evaluate TriviumDB v0.9.5 (commit 686ec7f7 ) against PostgreSQL 17.12 with pgvector 0.8.0
>
> — [arxiv.org/html/2612.11517v1](https://arxiv.org/html/2612.11517v1)

> All server-side benchmarks execute on a Tencent Cloud KVM virtual machine (AMD EPYC 9K85, 8 vCPUs across 4 physical cores, 15.1 GiB RAM, swap disabled) running Linux 6.12 (Debian 13) on an ext4 filesystem
>
> — [arxiv.org/html/2612.11517v1](https://arxiv.org/html/2612.11517v1)

</details>
