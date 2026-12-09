# RBFRT (Rust Barefoot Runtime control-plane library for Intel Tofino)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Packet parsing, capture and eBPF](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust control-plane library for Intel Tofino P4 switches; 21-52% faster single-entry table inserts than the SDE's Python library, much more with its batch API.

| | |
|---|---|
| **Beats** | The Barefoot Runtime (bfrt_grpc) Python library shipped with the Intel Tofino SDE, speaking the same gRPC protocol |
| **Claimed result** | Single-entry inserts: Rust 1134 entries/s (local) and 671 (remote) vs Python 746 and 553, stated as 48% and 21% more (local gain about 52% from the page's own rates, derived from page data); response time 0.88 vs 1.34 ms and 1.49 vs 1.8 ms (34% and 17% lower). Batched Rust inserts reach 52 832 entries/s (local) and 49 136 (remote), a mode the Python library does not support |
| **Workload** | Inserting 30,000 exact-match entries into one match-action table of a simple firewall P4 program on an Intel Tofino, with batch sizes from 1 to 30,000; controller on the switch CPU (local) or on a server over a 100 Gb/s link (remote); 100 runs per configuration. |
| **Metric** | throughput (table entries inserted per second) and request response time |
| **Hardware** | Intel Tofino switch (local controller on its CPU); remote controller on Intel Xeon Gold 6134 @ 3.20 GHz (four cores), 16 GB RAM, Mellanox ConnectX-5 |
| **OS** | Ubuntu 22.04.1 (remote controller) |
| **Measured** | 2025-01 |
| **Last commit** | 2026-07-10 |
| **Platforms** | Any host that can reach a Tofino's BF Runtime gRPC server |
| **Install** | cargo add rbfrt |
| **Links** | [repository](https://github.com/uni-tue-kn/rbfrt) · [documentation](https://uni-tue-kn.github.io/rbfrt/rbfrt/) · [benchmark](https://arxiv.org/html/2501.17271v4) |

## Verdict

Inserting 30,000 match-action table entries one per request, the Rust controller reached 1134 entries/s locally on the switch CPU and 671 remotely, against 746 and 553 for the Python library; per-request response time fell from 1.34 to 0.88 ms locally and 1.8 to 1.49 ms remotely. The paper calls the local gain 48%, but its own rates give about 52% (derived from page data); the remote gain is 21%. The much larger rates with batching (52,832 entries/s) come from a batch API the Python library lacks, so they are a feature difference, not a like-for-like speedup. The gains are modest because each request is bounded by gRPC round trips to the switch.

**Why tier C:** First-party (the RBFRT authors). The testbed server, OS and link are stated, with 100 runs and confidence intervals, but no Rust or SDE versions, and results are mostly in figures.

## Use it when

- Writing Tofino controllers that install many table entries or react quickly to digests
- You want a typed, memory-safe alternative to the SDE's Python scripts

## Skip it when

- Occasional manual configuration, where the shipped Python shell is enough
- Non-Tofino P4 targets (use a P4Runtime client)

## How it is fast

Builds the BF Runtime protobuf messages in compiled Rust instead of the Python library's per-call object construction, and can pack many table entries into one gRPC write request, amortizing the round trip that bounds single-entry inserts.

## What it costs

- Tied to Intel's Tofino and its BF Runtime protobuf definitions

## Problems with the evidence

- First-party benchmark on one P4 program
- The stated 48% local gain does not match the page's own rates (about 52%)
- Batched rates have no Python counterpart

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> The local and remote Python controller with single-entry requests achieve a rate of 746 entries / s 746\text{\,}\mathrm{e}\mathrm{n}\mathrm{t}\mathrm{r}\mathrm{i}\mathrm{e}\mathrm{s}\mathrm{/}\mathrm{s} and 553 entries / s 553\text{\,}\mathrm{e}\mathrm{n}\mathrm{t}\mathrm{r}\mathrm{i}\mathrm{e}\mathrm{s}\mathrm{/}\mathrm{s} , respectively. The Rust Barefoot Runtime controller with single-entry ins…
>
> — [arxiv.org/html/2501.17271v4](https://arxiv.org/html/2501.17271v4)

> the insertion rate reaches 52 832 entries / s 52\,832\text{\,}\mathrm{e}\mathrm{n}\mathrm{t}\mathrm{r}\mathrm{i}\mathrm{e}\mathrm{s}\mathrm{/}\mathrm{s} for the local and 49 136 entries / s
>
> — [arxiv.org/html/2501.17271v4](https://arxiv.org/html/2501.17271v4)

> The average response time for the local and remote Python controller is 1.34 ms 1.34\text{\,}\mathrm{m}\mathrm{s} and 1.8 ms 1.8\text{\,}\mathrm{m}\mathrm{s} , respectively. The corresponding values for the Rust controller (for a single entry) are 0.88 ms 0.88\text{\,}\mathrm{m}\mathrm{s} and 1.49 ms 1.49\text{\,}\mathrm{m}\mathrm{s} , which is a reduction of 34% and 17% compared to Python.
>
> — [arxiv.org/html/2501.17271v4](https://arxiv.org/html/2501.17271v4)

> rust barefoot runtime features batch configuration which is not supported by the python library and leads to significantly larger insertion rates for table entries.
>
> — [arxiv.org/html/2501.17271v4](https://arxiv.org/html/2501.17271v4)

> The remote controller runs on a server with Ubuntu 22.04.1, an Intel(R) Xeon(R) Gold 6134 CPU @ 3.20 GHz, four cores, 16 GB of RAM, and a Mellanox(R) ConnectX-5 NIC.
>
> — [arxiv.org/html/2501.17271v4](https://arxiv.org/html/2501.17271v4)

> For any batch size, 100 runs were conducted.
>
> — [arxiv.org/html/2501.17271v4](https://arxiv.org/html/2501.17271v4)

> The RBFRT is a Rust-based control plane library. It provides a fast and memory-safe interface to configure the Intel Tofino.
>
> — [github.com/uni-tue-kn/rbfrt/blob/19cc0804fe40878d06266f7c2b04aa9283…](https://github.com/uni-tue-kn/rbfrt/blob/19cc0804fe40878d06266f7c2b04aa928316f031/README.md)

</details>
