# PhyloDM

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟡 stale

> Rust/PyO3 phylogenetic distance-matrix builder; 183x less CPU time and 94% less memory than DendroPy on a 30,000-taxon tree.

| | |
|---|---|
| **Beats** | DendroPy's PhylogeneticDistanceMatrix (pure Python) |
| **Claimed result** | 30,000 taxa: ~1 minute of CPU time (183x faster than DendroPy) and ~14GB of memory (94% less than DendroPy) |
| **Workload** | Building the pairwise distance matrix of a random tree with 10 to 30,000 taxa, 5 trials per size |
| **Metric** | CPU time and peak memory |
| **Hardware** | Intel Xeon E5-2650 v3 @ 2.30GHz |
| **Measured** | 2022 |
| **Last commit** | 2024-10-08 |
| **Platforms** | Python 3.9+ wheels for 64-bit Unix (PyPI, Bioconda), and Rust |
| **Install** | pip install phylodm (or cargo add phylodm) |
| **Links** | [repository](https://github.com/aaronmussig/PhyloDM) · [documentation](https://docs.rs/phylodm) · [benchmark](https://github.com/aaronmussig/PhyloDM/blob/b25dcf7bbe999c2b42d1d7ebbe1b4cfe18aeacf1/README.md) |

## Verdict

For a 30,000-taxon tree the README reports about 1 minute of CPU time, 183x less than DendroPy, and about 14 GB of memory, 94% less; the Snakefile that produced the chart is in the repository. Filling an n-by-n matrix from a tree is a tight numeric loop, where a Rust core with a NumPy result beats pure-Python object traversal by this kind of margin, and the README itself says DendroPy is the better choice for small trees.

**Why tier C:** First-party, with the benchmark Snakefile public and the CPU named; per-size figures are only in a chart and no rustc version is given.

## Use it when

- Distance matrices for trees with thousands of taxa
- GTDB-scale workflows where DendroPy runs out of memory or time

## Skip it when

- Small trees, where the README recommends DendroPy for its features
- You need the rest of DendroPy (tree manipulation, I/O formats) more than the matrix

## How it is fast

The tree is held in compact Rust arrays and distances are accumulated in a native loop into a single f64 matrix handed to NumPy, instead of DendroPy building Python objects for every taxon pair.

## What it costs

- GPL-3.0
- Only builds distance matrices (plus a few helpers); the tree still comes from Newick or DendroPy

## Problems with the evidence

- Per-size results are only in an SVG chart
- No rustc version or build flags stated
- The memory figure is still O(n^2): 14 GB at 30,000 taxa

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> For a tree with 30,000 taxa, PhyloDM will use:  * ~14GB of memory (94% less than DendroPy) * ~1 minute of CPU time (183x faster than DendroPy).
>
> — [github.com/aaronmussig/PhyloDM/blob/b25dcf7bbe999c2b42d1d7ebbe1b4cf…](https://github.com/aaronmussig/PhyloDM/blob/b25dcf7bbe999c2b42d1d7ebbe1b4cfe18aeacf1/README.md)

> Tests were executed using `scripts/performance/Snakefile` on an Intel(R) Xeon(R) CPU E5-2650 v3 @ 2.30GHz.
>
> — [github.com/aaronmussig/PhyloDM/blob/b25dcf7bbe999c2b42d1d7ebbe1b4cf…](https://github.com/aaronmussig/PhyloDM/blob/b25dcf7bbe999c2b42d1d7ebbe1b4cfe18aeacf1/README.md)

> For large numbers of taxa it is beneficial to use PhyloDM, however, if you have a small number  of taxa in the tree it is beneficial to use DendroPy for the great features it provides.
>
> — [github.com/aaronmussig/PhyloDM/blob/b25dcf7bbe999c2b42d1d7ebbe1b4cf…](https://github.com/aaronmussig/PhyloDM/blob/b25dcf7bbe999c2b42d1d7ebbe1b4cfe18aeacf1/README.md)

</details>
