# canns-lib (Rust Ripser and RatInABox-style spatial navigation for the CANNs toolkit)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with PyO3 Python bindings` · `Apache-2.0` · 🟢 active

> Rust backend for the CANNs neuroscience toolkit: ~700x faster than pure-Python RatInABox navigation, but its Ripser port is only 0.8-1.3x ripser.py depending on platform.

| | |
|---|---|
| **Beats** | ripser.py (the Cython wrapper around the C++ Ripser reference) for persistent homology, and pure-Python RatInABox for agent/environment simulation |
| **Claimed result** | Ripser vs ripser.py: 1.13x geometric mean, 1.82x peak (paper, Apple M2 Pro single thread); README v0.9.0: 0.97x / 1.58x / 1.30x (maxdim 1 / maxdim 2 / overall median) on Linux x86_64 with 16 cores, 0.63x / 1.10x / 0.79x on macOS arm64. Spatial navigation vs pure-Python RatInABox: about 700x; 10^6 steps 192.775 s vs 0.266 s (726x) |
| **Workload** | Vietoris-Rips persistence barcodes on 24-54 point clouds (circle, torus, sphere, random, grid and others; maxdim 1-2), and RatInABox-style agent trajectories of 10^2 to 10^6 steps at dt=0.02 in a walled unit square, called from Python. |
| **Metric** | time |
| **Hardware** | Apple M2 Pro, 16 GB (paper); 16-core Linux x86_64 server and macOS arm64 (README) |
| **OS** | macOS and Linux |
| **Measured** | 2026-06 |
| **Last commit** | 2026-10-28 |
| **Platforms** | Python wheels on PyPI (Linux, macOS, Windows) |
| **Install** | pip install canns-lib |
| **Links** | [repository](https://github.com/routhleck/canns-lib) · [documentation](https://github.com/routhleck/canns-lib#readme) · [benchmark](https://arxiv.org/html/2606.27783v1) |

## Verdict

Two different claims. The RatInABox-style navigation port is about 700x faster than pure-Python RatInABox (0.27 s vs 192.8 s for 10^6 steps), which is the gap between compiled code and a Python loop. The Ripser port is a small, platform-dependent gain over ripser.py: the CANNs paper reports a 1.13x geometric mean (1.82x peak) on one M2 Pro thread, while the repository's current README measures 0.79x overall (slower) on macOS arm64 and 1.30x on a 16-core Linux server, with maxdim=1 at 0.63-0.97x.

**Why tier C:** First-party; benchmark scripts are in the repository and the paper names the machine, but the paper and the README disagree on the Ripser result and no versions or toolchain are given.

## Use it when

- You simulate long RatInABox-style trajectories (millions of steps) from Python
- You compute maxdim=2 persistence on many-core Linux machines

## Skip it when

- You compute maxdim=1 persistence or run on a laptop: ripser.py was as fast or faster in the README benchmarks
- You need RatInABox features beyond the ported subset

## How it is fast

The navigation module reimplements RatInABox's environment and agent (collision checks, wall handling, sensory sampling) in compiled Rust behind the same API instead of per-step Python; the Ripser port changes edge enumeration, sparse-column search and memory layout and parallelises column reductions with Rayon, which only pays off on many cores and higher homology dimensions.

## What it costs

- The spatial path requires the compiled wheel; there is no Python fallback for it

## Problems with the evidence

- First-party benchmarks
- The paper's 1.13x Ripser figure (single-thread M2 Pro) conflicts with the README's 0.79x on macOS arm64 for a later version
- The 700x navigation gain is against pure Python, not against another compiled implementation

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Both benchmarks are CPU-only on a single thread (Apple M2 Pro, 16 GB RAM). "ripser.py" is the Cython/ C++ reference implementation; "pure-Python RatInABox" is the original RatInABox environment. Module Baseline canns-lib Speedup Ripser ripser.py (Cython/ C++ ) Rust port 1.13 × \times avg (1.82 × \times peak) Spatial navigation Pure-Python RatInABox Rust + PyO3 env ∼ \sim 700 × \times
>
> — [arxiv.org/html/2606.27783v1](https://arxiv.org/html/2606.27783v1)

> The 1.13 × \times geometric-mean speedup reflects the fact that the comparison baseline ( ripser.py ) is already a tight C++ implementation
>
> — [arxiv.org/html/2606.27783v1](https://arxiv.org/html/2606.27783v1)

> At 10 6 10^{6} steps the canns-lib runtime is 0.27 s versus 192.8 s for the pure-Python RatInABox reference (a 726 × \times speedup on this configuration).
>
> — [arxiv.org/html/2606.27783v1](https://arxiv.org/html/2606.27783v1)

> | **Linux x86_64 / 16 cores**     | **0.97x** | **1.58x** | **1.30x** |
>
> — [github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a685940051342…](https://github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a6859400513425ccf2c01c/README.md)

> | macOS arm64 (single benchmark) | 0.63x    | 1.10x    | 0.79x          |
>
> — [github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a685940051342…](https://github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a6859400513425ccf2c01c/README.md)

> | 10⁶   | 192.775 s | 0.266 s | 726x |
>
> — [github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a685940051342…](https://github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a6859400513425ccf2c01c/README.md)

> The spatial backend delivers ~700x runtime speedups vs. the pure-Python reference when integrating long trajectories.
>
> — [github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a685940051342…](https://github.com/routhleck/canns-lib/blob/5104976c29c8e8da50a6859400513425ccf2c01c/README.md)

</details>
