# topica (topic models in Rust for Python: STM, LDA, keyATM and more)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Statistical models (mixed-effects and regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `Apache-2.0` · 🟢 active

> Rust topic-model library for Python that fits STM 1.8x (1 core) to 5x (8 cores) faster than R stm to convergence, and matches MALLET on LDA.

| | |
|---|---|
| **Beats** | R stm for structural topic models; Java MALLET for LDA; R keyATM; tomotopy (C++) |
| **Claimed result** | STM to convergence on poliblog 5,000 docs: 65.8s (1 core) and 23.4s (8 cores) vs 116.6s for R stm (1.8× and 5.0×); paper: 1.7–2.7× single-core, 5–7× on sixteen cores. LDA vs MALLET: parity single-threaded, 4.0× on 8 cores at 5,000 docs. vs tomotopy: tomotopy 1.51× faster at K=20, topica 2.31× faster at K=400 |
| **Workload** | Fitting topic models (STM with covariates, LDA, keyATM) on poliblog, Congress and synthetic corpora |
| **Metric** | Fit wall time to convergence or for a fixed number of Gibbs sweeps |
| **Hardware** | Apple M-series, 14 cores |
| **OS** | macOS |
| **Last commit** | 2026-11-09 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install topica |
| **Links** | [repository](https://github.com/nealcaren/topica) · [documentation](https://nealcaren.github.io/topica/) · [benchmark](https://nealcaren.github.io/topica/benchmarks/) |

## Verdict

The benchmark page times fits to convergence at the same emtol rather than a fixed iteration count, which avoids flattering the engine that stops first. On the 5,000-document poliblog corpus STM takes 65.8 s on one core and 23.4 s on eight against R stm's 116.6 s (1.8x and 5.0x). The page is candid about where it does not win: LDA is at parity with MALLET single-threaded, keyATM roughly at parity with R single-threaded, and tomotopy is faster at small K (1.51x at K=20) while topica wins from K=100 up. Multicore gains rely on approximate parallel Gibbs samplers. The README's memory figure (about 180 MB vs 675 MB) differs from the benchmark page's (484 MB vs 1,506 MB at 5,000 documents).

**Why tier C:** First-party with reproduction scripts and the machine described (Apple M-series, 14 cores), but no exact CPU, R, MALLET or Rust versions.

## Use it when

- Social-science topic modelling in Python that would otherwise call R stm or keyATM
- Large-K LDA, where the sparse sampler beats tomotopy

## Skip it when

- Small-K LDA on one core, where tomotopy is faster

## How it is fast

Compact native arrays, a cheaper per-iteration E-step for STM, sparse collapsed-Gibbs samplers that visit only the topics a word occupies (so cost barely grows with K), and document-partitioned parallel sweeps.

## What it costs

- Takes more EM iterations than R stm at the same emtol, though each is cheaper

## Problems with the evidence

- Multithreaded Gibbs samplers are approximate
- Memory figures differ between README and benchmark page

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> on one machine (Apple M-series, 14 cores)
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> So topica fits the structural model about 1.8× faster single-threaded and 5× on eight cores, to convergence
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> 65.8s (32 it)
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> 23.4s (32 it)
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> 116.6s (20 it)
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> 5.0×
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> the paper's §6 reports 1.7–2.7× single-core and 5–7× on sixteen cores
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> tomotopy 1.51×
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> topica 2.31×
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> 400   39.1s   90.5s   topica 2.31×
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> Single-threaded, topica stays at parity with MALLET at every size; the multithreaded gain is what widens.
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> 4.0×
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> Roughly a quarter to a third of R stm 's footprint.
>
> — [nealcaren.github.io/topica/benchmarks/](https://nealcaren.github.io/topica/benchmarks/)

> topica also fits in about a quarter of R `stm`'s memory (≈180MB against ≈675MB at 5,000 documents).
>
> — [github.com/nealcaren/topica/blob/1148c96f28d5f359c5da50ad58192d2f8d…](https://github.com/nealcaren/topica/blob/1148c96f28d5f359c5da50ad58192d2f8d4b1c8e/README.md)

</details>
