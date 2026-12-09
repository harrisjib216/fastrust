# kmedoids (FasterPAM k-medoids clustering)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Classical machine learning (clustering, trees, regression)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> FasterPAM k-medoids in Rust (with a Python wrapper) that runs PAM 7x faster than scikit-learn-extra and FasterPAM 3x to 4x faster than the authors' Java original.

| | |
|---|---|
| **Beats** | sklearn_extra.cluster.KMedoids 0.2.0 (also ELKI's Java FasterPAM, PyClustering and biopython) |
| **Claimed result** | MNIST 10,000, k=10, ns per N²: PAM 212.34 vs sklearn_extra 1506.52 (7.1x, derived from page data); Alternating 8.91 vs 13.44 (1.5x, derived from page data); FasterPAM 5.53 vs ELKI 17.81; single-thread FasterPAM 4.48 vs Java 21.04 ns per N² ("about 4 times"); BanditPAM "55 times slower" |
| **Workload** | k-medoids with k=10 on a precomputed distance matrix of the first 10,000 MNIST instances, averaged over 25 restarts |
| **Metric** | run time normalized by N² (ns per N²) and average loss |
| **Hardware** | AMD EPYC 7302 |
| **Measured** | 2022 |
| **Last commit** | 2026-05-22 |
| **Platforms** | Any Rust target; Python wheels via the kmedoids package |
| **Install** | cargo add kmedoids (Python: pip install kmedoids) |
| **Links** | [repository](https://github.com/kno10/rust-kmedoids) · [documentation](https://docs.rs/kmedoids) · [benchmark](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats) |

## Verdict

The JOSS paper's comparison on the first 10,000 MNIST digits with k=10 has the Rust crate, called through its Python wrapper, fastest for every algorithm. On the same algorithm against scikit-learn-extra it is 1.5x faster for Alternating (8.91 vs 13.44 ns per N²) and 7.1x for PAM (212.34 vs 1506.52); FasterPAM at 5.53 ns per N² beats sklearn_extra's fastest option with a lower loss. It is also about 4x faster than the authors' own Java FasterPAM single-threaded. The numbers are first-party and from 2022, but the workload, versions and CPU are given and the speedup comes from the algorithm and the memory layout.

**Why tier C:** First-party figures in a peer-reviewed JOSS paper with CPU and library versions stated; no toolchain or harness script published.

## Use it when

- Clustering up to roughly 100,000 points with a custom dissimilarity
- Python users on scikit-learn-extra's KMedoids

## Skip it when

- Data is too large for an O(N²) distance matrix
- GPL-3.0 licensing is a problem

## How it is fast

FasterPAM evaluates swaps for all k medoids at once (an O(k) saving over PAM), and the Rust port uses compact arrays over the distance matrix with optional rayon parallelism.

## What it costs

- Needs a full N x N dissimilarity matrix
- GPL-3.0-or-later

## Problems with the evidence

- Authors' own benchmark, 2022, sklearn_extra 0.2.0
- Times exclude computing the distance matrix
- Python-wrapper timings, not pure Rust

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> Even without parallelization, the FasterPAM in Rust with 4.48 ns per N², is about 4 times less than the original Java FasterPAM implementation with 21.04 ns per N².
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> we report run times normalized by N² averaged over 25 restarts on an AMD EPYC 7302 processor with up to 16 threads for Rust.
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> Our implementations (via the Python wrapper) are the fastest for all algorithms (PAM, Alternating, and FasterPAM).
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> Results on first 10000 MNIST instances with k = 10.
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> kmedoids FasterPAM Python, Rust 5.53 18755648
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> ELKI FasterPAM Java 17.81 18744453
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> kmedoids Alternating Python, Rust 8.91 19238742
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> sklearn_extra Alternating Python 13.44 19238742
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> kmedoids PAM Python, Rust 212.34 18780639
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> sklearn_extra PAM Python 1506.52 18755237
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> sklearn_extra.cluster.KMedoids (v0.2.0,
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> BanditPAM was 55 times slower than FasterPAM in Rust.
>
> — [github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc…](https://github.com/openjournals/joss-papers/blob/f8a7e20aa01ebfe78c4034ffdc97ce56d25b5b01/joss.04183/10.21105.joss.04183.jats)

> This software package has been introduced in JOSS:
>
> — [github.com/kno10/rust-kmedoids/blob/72f7a9f28dbbb0ea31b040c080abaa4…](https://github.com/kno10/rust-kmedoids/blob/72f7a9f28dbbb0ea31b040c080abaa48b22f54a0/README.md)

</details>
