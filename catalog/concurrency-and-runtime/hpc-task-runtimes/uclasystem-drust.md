# DRust (ownership-based distributed shared memory for Rust programs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [HPC task runtimes and workflow managers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `GPL-3.0` · 🟡 stale

> Research distributed shared memory that runs Rust programs across servers; 2.0x GAM and 9.5x Grappa on average in its OSDI 2024 paper, on InfiniBand only.

| | |
|---|---|
| **Beats** | The research DSM systems GAM (C++, RDMA directory-based coherence) and Grappa (C++), with the same applications ported to each; also the unmodified Rust program on one machine |
| **Claimed result** | Eight nodes: throughput 1.33-2.64x GAM and 2.53-29.16x Grappa; average 2.02x over GAM and 9.48x over Grappa; 2.42% slowdown vs the original Rust program on one machine |
| **Workload** | Four applications (including a DataFrame engine and a social-network microservice workload) ported to DRust, GAM and Grappa, scaled from one to eight servers. |
| **Metric** | throughput |
| **Hardware** | 8 nodes, each dual Intel Xeon E5-2640 v3 (16 cores), 128 GB RAM, 40 Gbps Mellanox ConnectX-3 InfiniBand, 100 Gbps InfiniBand switch; hyperthreading and frequency scaling off |
| **OS** | Ubuntu 18.04, Linux 5.14 |
| **Toolchain** | Rust nightly-2023-04-25 (from the repository README) |
| **Measured** | 2024-06 |
| **Last commit** | 2024-06-10 |
| **Platforms** | Linux clusters with InfiniBand (MLNX OFED 4.9, Ubuntu 18.04) |
| **Install** | Research artifact: build from source following the repository's setup guide |
| **Links** | [repository](https://github.com/uclasystem/drust) · [benchmark](https://arxiv.org/html/2406.02803v2) |

## Verdict

The OSDI 2024 paper measures four applications on eight InfiniBand-connected servers and reports DRust's throughput at 1.33-2.64x GAM and 2.53-29.16x Grappa (averages 2.02x and 9.48x), with a 2.42% slowdown against the original program on one machine. Those comparisons are fair within DSM research (the authors ported and tuned each application for each system), but the baselines are other research prototypes, not a default anyone runs, and the artifact is pinned to Ubuntu 18.04, Linux 5.4/5.14, MLNX OFED 4.9 and nightly-2023-04-25 Rust with InfiniBand hardware. The repository has had no commits since June 2024. It is a research result, not a drop-in way to scale Rust code across machines.

**Why tier C:** First-party (the DRust authors). Hardware, network, OS and kernel are stated and an artifact-evaluation guide is public, but the baselines are other research systems and no independent run exists.

## Use it when

- Research on distributed shared memory or language-guided coherence
- You have an InfiniBand cluster and a Rust program written with plain ownership (little shared mutable state)

## Skip it when

- Production scale-out: use explicit distribution (message passing, a dataflow engine, or Dask/Ray-style runtimes)
- Programs built around Mutex-protected shared state, where DRust degenerates to a centralized DSM
- No RDMA network

## How it is fast

Rust's single-writer/multiple-reader ownership tells the runtime when an object can be cached or must move, so coherence needs no directory or invalidation traffic: a mutable borrow moves the object to the writer and changes its address, readers holding stale copies refetch. Threads, channels and locks in the standard library are replaced with distributed versions, and mutexes use one-sided RDMA atomics.

## What it costs

- Requires InfiniBand and a global controller; no ASLR support
- Unsafe code and shared-state-heavy programs lose the coherence advantage

## Problems with the evidence

- First-party benchmark against other research DSMs
- Pinned to 2023 nightly Rust and an Ubuntu 18.04 / MLNX OFED 4.9 stack
- No commits since June 2024

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Our evaluation demonstrated an average of 2.02 × \times and 9.48 × \times (up to 2.64 × \times and 29.16 × \times ) speedup compared with two state-of-the-art DSM systems GAM and Grappa, respectively. Furthermore, DRust incurred a mere 2.42% slowdown compared to the original Rust program on a single machine with sufficient resources.
>
> — [arxiv.org/html/2406.02803v2](https://arxiv.org/html/2406.02803v2)

> On eight nodes, DRust achieves a throughput that is 1.33–2.64 × \times higher than that of GAM, 2.53–29.16 × \times higher than that of Grappa.
>
> — [arxiv.org/html/2406.02803v2](https://arxiv.org/html/2406.02803v2)

> For a fair comparison, we ported the evaluated applications to each baseline system and invested extensive effort in tuning parameters to achieve their best possible performance.
>
> — [arxiv.org/html/2406.02803v2](https://arxiv.org/html/2406.02803v2)

> We evaluated our system on an 8-node cluster, where each node was equipped with dual Intel Xeon E5-2640 v3 processors (16 cores), 128GB of RAM, and a 40 Gbps Mellanox ConnectX-3 InfiniBand network adapter, connected by a Mellanox 100 Gbps InfiniBand switch.
>
> — [arxiv.org/html/2406.02803v2](https://arxiv.org/html/2406.02803v2)

> In cases where data is mostly under shared states (such as Mutex ), DRust degenerates into a traditional DSM system
>
> — [arxiv.org/html/2406.02803v2](https://arxiv.org/html/2406.02803v2)

> - N(>=2) physical servers with infiniband installed - Ubuntu 18.04 - Linux 5.4 Kernel
>
> — [github.com/uclasystem/drust/blob/e8602ff304e742430000d6e0d2221a68ff…](https://github.com/uclasystem/drust/blob/e8602ff304e742430000d6e0d2221a68ff8ee4d6/README.md)

> # fix the toolchain version to nightly-2023-04-25 to avoid dependency errors
>
> — [github.com/uclasystem/drust/blob/e8602ff304e742430000d6e0d2221a68ff…](https://github.com/uclasystem/drust/blob/e8602ff304e742430000d6e0d2221a68ff8ee4d6/README.md)

</details>
