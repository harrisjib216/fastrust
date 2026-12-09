# nabla (GPU tensor and training library, against PyTorch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟡 stale

> Rust GPU tensor library whose 8-12x over PyTorch is Python dispatch overhead on a toy MLP; PyTorch with CUDA Graphs ties it at batch 1.

| | |
|---|---|
| **Beats** | PyTorch 2.7.0 (eager, torch.compile and CUDA Graph) driven from Python |
| **Claimed result** | GH200 480GB, MLP 784→256→128→10 training step: batch 1 nabla eager 66 µs, nabla graph 48 µs, PyTorch eager 767 µs, compile 562 µs, PyTorch CUDA Graph 46 µs; batch 32 96 / 62 / 863 / 578 / 72 µs; batch 1024 108 / 86 / 897 / 591 / 160 µs. Claims: 8.3–11.6× vs PyTorch eager, 5.4–6.8× vs torch.compile, 1.5–2.0× vs PyTorch CUDA Graph at batch≥32 |
| **Workload** | One forward, backward and SGD step of a 784-256-128-10 MLP with MSE loss at batch sizes 1 to 1024 |
| **Metric** | time per training step (µs) |
| **Hardware** | NVIDIA GH200 480GB |
| **Toolchain** | CUDA 12.8; PyTorch 2.7.0+cu128, triton 3.6.0 |
| **Last commit** | 2026-03-09 |
| **Platforms** | CPU, or one GPU backend chosen at compile time: CUDA (NVIDIA), HIP (AMD) or wgpu (Vulkan, Metal, DX12) |
| **Install** | git dependency: nabla = { git = "https://github.com/fumishiki/nabla", features = ["cpu"] } |
| **Links** | [repository](https://github.com/fumishiki/nabla) · [benchmark](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/README.md) |

## Verdict

The 8.3-11.6x is one full training step of a tiny 784-256-128-10 MLP, where PyTorch eager spends its ~770-900 µs on Python and ATen dispatch rather than GPU work; once PyTorch replays the step as a CUDA Graph it takes 46 µs at batch 1, level with nabla's 48 µs graph. Against PyTorch CUDA Graph nabla's graph mode is ahead by 72 vs 62 µs (about 1.16x, derived from page data) at batch 32, not the stated 1.5-2.0x, and by about 1.86-1.97x at batch 128-1024. Nothing larger than this MLP is benchmarked, and the crates are installed from git.

**Why tier C:** First-party; the Rust and PyTorch scripts and the raw CSV are in the repository and the GPU, CUDA and PyTorch versions are given, but the workload is a single toy model and run counts are not stated.

## Use it when

- Training small models from Rust where per-op launch overhead dominates
- You want PyTorch-like tensors in Rust with compile-time backend selection

## Skip it when

- Large models, where GPU kernel time dominates and no comparison is published
- You already capture CUDA Graphs or use torch.compile in PyTorch

## How it is fast

Rust calls the CUDA runtime directly with no interpreter or ATen dispatch per op, fuses element-wise chains and loss/optimizer updates into single kernels, and replays captured CUDA Graphs.

## What it costs

- Not published on crates.io; git dependency only

## Problems with the evidence

- Single toy MLP benchmark on one GH200
- PyTorch CUDA Graph matches nabla at batch 1 and trails by 1.16x at batch 32

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> **Benchmark on GH200 480GB (CUDA 12.8, PyTorch 2.7.0)**
>
> — [github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf1265096…](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/README.md)

> | 1 | 66 µs | **48 µs** | 767 µs | 562 µs | 46 µs | **11.6×** | | 32 | 96 µs | **62 µs** | 863 µs | 578 µs | 72 µs | **9.0×** |
>
> — [github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf1265096…](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/README.md)

> | 1024 | 108 µs | **86 µs** | 897 µs | 591 µs | 160 µs | **8.3×** |
>
> — [github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf1265096…](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/README.md)

> > Model: MLP 784→256→128→10, MSE sum loss, SGD. > PyTorch 2.7.0+cu128 / triton 3.6.0.
>
> — [github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf1265096…](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/README.md)

> nabla eager is **8.3–11.6× faster** than PyTorch eager, and **5.4–6.8× faster** than `torch.compile`. nabla CUDA Graph beats PyTorch CUDA Graph by **1.5–2.0×** at batch≥32.
>
> — [github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf1265096…](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/README.md)

> Every PyTorch kernel launch travels through the Python interpreter, ATen dispatch, and the GIL — roughly 7 µs of CPU overhead per op.
>
> — [github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf1265096…](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/README.md)

> batch_size,nabla_eager_us,nabla_graph_us,pytorch_eager_us,pytorch_graph_us 1,66,48,767,46 32,96,62,863,72 128,88,65,867,128
>
> — [github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf1265096…](https://github.com/fumishiki/nabla/blob/12a944be50e579440e613e05cbaf12650961fcd3/assets/benchmark_mlp.csv)

</details>
