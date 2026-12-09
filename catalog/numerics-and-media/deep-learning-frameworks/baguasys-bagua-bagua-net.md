# Bagua-Net (Rust NCCL network plugin from Bagua)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (C++ shim implementing the NCCL net plugin ABI)` · `MIT` · 🟡 stale

> Rust replacement for NCCL's TCP transport that balances traffic across sockets; its authors measured VGG16 training on 32 V100s over Ethernet at 4046.6 vs 2744.9 images/s.

| | |
|---|---|
| **Beats** | NCCL's built-in TCP socket transport (NCCL 2.10.3 in the instructions), as used by PyTorch DDP and Bagua without the plugin |
| **Claimed result** | VGG16 on 4x8 V100: 4046.6 img/s with Bagua-Net vs 2744.9 img/s with NCCL's default TCP transport (about 1.47x, derived from page data); README: AllReduce throughput improved by 50% and end-to-end more than 35% faster; tutorial: communication efficiency increased by 83%, end-to-end by 35% |
| **Workload** | Synthetic data-parallel VGG16 training benchmark (synthetic_benchmark.py) on 32 GPUs across 4 nodes; nccl-tests all_reduce_perf for AllReduce |
| **Metric** | Training throughput (images per second, all GPUs); AllReduce bus bandwidth |
| **Hardware** | 4 nodes x 8 NVIDIA V100 GPUs, 100 Gb Ethernet |
| **OS** | Linux |
| **Measured** | 2021 |
| **Last commit** | 2024-08-01 |
| **Platforms** | Linux with NVIDIA GPUs and NCCL 2.6.4 or later; TCP networks only |
| **Install** | Build rust/bagua-net (cd cc && make), point BAGUA_NET_LIBRARY_PATH at it, or launch with bagua.distributed.launch --enable_bagua_net |
| **Links** | [repository](https://github.com/BaguaSys/bagua) · [documentation](https://tutorials-8ro.pages.dev/more-optimizations/bagua-net) · [benchmark](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md) |

## Verdict

The published run, VGG16 on four 8-GPU V100 nodes over 100 Gb Ethernet, goes from 2744.9 to 4046.6 images/s with the plugin, about 1.47x. The project's own summaries disagree about the size of the win (AllReduce '50%' in the README, communication '83%' and end-to-end '35%' in the tutorial, while the logs show 47%), the numbers are first-party from 2021, the gain applies only to TCP clusters (not InfiniBand/RoCE, where NCCL uses RDMA), and the project has been idle since 2023.

**Why tier C:** First-party logs with GPU count, GPU model and network named and the benchmark script linked, but no NCCL/PyTorch versions for the reported run and a single iteration log per configuration.

## Use it when

- Data-parallel GPU training over plain TCP/Ethernet between nodes, where communication is the bottleneck
- Large fused gradient buffers (the tutorial says the gain appears above about 10 MB per message)

## Skip it when

- Nodes are connected by InfiniBand or RoCE, where NCCL uses RDMA and the plugin does not apply
- Single-node training over NVLink or PCIe
- You need a maintained component: the project has been idle since 2023

## How it is fast

Implements NCCL's network-plugin interface in Rust and replaces NCCL's socket transport, spreading each transfer over several TCP streams and scheduling them for fairness so parallel streams contend less for the link.

## What it costs

- Only AllReduce over TCP is accelerated; other collectives and RDMA are not supported
- An extra native library has to be built and loaded into NCCL

## Problems with the evidence

- First-party 2021 numbers; the README, tutorial and logs give three different percentages for the same comparison
- The README's comparison with 'other distributed solutions (such as PyTorch DDP)' is the same run against NCCL's default transport, not a DDP run
- NCCL's socket transport has had several releases since NCCL 2.10

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> By optimizing the fairness among multiple TCP streams, Bagua-Net can improve the overall throughput under TCP network by more than 30% for typical distributed learning tasks.
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> On 4 nodes, each one equipped with 8 V100 GPUs and 100Gb ethernet connection, [the throughput of AllReduce can be improved by 50%]
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> with Bagua-Net enabled, Bagua can be more than 35% faster than other distributed solutions (such as PyTorch DDP):
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> Total img/sec on 32 GPU(s): 4046.6 +-205.2
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> # VGG16 on 4x8xV100 baseline
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> Total img/sec on 32 GPU(s): 2744.9 +-122.3
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> git clone https://github.com/NVIDIA/nccl.git && cd nccl && git checkout v2.10.3-1
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> Bagua-Net currently only accelerates AllReduce on TCP. Support for other operations and RDMA is still under development.
>
> — [github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75c…](https://github.com/BaguaSys/bagua/blob/3e480d294dde311c99de64eb6e4247e3f75cecee/rust/bagua-net/README.md)

> the communication efficiency can be increased by 83%
>
> — [tutorials-8ro.pages.dev/more-optimizations/bagua-net](https://tutorials-8ro.pages.dev/more-optimizations/bagua-net)

> the end2end training throughput can be increased by 35%
>
> — [tutorials-8ro.pages.dev/more-optimizations/bagua-net](https://tutorials-8ro.pages.dev/more-optimizations/bagua-net)

> # VGG16 on 4x8xV100 NCCL default implementation
>
> — [tutorials-8ro.pages.dev/more-optimizations/bagua-net](https://tutorials-8ro.pages.dev/more-optimizations/bagua-net)

> The actual communication packets will be larger than 10MB. In this range, Bagua-Net has better performance than NCCL-TCP.
>
> — [tutorials-8ro.pages.dev/more-optimizations/bagua-net](https://tutorials-8ro.pages.dev/more-optimizations/bagua-net)

</details>
