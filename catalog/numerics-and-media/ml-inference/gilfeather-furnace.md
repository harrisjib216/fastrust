# Furnace (pure-Rust model server for Burn models, HTTP and gRPC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [ML inference and tokenizers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust server for Burn models that loads ResNet-18 in 1 ms vs 135 ms for ONNX Runtime with less memory, though ONNX Runtime's CPU inference was about 15% faster.

| | |
|---|---|
| **Beats** | ONNX Runtime 1.31 through the ort crate, and FastAPI + ONNX Runtime, on the same resnet18-v1-7 model |
| **Claimed result** | Model load 1 ms vs 135 ms (ONNX Runtime) and 1,761 ms (FastAPI + ONNX Runtime); peak private memory 81 MB vs 140 MB and 693 MB; batch-1 inference 8.6 ms vs 7.4 ms (ONNX Runtime faster) and 19.2 ms (tract, 16 threads) |
| **Workload** | ResNet-18 (ONNX Model Zoo resnet18-v1-7) on one 224x224 image, batch 1 and 4; 10 warm-up and 50 timed runs per batch size, median of three such runs; load time and memory per engine process |
| **Metric** | median and p95 latency (ms), images/s, load time, peak working set and private memory |
| **Hardware** | AMD Ryzen 9 7940HS (8 cores, 16 threads), 30 GB RAM |
| **OS** | Windows 11 |
| **Toolchain** | Rust 1.99, release builds with fat LTO; Furnace 0.9.0 on Burn 0.22, ort 2.0.0-rc.14 with ONNX Runtime 1.31, tract-onnx 0.23.8 |
| **Measured** | 2026-10-19 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux, macOS and Windows; x86_64 and Arm |
| **Install** | cargo add furnace-server (CLI: cargo install furnace-cli) |
| **Links** | [repository](https://github.com/Gilfeather/furnace) · [documentation](https://github.com/Gilfeather/furnace#readme) · [benchmark](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md) |

## Verdict

In a well-documented same-machine comparison, Furnace loaded ResNet-18 in 1 ms against ONNX Runtime's 135 ms (and 1,761 ms for FastAPI + ONNX Runtime to its first healthy response), with 81 MB private memory against 140 MB and 693 MB and a 3.8 MB binary against 41.7 MB. That start-up and footprint claim holds. On steady-state inference ONNX Runtime was faster: 7.4 ms against 8.6 ms median at batch 1, and the README itself says ONNX Runtime's kernels are faster on a CPU. Furnace beat tract (19.2 ms at 16 threads).

**Why tier A:** First-party, but the harness is a public Cargo workspace with download and run steps, and the CPU, OS, Rust version, LTO setting, every engine's version, warm-up and run counts are stated.

## Use it when

- Cold-start time matters, as in scale-to-zero or serverless deployment
- You want a small pure-Rust inference server embedded in an axum app

## Skip it when

- You need the highest steady-state CPU throughput for ONNX models: ONNX Runtime was faster
- Your models are not convertible to Burn

## How it is fast

Models are compiled to Burn ahead of time and weights are memory-mapped from a .bpk file, so start-up does no graph parsing or optimization and the weights are shared between processes instead of counted as private memory.

## What it costs

- A build step converts ONNX to Burn, so models are fixed at compile time

## Problems with the evidence

- First-party; one laptop under Windows 11, with about ±10% run-to-run variation
- Load time compares a precompiled Burn model with engines that parse ONNX at start-up

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | **Furnace** | all | 8.6 / 10.7 ms | 26.3 / 30.0 ms | 116 / 152 |
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> | ONNX Runtime | default (physical cores) | 7.4 / 7.9 ms | 25.6 / 26.5 ms | 135 / 156 |
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> | tract | 16 | 19.2 / 20.4 ms | 232.2 / 248.2 ms | 52 / 17 |
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> | **Furnace** | **1 ms** | 20 ms | **130 MB** | **81 MB** | **3.8 MB** + 46 MB `.bpk` | yes |
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> | ONNX Runtime | 135 ms | 7 ms | 153 MB | 140 MB | 41.7 MB + 47 MB `.onnx` | no (C++) | | FastAPI + ONNX Runtime | 1,761 ms | 10 ms | 213 MB | 693 MB |
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> Setup: AMD Ryzen 9 7940HS (8 cores, 16 threads), 30 GB RAM, Windows 11, Rust 1.99, release builds with fat LTO. Measured 2026-10-19.
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> Each engine runs in its own process: 10 warm-up runs, then 50 timed runs per batch size.
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> Furnace memory-maps its weights,   so the 46 MB of weights count towards the working set but not towards private memory
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/docs/PERFORMANCE.md)

> For ONNX models, compiled to Burn, ONNX Runtime's kernels are faster on a CPU
>
> — [github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f361…](https://github.com/Gilfeather/furnace/blob/abfa9cc993e6fb511d0ff5d1dd31f36156445523/README.md)

</details>
