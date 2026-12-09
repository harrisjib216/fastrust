# haru_cmaes (CMA-ES optimizer, against the cmaes crate and Hansen's purecma)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Numerical optimization and LP/MILP solvers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> CMA-ES crate whose 3.6x and 525x claims time a diagonal f32 run against full-covariance f64 and a Python process launch.

| | |
|---|---|
| **Beats** | The cmaes crate 0.2 ("Pengowen's Rust implementation") and Nikolaus Hansen's reference Python purecma, on a 10-dimensional sphere function |
| **Claimed result** | ~0.89 ms vs Pengowen ~3.25 ms vs Hansen Python ~470 ms (README: ~3.6x and ~525x faster) |
| **Workload** | Minimising a sphere function (sum of squares) with population 15 until stop |
| **Metric** | time per full optimisation run (Criterion), labelled per generation in the README |
| **Hardware** | Intel Core i7-12650H (10 cores, 16 threads), 24 GB RAM, laptop on battery |
| **OS** | Windows 11 Home, WSL |
| **Last commit** | 2026-05-31 |
| **Platforms** | Any Rust target |
| **Install** | cargo add haru_cmaes |
| **Links** | [repository](https://github.com/maulberto3/haru_cmaes) · [documentation](https://docs.rs/haru_cmaes) · [benchmark](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/README.md) |

## Verdict

The README's '~3.6x faster' than the cmaes crate and '~525x faster' than Python (0.89 ms vs 3.25 ms vs 470 ms, labelled 'Time per Generation') compare different work. Each benchmark times a whole optimisation run, not a generation: haru_cmaes runs in f32 with only_diag set (separable CMA-ES, O(n) covariance) and stops on its own convergence test, while the cmaes-crate run uses full f64 covariance for a fixed 150 generations. The Python figure spawns a fresh python process per iteration, so interpreter start and importing cma dominate, and its script builds a 15-dimensional start point (popsize * [0.0]) rather than 10. None of the three numbers measures the same algorithm on the same problem.

**Why tier C:** First-party; Criterion harnesses are public and the laptop is named, but the three harnesses run different configurations and the Python one hard-codes the author's paths.

## Skip it when

- Choosing a CMA-ES implementation on speed: no like-for-like comparison is published

## How it is fast

Uses nalgebra in f32 and, in the benchmark, a diagonal-only covariance matrix with an early convergence stop.

## What it costs

- Diagonal covariance is cheaper but adapts worse on non-separable problems

## Problems with the evidence

- Diagonal-only f32 run vs full-covariance f64 run
- Python timing includes interpreter start and imports
- Python script uses 15 dimensions, not 10
- Different stopping rules

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **Hardware**: ASUS TUF Dash F15 | Intel Core i7-12650H (10 cores, 16 threads) | 24GB RAM | Windows 11 Home WSL
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/README.md)

> | Implementation | Time per Generation | |----------------|-------------------| | **haru_cmaes (Mine)** | **~0.89 ms** ⚡ | | Pengowen (Rust) | ~3.25 ms | | Hansen (Python CMA-ES) | ~470 ms |
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/README.md)

> haru_cmaes is **~3.6x faster** than Pengowen's Rust implementation and **~525x faster** than the reference Python implementation (Hansen).
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/README.md)

> .set_only_diag(true)
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/benches/mine.rs)

> |individual: &nalgebra::DVector<f32>| individual.iter().map(|x| x.powi(2)).sum(),
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/benches/mine.rs)

> if let Ok(true) = cmaes.is_done(&state, step) {
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/benches/mine.rs)

> .max_generations(150)
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/assets/pengowen.rs)

> let output = Command::new("python")
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/benches/hansen.rs)

> es = pcma.CMAES(popsize * [0.0], sigma)
>
> — [github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458…](https://github.com/maulberto3/haru_cmaes/blob/e929e541aa37cbef523edd4523458e6f6ad2f147/assets/hansen.py)

</details>
