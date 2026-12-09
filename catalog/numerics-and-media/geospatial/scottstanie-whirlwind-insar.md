# Whirlwind (InSAR phase unwrapping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust, with Python bindings and a CLI` · `BSD-3-Clause OR Apache-2.0` · 🟢 active

> Rust minimum-cost-flow InSAR phase unwrapper; 28x faster than single-tile SNAPHU on a 74-Mpixel interferogram with 40% of its peak memory, about 5.6x faster than tiled SNAPHU.

| | |
|---|---|
| **Beats** | SNAPHU (C), the standard statistical-cost network-flow phase unwrapper, run single-tile and tiled |
| **Claimed result** | Ridgecrest 74-Mpixel interferogram: Whirlwind 209 s vs single-tile SNAPHU 5823 s (28x) and tiled SNAPHU 1166 s, peak memory 40% of SNAPHU's; seven NISAR Antarctic frames: median 21x faster, 4.4 min vs 1.9 h in total; Sentinel-1 time series: 6 hours on 4 CPUs vs 26 hours on 10 CPUs for tiled SNAPHU |
| **Workload** | 2-D phase unwrapping of large interferograms: a 74-Mpixel Sentinel-1 frame of the 2019 Ridgecrest earthquakes, seven 14-25 Mpixel NISAR frames, and a full Sentinel-1 time-series stack |
| **Metric** | wall time and peak memory |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-29 |
| **Platforms** | PyPI wheels (whirlwind-insar), Docker image, Rust CLI from source |
| **Install** | pip install whirlwind-insar |
| **Links** | [repository](https://github.com/scottstanie/whirlwind-insar) · [documentation](https://arxiv.org/abs/2609.36267) · [benchmark](https://arxiv.org/abs/2609.36267) |

## Verdict

The paper backs the README: on a 74-Mpixel Sentinel-1 interferogram Whirlwind took 209 s and 8.7 GB against 5823 s and 21.2 GB for single-tile SNAPHU (28x), and on seven NISAR Antarctic frames it ran a median 21x faster (12-132x) while matching 99.4% of SNAPHU's integer-cycle assignments. Against SNAPHU's 5x5 tiled mode (1166 s) the gain is about 5.6x, so 'one to two orders of magnitude' applies to single-tile SNAPHU.

**Why tier C:** First-party arXiv preprint with open code and public data; the hardware and SNAPHU build used for the timings are not stated in the paper.

## Use it when

- Unwrapping large or many interferograms where SNAPHU dominates processing time or memory
- Production pipelines (NISAR, Sentinel-1) that need lower-memory, single-tile unwrapping

## Skip it when

- You need SNAPHU's exact solutions for continuity with existing products
- Small interferograms where SNAPHU already finishes quickly

## How it is fast

Costs are fixed likelihood ratios from multilook phase statistics stored in a compact integer lookup table, so the problem stays a linear min-cost flow solved by a parallel-augmenting successive-shortest-path solver with Dial bucket queues, instead of SNAPHU's iterative relinearized network optimization.

## What it costs

- Different cost model from SNAPHU, so unwrapped results are not identical

## Problems with the evidence

- Authors' preprint, not yet peer reviewed; hardware for timings not stated
- Headline 28x is against single-tile SNAPHU; tiled SNAPHU took 1166 s, about 5.6x slower (derived)
- Agreement with SNAPHU on NISAR products was above 99% of pixels for 93% of 6,014 products, not all

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> On a 74-Mpixel Sentinel-1 interferogram of the 2019 Ridgecrest earthquakes, Whirlwind runs in 209 s, 28x faster than single-tile SNAPHU, while using 40% of the peak memory.
>
> — [arxiv.org/abs/2609.36267](https://arxiv.org/abs/2609.36267)

> on seven challenging 77-MHz Antarctic frames, Whirlwind ran a median 21x faster than SNAPHU while matching 99.4% of its integer-cycle assignments.
>
> — [arxiv.org/abs/2609.36267](https://arxiv.org/abs/2609.36267)

> Whirlwind unwraps the frame in a single tile in 209 s (3.5 minutes) and uses 8.7 GB of RAM. Single-tile SNAPHU takes 5823 s (97 minutes) and 21.2 GB
>
> — [arxiv.org/html/2609.36267v1](https://arxiv.org/html/2609.36267v1)

> tiled configuration with single-tile reoptimization takes 1166 s and 10.2 GB.
>
> — [arxiv.org/html/2609.36267v1](https://arxiv.org/html/2609.36267v1)

> The combined runtime of all seven frames for Whirlwind is 4.4 min, compared with 1.9 h for SNAPHU
>
> — [arxiv.org/html/2609.36267v1](https://arxiv.org/html/2609.36267v1)

> took 26 hours using 10 CPUs (two interferograms and ten total tile processes running concurrently). Whirlwind took 6 hours total using 4 CPUs
>
> — [arxiv.org/html/2609.36267v1](https://arxiv.org/html/2609.36267v1)

> It runs one to two orders of magnitude faster than single-tile SNAPHU, with less than half the peak memory.
>
> — [github.com/scottstanie/whirlwind-insar/blob/0ff1df60de3d44699da2fcf…](https://github.com/scottstanie/whirlwind-insar/blob/0ff1df60de3d44699da2fcf801bd5cf02ceda8c7/README.md)

</details>
