# QArray (constant-capacitance quantum-dot array simulator, Rust and JAX cores)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Python front end with a Rust core (qarray-rust-core, PyO3/Rayon) and a JAX core` · `MPL-2.0` · 🟢 active

> Quantum-dot charge-stability simulator with Rust and JAX cores; an order of magnitude or more faster than brute-force constant-capacitance solving, mostly thanks to its algorithm.

| | |
|---|---|
| **Beats** | Brute-force ground-state search of the constant capacitance model, as implemented in earlier quantum-dot simulators (re-implemented by the authors in Python, Rust and JAX for the comparison) |
| **Claimed result** | Default algorithm vs brute force: at least one order of magnitude faster beyond five dots (chart only); the algorithm considers at least 243 times fewer charge states for a five-dot, five-charge array; Rust and JAX approximately equal on CPU for open arrays; 16-dot 100 × 100 diagram in under a second with JAX on GPU |
| **Workload** | Compute ground-state charge configurations over 100x100 randomly chosen gate-voltage configurations for open and closed arrays of increasing dot count with random capacitance matrices. |
| **Metric** | time |
| **Hardware** | Apple M1 Pro (CPU) and NVIDIA GTX 1080 Ti (GPU) |
| **Measured** | 2024-04 |
| **Last commit** | 2026-01-19 |
| **Platforms** | Python wheels for Linux, macOS and Windows; GPU via JAX |
| **Install** | pip install qarray |
| **Links** | [repository](https://github.com/b-vanstraaten/qarray) · [documentation](https://qarray.readthedocs.io/en/latest/) · [benchmark](https://arxiv.org/html/2404.04994v1) |

## Verdict

QArray's speed over the field's brute-force approach comes from a new algorithm: it considers only the charge states neighbouring the continuous minimum (at least 243x fewer states for five dots), plus an optional threshold approximation. Against brute force the Rust and JAX cores are at least an order of magnitude faster beyond five dots, but the timings are only in figures. On CPU the Rust core performs about the same as the JAX core for open arrays and is better only for closed ones. The fastest result, a 16-dot diagram in under a second, comes from JAX on a GPU, not from Rust.

**Why tier D:** First-party, and the comparison numbers are only in plots; the text gives directional ratios. The CPU and GPU are named.

## Use it when

- You simulate charge stability diagrams of arrays with more than four or five dots
- You generate large training datasets or run digital twins of quantum-dot devices

## Skip it when

- Very small arrays, where brute force is already fast
- You need effects beyond the constant capacitance model

## How it is fast

Instead of enumerating all (n_max+1)^n_dot charge states, it solves the continuous relaxation with OSQP and evaluates only neighbouring integer states; the Rust core parallelises over voltage pixels with Rayon and memoises discrete-state evaluations.

## What it costs

- The thresholded variant trades exactness for speed

## Problems with the evidence

- First-party; runtimes only in figures
- Baseline is the authors' own brute-force implementation
- The speedup is algorithmic; Rust is not faster than the JAX core on CPU for open arrays

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Compared to the brute force method, for arrays with more than five dots, the Rust and JAX implementations of the default algorithm are at least one order of magnitude faster and gain more time advantage as the number of dots increases.
>
> — [arxiv.org/html/2404.04994v1](https://arxiv.org/html/2404.04994v1)

> For example, our default algorithm, in the case of a five-dot array containing five charges, reduces the number of change states considered by at least 243 243 times compared to a brute-force approach.
>
> — [arxiv.org/html/2404.04994v1](https://arxiv.org/html/2404.04994v1)

> On the CPU, our Rust and JAX cores demonstrate approximately equal performances for open dot arrays. However, for closed dot arrays, the Rust core leverages optimisations that confer enhanced performance in the simulation of large arrays. Nevertheless, the advantage of these optimisations is eclipsed by the raw computational power harnessed by the JAX core when executed on the GPU.
>
> — [arxiv.org/html/2404.04994v1](https://arxiv.org/html/2404.04994v1)

> The GPU-accelerated JAX algorithm can compute the charge stability diagram of a 16-dot array featuring 100 × 100 100\times 100 gate voltage pixels in less than a second for both open and closed configurations.
>
> — [arxiv.org/html/2404.04994v1](https://arxiv.org/html/2404.04994v1)

> executed on both the CPU within the Apple M1 Pro system on chip (SoC) and an NVIDIA GTX 1080Ti GPU (Fig. 4 (a-b)).
>
> — [arxiv.org/html/2404.04994v1](https://arxiv.org/html/2404.04994v1)

> the problem of computing the lowest energy charge configuration in a brute force manner, as implemented in Refs. [ 8 , 2 ] , scales with
>
> — [arxiv.org/html/2404.04994v1](https://arxiv.org/html/2404.04994v1)

</details>
