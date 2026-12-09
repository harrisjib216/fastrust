# polya-gamma (Polya-Gamma random variate sampler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust Polya-Gamma sampler that beats R's BayesLogit in all 16 measured settings, from 1.13x at b = 1 to 69x at b = 5, with an optional Rayon path for bulk draws.

| | |
|---|---|
| **Beats** | BayesLogit's rpg() sampler, the standard R package (C++ inside) for Polya-Gamma draws |
| **Claimed result** | Single-threaded, 10,000 draws per case, median time, BayesLogit (R) / Rust over 16 combinations of b in {0.5, 1.0, 5.0, 10.0} and c in {0.0, 0.5, 1.0, 2.0}: median 16.21x, mean 25.73x, minimum 1.13x, maximum 69.38x. By shape b: 0.5 2.70x median (2.70x - 2.71x); 1.0 1.15x (1.13x - 1.19x); 5.0 68.16x (61.45x - 69.38x); 10.0 32.96x (29.72x - 33.55x). Best case b=5.0, c=0.0: R 635116.14 µs vs Rust 9154.32 µs; worst case b=1.0, c=2.0: R 2367.59 µs vs Rust 2101.17 µs. README: 'about 2.5x faster' for b < 1.0, 'about 1.3x faster' for b == 1.0, 'up to 75x faster' for b > 1.0 |
| **Workload** | Draw 10,000 Polya-Gamma PG(b, c) variates per call for each of 16 (b, c) combinations: BayesLogit::rpg timed with R's microbenchmark (10 repetitions after a warm-up) against the crate's single-threaded PolyaGamma::draw in a loop timed by the Rust bench harness, then compared by median time. |
| **Metric** | time |
| **Measured** | 2025-05-21 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Any Rust target |
| **Install** | cargo add polya-gamma |
| **Links** | [repository](https://github.com/danlyng/polya-gamma) · [documentation](https://docs.rs/polya-gamma) · [benchmark](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/plots/summary.txt) |

## Verdict

The published comparison backs the direction of every README claim, single-threaded Rust beating BayesLogit in all 16 parameter combinations, but the README rounds up: its 'about 1.3x' for b = 1 is 1.13x to 1.19x in the data and its 'up to 75x' for b > 1 is at most 69.38x; for b < 1 the 'about 2.5x' is 2.70x to 2.71x. The median across cases is 16.21x.

**Why tier C:** First-party; the R and Rust benchmark scripts, raw results and summary are in the repository, but the machine, OS, R and rustc versions are not stated.

## Use it when

- Gibbs samplers for Bayesian logistic or negative binomial regression where Polya-Gamma draws dominate, especially with shape b > 1
- You want the sampler in Rust, or many draws in parallel with the rayon feature

## Skip it when

- Your draws all have b = 1 (plain logistic regression): the gain there was only 1.13x to 1.19x
- You are working in R and the sampler is not your bottleneck

## How it is fast

It uses Devroye's exact sampler for b = 1, sums b independent PG(1, c) Devroye draws for integer b, and a gamma-Poisson mixture for non-integer b, all in native Rust with no per-call interpreter overhead. The repository does not explain why BayesLogit is 30x to 70x slower at b = 5 and 10, and since the Rust side also sums b exact draws there, the gap most likely comes from the method BayesLogit uses for those shapes rather than from raw arithmetic speed.

## What it costs

- The default build enables rayon; disable default features for a lighter dependency tree
- Output streams differ from BayesLogit's, so results are reproducible only within this crate's RNG seeding

## Problems with the evidence

- First-party comparison with no hardware, OS, R or compiler details
- Across languages: R's microbenchmark with 10 repetitions against a Rust bench harness, comparing medians
- The committed Rust results are in libtest bench format while the current benchmark file uses Criterion, so the published numbers come from an earlier version of the harness
- The README's 1.3x and 75x figures are higher than the published summary's 1.13x to 1.19x and 69.38x

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Even in the single-threaded case, this crate has far better performance than `BayesLogit`: - If $b < 1.0$, this crate is about 2.5x faster. - If $b == 1.0$, this crate is about 1.3x faster. - If $b > 1.0$, this crate can be up to 75x faster(!)
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/README.md)

> Total comparisons: 16 Average speedup: 25.73x Median speedup: 16.21x Standard deviation: 27.69x Minimum speedup: 1.13x 25th percentile: 2.32x 75th percentile: 40.52x Maximum speedup: 69.38x
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/plots/summary.txt)

> b = 0.5: 2.70x median (2.70x - 2.71x) b = 1.0: 1.15x median (1.13x - 1.19x) b = 5.0: 68.16x median (61.45x - 69.38x) b = 10.0: 32.96x median (29.72x - 33.55x)
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/plots/summary.txt)

> - Parameters: b=5.0, c=0.0 - R time: 635116.14 µs - Rust time: 9154.32 µs - Speedup: 69.38x
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/plots/summary.txt)

> - Parameters: b=1.0, c=2.0 - R time: 2367.59 µs - Rust time: 2101.17 µs - Speedup: 1.13x
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/plots/summary.txt)

> Generated at: 2025-05-21 20:44:00
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/plots/summary.txt)

> n = 10000, # Fixed number of samples         b = c(0.5, 1.0, 5.0, 10.0), # Shape parameter         c = c(0.0, 0.5, 1.0, 2.0), # Tilt parameter
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/benchmark.R)

> benchmark_pg <- function(n, b, c, num_reps = 10) {
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/benchmark.R)

> test draw_n10000_b0.5_c0.0 ... bench:   312042625 ns/iter (+/- 310221)
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/benches/comparison/results/rust_bench_output.txt)

> /// - For b = 1 or 2: Uses Devroye's exact sampling algorithm     /// - For integer b > 2: Sums b independent PG(1, c) variates     /// - For non-integer b: Uses a gamma-Poisson mixture representation
>
> — [github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92…](https://github.com/danlyng/polya-gamma/blob/d74f9190f5b3a978d968451c2c62b92f7c525392/src/lib.rs)

</details>
