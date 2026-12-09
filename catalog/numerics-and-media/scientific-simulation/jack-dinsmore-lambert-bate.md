# lambert-bate

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Universal-variables Lambert's-problem solver in Rust, 36 ms vs 2,700 ms for 10,000 solves against the pure-Python lamberthub 0.1.

| | |
|---|---|
| **Beats** | The Python lamberthub library 0.1 (izzo2015, gooding1990 and avanzini2008 solvers) |
| **Claimed result** | 10,000 calls: lambert-bate 36 ms (3.6 μs per call) vs lamberthub.izzo2015 2,700 ms (270 μs), gooding1990 3,700 ms, avanzini2008 14,000 ms; "more than 50 times faster". 75x vs izzo2015 (derived from page data). |
| **Workload** | 10,000 Lambert's-problem solves for random positions in a 1e11 m cube with times of flight up to 1e8 s |
| **Metric** | Total time and time per call |
| **Measured** | 2022-06 |
| **Last commit** | 2022-06-14 |
| **Platforms** | Any (pure Rust, no dependencies) |
| **Install** | cargo add lambert-bate |
| **Links** | [repository](https://github.com/jack-dinsmore/lambert-bate) · [documentation](https://docs.rs/lambert-bate) · [benchmark](https://github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd9f0410617a7469eb/README.md) |

## Verdict

10,000 solves took 36 ms against 2,700 ms for lamberthub.izzo2015, so the "more than 50 times faster" holds for what was measured, but the baseline was lamberthub 0.1, a pure-Python release from 2021 timed with a per-call Python loop. lamberthub 1.0 (2024) and later depend on numba, which JIT-compiles the solvers, so the gap to the current Python default is unmeasured and likely much smaller. The Rust timing runs inside a #[test] with no stated build profile, and the crate has not changed since its single release in June 2022.

**Why tier C:** First-party; the Rust and Python harnesses are both in the repository, but no hardware, rustc version or build profile is given.

## Use it when

- You need many Lambert solves inside a Rust program (porkchop plots, trajectory search)

## Skip it when

- You are in Python: current lamberthub JIT-compiles its solvers with numba, and the measured gap was against the pure-Python 0.1 release
- You need multi-revolution solutions or the robustness of Izzo or Gooding algorithms

## How it is fast

Solves the universal-variables formulation from Bate, Mueller and White with Newton iteration in compiled Rust, so each solve is a few microseconds of floating-point work instead of interpreted Python calls.

## What it costs

- One algorithm, single revolution only

## Problems with the evidence

- Baseline is lamberthub 0.1 (pure Python, 2021); lamberthub 1.0 and later depend on numba
- The Rust loop is timed in a #[test] that forces a failure to print, with no build profile stated
- Python timing uses a single timeit run of a Python loop over NumPy arrays, so per-call interpreter overhead is included
- Different algorithms are compared (universal variables vs Izzo, Gooding, Avanzini)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> 10,000 calls of `get_velocities` were run for randomly chosen positions distributed in the cube centered on the origin with side length of 1e11 meters for times of flight between zero and 1e8 seconds. The time of execution and time per function call are compared to algorithms implemented in the Python `lamberthub` library (version 0.1) for reference.
>
> — [github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd…](https://github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd9f0410617a7469eb/README.md)

> Due to the speed advantages of Rust over Python, `lambert-bate` is more than 50 times faster than the Python implementation.
>
> — [github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd…](https://github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd9f0410617a7469eb/README.md)

> | `lambert-bate` (this crate) | 36| 3.6 |
>
> — [github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd…](https://github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd9f0410617a7469eb/README.md)

> | `lamberthub.izzo2015` (Python) | 2,700 | 270 |
>
> — [github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd…](https://github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd9f0410617a7469eb/README.md)

> | `lamberthub.gooding1990` (Python) | 3,700 | 370|
>
> — [github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd…](https://github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd9f0410617a7469eb/README.md)

> | `lamberthub.avanzini2008` (Python) | 14,000 | 1,400 |
>
> — [github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd…](https://github.com/jack-dinsmore/lambert-bate/blob/7ce224e711fd95850db4abdd9f0410617a7469eb/README.md)

> dependencies = ["numba", "numpy", "scipy"]
>
> — [github.com/jorgepiloto/lamberthub/blob/5010709b000bb6b29831ad628fa4…](https://github.com/jorgepiloto/lamberthub/blob/5010709b000bb6b29831ad628fa4b1ce1f519036/pyproject.toml)

</details>
