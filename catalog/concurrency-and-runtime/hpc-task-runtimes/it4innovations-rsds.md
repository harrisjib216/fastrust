# RSDS (Rust reimplementation of the Dask distributed server and scheduler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [HPC task runtimes and workflow managers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · No open-source license · `Rust` · `MIT` · 🔴 abandoned

> Rust drop-in for Dask's central server: 1.28x geomean speedup on one node and 1.66x on seven in 2020, but it is no longer developed and needs a patched Dask.

| | |
|---|---|
| **Beats** | The Dask/distributed central server (dask-scheduler, Python) with its work-stealing scheduler, 2020 release, running the same unmodified Dask clients and single-threaded Python workers |
| **Claimed result** | Geometric-mean makespan speedup over Dask's server with work-stealing: 1.28x on 1 node (24 workers), 1.66x on 7 nodes (168 workers); RSDS with a random scheduler 1.04x and 1.41x. merge-100K: Dask twice slower on 1 node, four times slower on 63 nodes; 1-second tasks: 1.03x on 7 nodes, 1.6x on 63 nodes; with the zero-cost worker, 1.1-6x |
| **Workload** | About 30 Dask task graphs (merge, tree reduction, xarray, Bag, Arrays, DataFrame groupby/join, Wordbatch text pipelines) with 200 to 180,000 tasks, submitted by unmodified Dask clients; makespan from graph submission until the client processes the final output, averaged over five runs. |
| **Metric** | time (makespan; geometric mean of speedups) |
| **Hardware** | Salomon supercomputer: 2x Intel Xeon E5-2680v3 (24 cores) and 128 GiB RAM per node, InfiniBand FDR56; 1-63 worker nodes with 24 single-threaded Dask workers each |
| **Measured** | 2020-10 |
| **Last commit** | 2024-08-30 |
| **Platforms** | Linux (built from source; requires the authors' patched Dask) |
| **Install** | cargo build --release, then pip install the authors' simplified-encoding fork of distributed |
| **Links** | [repository](https://github.com/it4innovations/rsds) · [documentation](https://doi.org/10.1109/WORKS51914.2020.00006) · [benchmark](https://arxiv.org/html/2010.11105v1) |

## Verdict

In the authors' WORKS 2020 paper, swapping the Python Dask server for RSDS gave a geometric-mean speedup of 1.28x on one 24-worker node and 1.66x on seven nodes (168 workers) across about 30 task graphs, with real Dask workers. RSDS used a simpler work-stealing scheduler, and a random scheduler in RSDS still beat Dask's tuned one, which points to the runtime rather than the schedule as the bottleneck. The gaps widen on short tasks and large clusters: 4x on 63 nodes for 100K trivial tasks, and 1.1-6x with an idealized zero-cost worker. The numbers hold for what was measured, but they are against 2020 Dask. Every run, Dask included, used the authors' patched Dask message encoding. RSDS supports only a subset of the protocol. Its README now says it is no longer developed and points to HyperQueue as the successor, so you cannot use it as a drop-in today.

**Why tier A:** First-party, but the paper gives the cluster hardware, worker layout, repetitions and timeouts, and the benchmark task graphs and server code are public.

## Use it when

- Reproducing or studying the 2020 analysis of Dask server overhead
- As a design reference for a low-overhead task-graph server (see HyperQueue for a maintained successor)

## Skip it when

- Production Dask clusters: it is unmaintained, supports only the most common message types, and lacks the dashboard and UCX
- Workloads with long tasks, where the README warns its simpler heuristics can make it slower than Dask

## How it is fast

It reimplements the server in Rust with async I/O and splits it into a reactor (connections, bookkeeping, Dask messages) and a separate scheduler thread, so the per-task runtime overhead that dominates Dask's Python server shrinks.

## What it costs

- Lower per-task overhead in exchange for a subset of Dask's protocol and features

## Problems with the evidence

- First-party benchmark against Dask as of 2020; Dask's scheduler has had years of releases since
- All runs, Dask included, used the authors' modified Dask message encoding
- RSDS's work-stealing heuristics differ from Dask's, so schedules differ

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Thanks to its efficient runtime, our server implementation is able to scale up to larger clusters than Dask and consistently outperforms it on a variety of task graphs, despite the fact that it uses a simpler scheduling algorithm.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> rsds random 1 24 1.04 × 1.04\times rsds random 7 168 1.41 × 1.41\times
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> rsds ws 1 24 1.28 × 1.28\times rsds ws 7 168 1.66 × 1.66\times
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> The first examined task graph is merge-100K , which executes hundred thousand trivially short tasks.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> Dask is twice slower when compared to Rsds with a single worker node and it is four times slower on 63 nodes (1512 workers).
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> it is 1.03 × 1.03\times faster than Dask with 7 nodes and 1.6 × 1.6\times faster with 63 nodes.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> Results shows that Rsds is 1.1 − 6 × 1.1-6\times faster.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> Each Salomon node has two sockets containing Intel Xeon E5-2680v3 with 12 cores clocked at 2.5 GHz (24 cores in total), 128 GiB of RAM clocked at 2133 MHz and no local disk.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> In all of our experiments, we use a setting with 24 Dask workers per node, each using a single thread for task computations.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> All evaluations presented in this paper use the modification described above, even when Rsds is not used.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> Even though it is not feature complete, it supports a minimum set of Dask message types which are necessary to run the most common Dask workflows.
>
> — [arxiv.org/html/2010.11105v1](https://arxiv.org/html/2010.11105v1)

> **Note: RSDS is no longer being developed. Its spiritual successor is [HyperQueue](https://github.com/It4innovations/hyperqueue).**
>
> — [github.com/it4innovations/rsds/blob/5dc8795cefc590a8350c5ba8f50cd7f…](https://github.com/it4innovations/rsds/blob/5dc8795cefc590a8350c5ba8f50cd7ff7e81304e/README.md)

> If it isn't, it can be actually slower than Dask, since it uses much simpler scheduling heuristics. YMMV.
>
> — [github.com/it4innovations/rsds/blob/5dc8795cefc590a8350c5ba8f50cd7f…](https://github.com/it4innovations/rsds/blob/5dc8795cefc590a8350c5ba8f50cd7ff7e81304e/README.md)

</details>
