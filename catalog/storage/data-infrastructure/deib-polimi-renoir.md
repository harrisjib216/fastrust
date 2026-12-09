# Renoir (distributed dataflow processing platform)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `LGPL-3.0-or-later` · 🟡 stale

> Rust dataflow engine with a Flink-like API; in its paper 6x faster than Flink on word count, 3.4-57.8x on Nexmark and near hand-written MPI, though MPI won triangle counting.

| | |
|---|---|
| **Beats** | Apache Flink 1.16.0 on OpenJDK 11.0.17 (checkpointing disabled); also hand-written OpenMPI 4.1.2 programs and Timely Dataflow |
| **Claimed result** | Word count: Renoir 34.97 s (1 host) and 9.56 s (4 hosts) vs Flink 217.14 s and 60.79 s (more than 6x); MPI about 2.5x slower than Renoir. k-means: Flink more than 10x slower, about 70 times slower when communication dominates. PageRank: Renoir at least 6x faster than Flink. Nexmark: Renoir 3.4x to 57.8x faster than Flink. Triangle counting: MPI more than 3x faster on one host; 4 hosts Renoir 6.19 s vs MPI 2.61 s |
| **Workload** | Batch jobs (word count on text, k-means, collatz, PageRank, connected components, triangle counting, transitive closure) and the Nexmark streaming queries on finite inputs, total execution time on 1-4 hosts. |
| **Metric** | time |
| **Hardware** | AWS c5.2xlarge instances (4 cores/8 threads, 16 GB RAM), up to 4 hosts; single-host tests on c6a (AMD EPYC) |
| **OS** | Ubuntu Server 22.04 |
| **Toolchain** | rustc 1.66.1, release, thin LTO, target-cpu=native; Flink 1.16.0 on OpenJDK 11.0.17; GCC 11.3.0 with OpenMPI 4.1.2 |
| **Measured** | 2024-05 |
| **Last commit** | 2025-11-05 |
| **Platforms** | Linux clusters reachable over SSH; single host |
| **Install** | cargo add renoir |
| **Links** | [repository](https://github.com/deib-polimi/renoir) · [documentation](https://deib-polimi.github.io/renoir/renoir/) · [benchmark](https://arxiv.org/html/2306.04421v3) |

## Verdict

The Renoir paper runs the same batch and streaming jobs on a 4-node AWS cluster. Against Flink it is consistently faster: word count 34.97 s vs 217.14 s on one host (more than 6x), k-means more than 10x and about 70x when communication dominates, PageRank at least 6x with the same algorithm, and Nexmark queries 3.4x to 57.8x (Flink could not finish Q6). Against hand-tuned MPI it is close: MPI was about 2.5x slower on word count but more than 3x faster on triangle counting (2.61 s vs 6.19 s on 4 hosts). Flink ran without fault tolerance to match Renoir, which has none.

**Why tier C:** First-party (Renoir's authors). The paper states instance types, OS, rustc 1.66.1 with thin LTO and target-cpu=native, and the Flink, JDK, GCC and OpenMPI versions, but the Flink and MPI benchmark programs are not published in the repository.

## Use it when

- Batch or stream jobs that fit Flink's dataflow model and where you control the cluster
- Communication-heavy iterative jobs (k-means, PageRank)

## Skip it when

- You need fault tolerance or checkpointing: Renoir has none
- Graph algorithms that keep mutable adjacency state, where hand-written MPI was 2-3x faster
- You depend on Flink's connectors and ecosystem

## How it is fast

Jobs compile to monomorphized Rust operators grouped into blocks, so there is no dynamic dispatch, JVM or garbage collector; data moves between hosts in a compact binary serialization generated with procedural macros, which the authors credit for beating MPI's fixed-size string arrays.

## What it costs

- No persistence or fault tolerance
- Deployment by SSH from a driver program rather than a cluster manager

## Problems with the evidence

- First-party benchmark; Flink was run with checkpointing disabled
- Measurements from 2023-2024 on Flink 1.16 and rustc 1.66
- Last commit is over a year old

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Renoir completes the task in 34.97s on a single host, and in 9.56s on 4 hosts. In comparison, Flink is more than 6 × \times slower: 217.14s on a single host and 60.79s on 4 hosts.
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> Despite these custom-made optimizations, MPI is still about 2.5 × \times slower than Renoir .
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> Renoir remains the fastest system, with MPI being marginally (at most 10%) slower, and Flink reducing its gap but still remaining more than 10 × \times slower than Renoir .
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> Also in this case, Renoir shows a level of performance that is comparable to MPI , with a slightly better scalability, while Flink is about 70 times slower
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> Yet, Renoir remains at least 6 × \times faster than Flink when using the same implementation strategy.
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> MPI is the fastest systems, more than 3 × \times faster than Renoir on a single host. Thanks to a better scalability (3 × \times vs 2.2 × \times speedup), Renoir reduces the gap on 4 hosts, where Renoir and MPI complete the task in 6.19s and 2.61s
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> Renoir consistently outperforms Flink , completing queries from 3.4 × \times to 57.8 × \times faster, depending on the query. Flink cannot even terminate query Q6
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> we run the experiments on an AWS cluster composed of c5.2xlarge instances, equipped with 4-cores/8-threads processors and 16GB of RAM each, running Ubuntu server 22.04
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> Renoir , Timely and Rayon programs are compiled with rustc 1.66.1 in release mode with thin link-time optimization active and cpu-target=native . We use Flink 1.16.0 executed on the OpenJDK 11.0.17, with 12GB of RAM allocated to TaskManagers. To offer a fair comparison, we disable checkpointing to durable storage in Flink
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> We compile MPI and OMP programs with gcc 11.3.0 using OpenMPI 4.1.2 and OpenMP 4.5
>
> — [arxiv.org/html/2306.04421v3](https://arxiv.org/html/2306.04421v3)

> Renoir *(short: Noir) [/ʁənwaʁ/, /nwaʁ/]* is a distributed data processing platform based on the dataflow paradigm that provides an ergonomic programming interface, similar to that of Apache Flink, but has much better performance characteristics
>
> — [github.com/deib-polimi/renoir/blob/27bc10232976686304fe7d6517584dad…](https://github.com/deib-polimi/renoir/blob/27bc10232976686304fe7d6517584dade7ef9e53/README.md)

</details>
