# go3 (GO term and gene semantic similarity for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (Python bindings via PyO3)` · `MIT` · 🟢 active

> PyO3 GO semantic-similarity library: 13-24x faster than GOATOOLS and 2-4x faster than FastSemSim in its maintained benchmark, below the preprint's 10^3x.

| | |
|---|---|
| **Beats** | GOATOOLS 1.3.11 (pure Python), the reference Python GO library; FastSemSim 1.0.0 (Python) is the fastest alternative; GOSemSim and simona (R) also timed |
| **Claimed result** | Preprint: up to 5x faster loading and up to x 10^3 speedup for gene similarity vs GOATOOLS; docs (M3 Pro): 24× faster than GOATOOLS on 5,050 term pairs and 13× on 100 gene pairs; vs FastSemSim 2.8 ms vs 10.4 ms (4×) and 1.02 s vs 2.39 s (2×); loading 1.53 s vs FastSemSim 5.44 s |
| **Workload** | Loading the human GO annotation corpus with information content, then Lin term similarity (up to 5,050 pairs) and Lin + BMA gene similarity (100 pairs), Biological Process. |
| **Metric** | time (median of 5 runs) and peak memory |
| **Hardware** | Apple M3 Pro (11 logical cores, 18 GB RAM); 8 threads where the tool supports it |
| **OS** | macOS 26.2 (Python 3.12.2, R 4.5.1) |
| **Toolchain** | go3 2.1.0; GOATOOLS 1.3.11, FastSemSim 1.0.0, GOSemSim 2.36.0, simona 1.8.1 |
| **Measured** | 2026-03 |
| **Last commit** | 2026-11-17 |
| **Platforms** | Python 3 wheels (PyPI) |
| **Install** | pip install go3 |
| **Links** | [repository](https://github.com/Mellandd/GO3) · [documentation](https://go3.readthedocs.io/en/latest/benchmarks.html) · [benchmark](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md) |

## Verdict

The preprint abstract claims up to 5x faster loading and up to 10^3x faster gene similarity than GOATOOLS. The repository's current benchmark, run on an Apple M3 Pro with 8 threads for tools that can use them, shows go3 fastest in every workload but by less: 24x over GOATOOLS for 5,050 term pairs and 13x for 100 gene pairs, and only 2-4x over the fastest Python alternative, FastSemSim (1.02 vs 2.39 s for gene pairs, 2.8 vs 10.4 ms for term pairs). go3 also parallelizes while GOATOOLS does not. Results agree closely with GOATOOLS (Pearson r > 0.97). It is the fastest option, but the 10^3 headline is not what the maintained benchmark shows.

**Why tier A:** First-party, but versions of all tools, hardware, OS, thread count, protocol (2 warmups, 5 timed runs, bootstrap CIs) and the benchmark script are published.

## Use it when

- Batch GO term or gene semantic similarity from Python, where GOATOOLS is slow
- You want GOATOOLS-compatible values (r > 0.97) with lower load time

## Skip it when

- Tiny inputs, where fixed per-call overhead dominates

## How it is fast

The ontology, annotations and information content are held in compact Rust structures built once, ancestor sets and MICA lookups are precomputed, and batch term and gene comparisons run in parallel on a rayon pool instead of Python loops over GOATOOLS objects.

## What it costs

- More peak memory than GOSemSim and FastSemSim (768 MB vs 571 and 617 MB)

## Problems with the evidence

- First-party benchmark on a laptop
- go3 used 8 threads; GOATOOLS is single-threaded
- The preprint's 10^3x figure is not reproduced by the current benchmark page

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Compared to GOATOOLS, the state of the art, it achieves up to 5x speedup and 25x lower memory footprint when loading the GO ontology and gene annotations, and up to x 10  3 speedup when calculating semantic similarities between genes, while preserving output compatibility.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1078870…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1078870%20AND%20SRC:PPR&format=json&resultType=core)

> | Hardware | Apple M3 Pro (11 logical cores, 18 GB RAM) |
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

> | Threads | 8 (where the tool supports parallelism) |
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

> | Loading + IC | **1.53 s / 768 MB** | FastSemSim 5.44 s | simona 19.07 s |
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

> | Term similarity, 5,050 pairs | **2.8 ms** | FastSemSim 10.4 ms (4× slower) | GOSemSim 1,217 s (~4×10⁵ slower) |
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

> | Gene similarity, 100 pairs (BMA) | **1.02 s** | FastSemSim 2.39 s (2× slower) | TaxaGO 25.2 s (25× slower) |
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

> At 5,050 term pairs (Lin, BP), GO3 is 4× faster than FastSemSim, 24× faster than GOATOOLS
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

> At 100 gene pairs (Lin + BMA, BP), GO3 is 2× faster than FastSemSim, 5× faster than simona, 13× faster than GOATOOLS
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

> GOSemSim and FastSemSim use less peak memory (571 MB and 617 MB respectively) at the cost of substantially longer load times.
>
> — [github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a…](https://github.com/Mellandd/GO3/blob/68f58f7f17d53a6188f5d42cc7aebf35da4d2a63/docs/source/benchmarks.md)

</details>
