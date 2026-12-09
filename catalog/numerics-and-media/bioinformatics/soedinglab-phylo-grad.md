# PhyloGrad (gradients of phylogenetic substitution-model likelihoods)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Python bindings; Jax GPU variant)` · `MIT OR Apache-2.0` · 🟢 active

> Rust library for analytic gradients of phylogenetic likelihoods: about 8-29x faster than IQ-TREE single-threaded for fitting a global GTR model, and 30-100x faster than PyTorch autodiff.

| | |
|---|---|
| **Beats** | IQ-TREE3 (C++, the standard for fitting substitution models; finite-difference gradients) and RAxML; also the authors' own PyTorch autodiff implementation of Felsenstein's algorithm |
| **Claimed result** | Global GTR, 1 thread: IQ-TREE 7.8x to 28.9x slower (2762 s vs 95.44 s on the largest tree); at least 10 times faster than IQ-TREE3 overall, consistent speedup of a factor 10; per-column GTR: as low as 0.9x on small trees; vs PyTorch autodiff: 30-100 times faster |
| **Workload** | Optimizing GTR substitution-model parameters by gradient descent on random trees of 16-4096 taxa with LG-simulated alignments of 10-300 columns, single- and multi-threaded, and CPU/GPU gradient throughput against PyTorch. |
| **Metric** | time (seconds to converge, gradient updates per minute) |
| **Hardware** | 2x AMD EPYC 7742 64-core (CPU runs); 2x AMD EPYC 7513 + NVIDIA A100 80GB (GPU runs) |
| **Measured** | 2025 |
| **Last commit** | 2026-11-06 |
| **Platforms** | Linux x86_64 with AVX2 wheels for Python 3.11-3.14; builds elsewhere with a Rust toolchain |
| **Install** | pip install phylo_grad (or cargo add phylo_grad) |
| **Links** | [repository](https://github.com/soedinglab/phylo_grad) · [documentation](https://doi.org/10.1186/s12859-025-06353-4) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML) |

## Verdict

In BMC Bioinformatics, fitting one global GTR model single-threaded on two AMD EPYC 7742 CPUs, IQ-TREE took 7.8x to 28.9x longer than PhyloGrad (for example 2762 s vs 95.44 s on the largest tree), with PhyloGrad reaching a better likelihood; the gap widens at 32 threads. For per-column models IQ-TREE was close or even slightly faster on some small trees (0.9x) because it stops optimizing early. The 30-100x figure is against the authors' own PyTorch autodiff implementation, which is a weaker baseline. The speed comes from analytic one-pass gradients instead of IQ-TREE's finite differences (209 likelihood evaluations per gradient) as well as from Rust.

**Why tier C:** First-party; hardware, benchmark code, logs and per-size tables are published, but baseline versions and flags are not given in the text and tasks differ in optimizer stopping rules.

## Use it when

- Fitting rich or site-specific substitution models where per-parameter finite differences are too slow
- Plugging phylogenetic likelihood gradients into Python optimizers or ML pipelines

## Skip it when

- Standard model selection and tree search, which IQ-TREE does end to end
- Small per-column problems, where IQ-TREE was about as fast

## How it is fast

Computes exact gradients with one forward and one backward pass through Felsenstein's algorithm on a simplified computation graph (with an eigendecomposition trick for the matrix exponential), vectorized and parallelized with Rayon, instead of 209 likelihood evaluations for finite differences.

## What it costs

- Computes partial likelihoods in log space, which the authors note is simpler but slower than IQ-TREE's kernels

## Problems with the evidence

- IQ-TREE and PhyloGrad stop optimizing at different points, so times are not like for like
- The 30-100x headline is against the authors' own PyTorch implementation

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Depending on the tree size, PhyloGrad is 30-100 times faster than automatic differentiation in Pytorch and uses 10-100 times less memory. Even in the task of fitting one global model it is still at least 10 times faster than IQ-TREE3.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> We can see a consistent speedup of a factor 10 while obtaining a better likelihood than IQ-TREE. In the multi-threaded run the difference is even larger.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> Benchmarking of global GTR model of IQ-TREE and RaxML vs PhyloGrad with 1 thread
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> 76 / 7.8x
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> 2762 / 28.9x
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> 95.44
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> Benchmarking of the per column GTR model of IQ-TREE and RaxML vs PhyloGrad with 1 thread. IQ-TREE stops optimizing very early, so these times are not representative
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> 2.07 / 0.9x
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> We ran and compiled on a machine with two AMD EPYC 7742 64-Core Processors, making sure only one task was running on each machine at a time.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

> ]. QMaker and RaxML use (one-sided) finite differences to obtain the gradients, which needs 209 Felsenstein evaluations for one gradient update (208 free parameters to optimize and 1 evaluation for the other term in the finite difference).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12836810/fullTextXML)

</details>
