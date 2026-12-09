# cuda-oxide (Rust-to-PTX compiler backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [GPU compute and graphics APIs](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> NVIDIA's rustc backend for writing CUDA kernels in Rust; an independent study puts it at parity to 41% slower than hand-written CUDA C++, never faster.

| | |
|---|---|
| **Beats** | Hand-written CUDA C++ for the same hash-blocked TSDF fusion kernels (Triton as a third arm) |
| **Claimed result** | Full integrate path (Rust / CUDA C++ time): 1.01x-1.11x across twelve cells, e.g. 0.396 ms vs 0.388 ms on an RTX 5070 Ti; allocate stage 1.12x-1.41x on real data, 1.02x-3.34x over all cells; Triton 2.6x-2.9x on totals |
| **Workload** | Hash-blocked TSDF volume fusion (open-addressed hash table with compare-exchange insertion, then band accumulation) on TartanAir depth frames and synthetic scenes, nineteen workload cells, median of three passes. |
| **Metric** | time (kernel time, Rust/CUDA C++ ratio) |
| **Hardware** | NVIDIA RTX 5070 Ti and RTX 5060 |
| **Toolchain** | cuda-oxide at commit 2db9713 |
| **Measured** | 2026-08 |
| **Last commit** | 2026-12-09 |
| **Platforms** | NVIDIA GPUs (PTX), Linux |
| **Install** | Use the cargo oxide helper from the repository; it manages a pinned Rust toolchain |
| **Links** | [repository](https://github.com/NVlabs/cuda-oxide) · [benchmark](https://arxiv.org/html/2608.08287v1) |

## Verdict

An independent study found no speed advantage: Rust compiled by cuda-oxide was 1.01x to 1.11x the time of CUDA C++ on the full integrate path and 1.12x to 1.41x on the irregular hash-insert stage with real depth data (up to 3.34x on the smallest synthetic cell). Its kernel issued fewer instructions but was slower because a type-correct GPU-scope atomic load bypasses L1, and parity needed one idiom corrected.

**Why tier B:** Independent single-author study of cuda-oxide at a pinned commit, on two named GPUs with correctness-gated timing; no compiler versions are stated.

## Use it when

- Writing CUDA kernels in Rust where staying within a few percent of CUDA C++ is acceptable

## Skip it when

- Contended atomic-heavy kernels where an extra 12-41% matters, unless you hand-tune the atomic load idiom

## How it is fast

Compiles Rust kernel functions straight to PTX through a custom rustc backend, so performance tracks what the equivalent CUDA C++ would compile to; atomics' memory scope decides cache behaviour.

## What it costs

- Type-correct GPU-scope atomic loads bypass L1 on every access

## Problems with the evidence

- One workload family, two consumer GPUs
- Measured at commit 2db9713; a related lowering fix for scoped atomics was merged later

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Rust lands within 1–3% of CUDA C++ on real depth data and Triton at 2.6 2.6 – 2.9 × 2.9\times .
>
> — [arxiv.org/html/2608.08287v1](https://arxiv.org/html/2608.08287v1)

> Rust does not show the same effect, spanning 1.12 1.12 – 1.41 × 1.41\times on real data against 1.02 1.02 – 3.34 3.34 overall.
>
> — [arxiv.org/html/2608.08287v1](https://arxiv.org/html/2608.08287v1)

> RetroOffice P000, warm RTX 5070 Ti 0.388 0.396 1.02 1.132 2.92 RetroOffice P000, warm RTX 5060 0.763 0.768 1.01 2.229 2.92
>
> — [arxiv.org/html/2608.08287v1](https://arxiv.org/html/2608.08287v1)

> Sphere, 320k points RTX 5070 Ti 0.278 0.308 1.11 0.828 2.98
>
> — [arxiv.org/html/2608.08287v1](https://arxiv.org/html/2608.08287v1)

> Rust’s cost was invisible in every instruction count: its kernel issues fewer instructions, fewer compare-exchanges and fewer registers at identical occupancy, and was still slower. Hardware counters located it in L1 residency.
>
> — [arxiv.org/html/2608.08287v1](https://arxiv.org/html/2608.08287v1)

> Rust lands within a few percent of hand-written CUDA C++ on real data once a single idiom is corrected
>
> — [arxiv.org/html/2608.08287v1](https://arxiv.org/html/2608.08287v1)

> cuda-oxide: a Rust to PTX compiler . Note: https://github.com/NVlabs/cuda-oxide Measured at commit 2db9713
>
> — [arxiv.org/html/2608.08287v1](https://arxiv.org/html/2608.08287v1)

</details>
