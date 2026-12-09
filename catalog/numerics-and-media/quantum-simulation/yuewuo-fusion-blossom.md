# fusion-blossom (parallel MWPM decoder for quantum error correction)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Quantum circuit simulation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (with Python bindings)` · `MIT` · 🟢 active

> Exact MWPM decoder that splits the decoding graph across threads, reaching 95 ns per defect on 64 threads, though its authors say single-threaded PyMatching V2 is 5x to 20x faster.

| | |
|---|---|
| **Beats** | PyMatching V2 (sparse blossom, C++), the standard minimum-weight perfect matching decoder used with Stim |
| **Claimed result** | Circuit-level noise p = 0.001, d = 21, 100000 measurement rounds: single-thread 3.9us per defect vertex (13us per round); 64 threads 95ns per defect vertex (0.3us per round); streaming latency 0.7ms. PyMatching V2 single-thread is "about 5x-20x" faster than fusion-blossom; unsafe Rust adds "1.5x-3x". The 64-thread run is 41x the single-thread rate per defect (derived from page data) |
| **Workload** | Decoding a distance-21 rotated CSS surface code under circuit-level noise (p = 0.001) over 100,000 measurement rounds |
| **Metric** | decoding time per defect vertex and per measurement round; streaming latency |
| **Measured** | 2023-05 |
| **Last commit** | 2026-07-12 |
| **Platforms** | Linux, macOS, Windows; Python package on PyPI |
| **Install** | cargo add fusion-blossom (or pip install fusion-blossom) |
| **Links** | [repository](https://github.com/yuewuo/fusion-blossom) · [documentation](https://docs.rs/fusion-blossom) · [benchmark](https://github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032efbf2fa5f66d0/README.md) |

## Verdict

Its speed comes from parallelism and streaming latency (95 ns per defect on 64 threads, 0.7 ms latency regardless of rounds), but the authors themselves write that PyMatching V2 has "about 5x-20x" better single-thread performance and that users "should use PyMatching for better CPU efficiency in large-scale simulations". It beats the default only when many cores are thrown at one decoding problem.

**Why tier C:** First-party; benchmark scripts for the paper are in the repository and the method is in a peer-reviewed paper (arXiv 2305.08307), but the README states no hardware and gives the PyMatching comparison only as a range.

## Use it when

- You need low-latency streaming MWPM decoding or can dedicate many cores to one long decoding problem
- You want its visualizer and tutorials for teaching the blossom algorithm

## Skip it when

- You run large Monte Carlo QEC simulations on CPU, where the authors recommend PyMatching for efficiency

## How it is fast

A sparse decoding graph (borrowed from Union-Find decoders) avoids building the complete syndrome graph, and the "fusion" operation lets independent partitions of the measurement history be solved in parallel and merged, which also enables streaming decoding with bounded latency.

## What it costs

- Needs a user-supplied partition strategy for the parallel solver
- Lower CPU efficiency than PyMatching for the same work

## Problems with the evidence

- The authors concede PyMatching V2 is 5x-20x faster single-threaded
- The unsafe-Rust speedups are not enabled in the Python package
- Headline numbers come from the 2023 paper setup; no hardware is given in the README

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> - In circuit-level noise model with **$p$ = 0.001**, code distance **$d$ = 21**, rotated CSS code, 100000 measurement rounds   - single-thread: **3.9us per defect vertex** or 13us per measurement round   - 64-threads: 95ns per defect vertex or **0.3us per measurement round**   - in streaming mode, the latency is **0.7ms regardless of rounds of measurement**
>
> — [github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032ef…](https://github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032efbf2fa5f66d0/README.md)

> It's impressive to see that they have much better single-thread performance than fusion-blossom (about 5x-20x speedup).
>
> — [github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032ef…](https://github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032efbf2fa5f66d0/README.md)

> We use `unsafe` Rust to improve the speed by 1.5x-3x but these features are not yet enabled in the Python library and only available when using the native Rust library.
>
> — [github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032ef…](https://github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032efbf2fa5f66d0/README.md)

> For now, user should use PyMatching for better CPU efficiency in large-scale simulations
>
> — [github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032ef…](https://github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032efbf2fa5f66d0/README.md)

> Our paper is out on arXiv! [https://arxiv.org/abs/2305.08307](https://arxiv.org/abs/2305.08307)
>
> — [github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032ef…](https://github.com/yuewuo/fusion-blossom/blob/fa690600e4db8462ccb2a50a032efbf2fa5f66d0/README.md)

</details>
