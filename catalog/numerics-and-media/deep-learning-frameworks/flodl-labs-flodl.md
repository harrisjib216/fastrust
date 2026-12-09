# floDl (Rust deep learning framework on libtorch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (over the libtorch C++ library)` · `MIT OR Apache-2.0` · 🟢 active

> Rust deep learning framework on libtorch; training epochs ran up to 31% faster than eager PyTorch on dispatch-bound models and tied on compute-bound ones.

| | |
|---|---|
| **Beats** | PyTorch 2.10.0 in eager mode from Python, same CUDA kernels (no torch.compile, CUDA Graphs or mixed precision on either side) |
| **Claimed result** | Median epoch time, PyTorch vs flodl (v0.3.0, April 2026): transformer 3183.0 ms vs 2199.8 ms (-31%), mlp 291.1 ms vs 207.0 ms (-29%), residual_tower 406.9 ms vs 309.7 ms (-24%), gru_seq 1105.1 ms vs 1057.5 ms (-4%), lstm_seq 692.3 ms vs 692.3 ms (0%), convnet 1298.0 ms vs 1298.2 ms (0%) |
| **Workload** | Training epochs of 10 small and medium models (transformer, MLP, residual tower, GRU and LSTM sequences, convnet, MoE routing and loop models) with identical architectures and hyperparameters; median of 10 interleaved rounds, best of 3 runs per round |
| **Metric** | time per epoch (median) |
| **Hardware** | NVIDIA GeForce RTX 5060 Ti (16 GB), AMD Ryzen 7 7800X3D |
| **OS** | Ubuntu 24.04 (Docker on WSL2) |
| **Toolchain** | Rust 1.94.0; CUDA 12.8; PyTorch 2.10.0+cu128; flodl 0.3.0 |
| **Measured** | 2026-04 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux and Windows (WSL2) with CUDA or ROCm GPUs; CPU builds; needs libtorch |
| **Install** | cargo add flodl (plus libtorch, which ./fdl setup downloads) |
| **Links** | [repository](https://github.com/flodl-labs/flodl) · [documentation](https://docs.rs/flodl) · [benchmark](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md) |

## Verdict

Training epochs ran 4% to 31% faster than PyTorch on 8 of 10 models and tied on the two compute-bound ones (convnet, lstm_seq), with no regressions. The gain is framework overhead between kernel launches, so it is largest on dispatch-bound models and vanishes when the GPU is saturated.

**Why tier A:** First-party, but the suite ships in the repository and runs in Docker, with 10 interleaved rounds, locked GPU clocks, and the GPU, CPU, driver, CUDA, PyTorch and Rust (1.94.0) versions stated.

## Use it when

- Your models are dispatch-bound (many small kernels per step: small transformers, MLPs, recurrent or looped graphs) and you can train from Rust
- You want steadier epoch times without Python GC pauses

## Skip it when

- Your model is compute-bound (large convnets, LSTMs here), where it tied PyTorch
- You rely on torch.compile, CUDA Graphs or the Python ecosystem; the benchmark turned these off on both sides

## How it is fast

Both sides call the same libtorch CUDA kernels; floDl removes the Python interpreter, garbage collector and per-op dispatch between kernel launches, and adds pre-computed graph routing and cached execution buffers, so small, launch-heavy models keep the GPU busier.

## What it costs

- Smaller ecosystem than PyTorch: fewer layers, pretrained models and tools
- Still depends on the large libtorch C++ distribution

## Problems with the evidence

- The published table is from flodl v0.3.0; the README says a fresh run on 0.9.0 follows the release
- PyTorch ran in eager mode without torch.compile or CUDA Graphs, which target the same launch overhead
- One GPU and one host, under WSL2

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> ## Results (v0.3.0 - April 2026)
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | transformer | 3183.0 ms | 2199.8 ms | **-31%** |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | mlp | 291.1 ms | 207.0 ms | **-29%** |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | residual_tower | 406.9 ms | 309.7 ms | **-24%** |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | gru_seq | 1105.1 ms | 1057.5 ms | **-4%** |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | lstm_seq | 692.3 ms | 692.3 ms | 0% |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | convnet | 1298.0 ms | 1298.2 ms | 0% |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | PyTorch | 2.10.0+cu128 | | Rust | 1.94.0 | | CUDA | 12.8 (runtime) | | GPU | NVIDIA GeForce RTX 5060 Ti (16 GB) |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> | CPU | AMD Ryzen 7 7800X3D |
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> The benchmark suite does not enable CUDA Graphs, mixed precision, or channels-last format to ensure a fair apples-to-apples comparison with standard PyTorch.
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/docs/benchmark.md)

> clocks (RTX 5060 Ti, v0.3.0 vs PyTorch 2.10.0; a fresh run on 0.9.0 follows the release):
>
> — [github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d37…](https://github.com/flodl-labs/flodl/blob/f18be6e1d2d1593c01133e09d5bdeb8d375678a5/README.md)

</details>
