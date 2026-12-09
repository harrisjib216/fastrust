# maxpro (Rust MaxPro and maximin Latin hypercube designs for Python, against pyDOE3 and R MaxPro)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with optional PyO3 bindings` · `MIT OR Apache-2.0` · 🟢 active

> Rust MaxPro Latin hypercube designs for Python; the 84-1440x claims are against the author's naive Python, while pyDOE3 maximin is ~2.9x slower and R MaxPro ~4x.

| | |
|---|---|
| **Beats** | For maximin Latin hypercubes, pyDOE3's lhs(criterion='maximin'); for MaxPro designs, the R MaxPro package (there is no maintained Python MaxPro). The README's 84-1440x MaxPro figures use the author's own pure-Python script instead. |
| **Claimed result** | MaxPro vs own pure-Python script: ~84x (0.0035s vs 0.3s) for 5 samples in 2D, ~1440x (0.0178s vs 25.72s) for 50 samples in 3D; last run 0.0639638900756836 s vs 19.384834051132202 s. Maximin vs pyDOE3: 2.9x (0.0286s vs. 0.083s); last run 0.024493932723999023 s vs 0.07216119766235352 s. MaxPro vs R: Rust/R runtime ratio 0.24400676938860166 (1.342952013015747 seconds vs R_TIME_SECONDS = 5.503749) |
| **Workload** | Generating space-filling Latin hypercube designs by random search plus annealing: MaxPro criterion for 5 points in 2D and 50 points in 3D (10,000 iterations), maximin for 100 points in 5D (1,000 iterations), and a 100-point 2D MaxPro design against R |
| **Metric** | wall time of one design generation (time.time()), plus the resulting criterion value |
| **Hardware** | MacBook Air M2 (README figures) |
| **OS** | macOS |
| **Toolchain** | maxpro built with maturin --release; pyDOE3 and R MaxPro versions not stated |
| **Last commit** | 2026-12-01 |
| **Platforms** | Python wheels (PyPI) and a Rust crate |
| **Install** | pip install maxpro (or cargo add maxpro) |
| **Links** | [repository](https://github.com/mrhheffernan/maxpro) · [documentation](https://mrhheffernan.github.io/maxpro/) · [benchmark](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/README.md) |

## Verdict

The ~84x and ~1440x MaxPro speedups are against python/pymaxpro.py, the author's own greedy search that evaluates the criterion in a Python double loop, not any package people use. Against real implementations the margins are small: about 2.9x over pyDOE3 for maximin designs (0.0245 s vs 0.0722 s in the last run, similar criterion), and for MaxPro the Rust search took 1.34 s against a hard-coded 5.50 s for R's MaxProLHD run separately (a ratio of 0.244), with 'approximately matching parameters'.

**Why tier C:** First-party; the comparison scripts are published and one figure names a MacBook Air M2, but runs are single timings with time.time(), and the R time is a constant pasted from another run.

## Use it when

- You need MaxPro designs from Python, where no maintained Python implementation exists
- You generate many maximin Latin hypercubes and pyDOE3's time matters

## Skip it when

- You already use R's MaxPro package and a few seconds per design is acceptable
- One-off design generation, where any implementation finishes in well under a second

## How it is fast

Candidate designs and the MaxPro and maximin criteria are evaluated in compiled Rust loops over flat arrays, with simulated-annealing coordinate swaps, instead of Python-level pairwise loops; against pyDOE3 and R the gain is the remaining interpreter and allocation overhead.

## What it costs

- Annealing can move a design off the Latin hypercube lattice, as the README warns
- Early 0.1.x release; categorical design dimensions are planned for 0.2.0

## Problems with the evidence

- The large MaxPro ratios are against a hand-written pure-Python baseline in the repository
- The R time is a constant (R_TIME_SECONDS) from a separate run, compared with a Rust run on whatever machine runs the script
- Single time.time() measurements; the README quotes different ratios for the same case (~1440x vs 303x in the last run)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> MaxPro design and optimization: The Rust implementation usually finds a better metric than the Python one (e.g. 5.95 instead of 7.51) and is ~84x faster; (0.0035s instead of 0.3s for Python on a Macbook Air M2) for 5 samples in 2D across 10,000 iterations. Increasing this to 50 samples in 3D, this implementation's result continues to best the Python result (72.5 vs 91) and is ~1440x faster (0.0178…
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/README.md)

> with a 2.9x speedup (0.0286s vs. 0.083s).
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/README.md)

> Rust calculation: 72.39132339500308 in 0.0639638900756836 s Python calculation: 87.18563462018524 in 19.384834051132202 s
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/README.md)

> Rust criterion 0.22187155920586812 in 0.024493932723999023 s Python criterion 0.2126346426924086 in 0.07216119766235352 s
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/README.md)

> Design with metric 94.60228692529198 found in 1.342952013015747 seconds Rust/R runtime ratio: 0.24400676938860166
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/README.md)

> as well as no Python  implementations of MaxPro.
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/README.md)

> R_TIME_SECONDS = 5.503749
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/python/comparison_r.py)

>     for i in range(n):         for j in range(i + 1, n):
>
> — [github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1a…](https://github.com/mrhheffernan/maxpro/blob/91d2d152f7d6ab6298fc15595acdd1aaabde4431/python/pymaxpro.py)

</details>
