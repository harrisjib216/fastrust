# Phylo-rs (phylogenetic tree library, crate phylo)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust phylogenetics library: about 100x faster tree traversal and 10x faster RF distance than DendroPy and peers, though Gotree simulates trees 10x faster.

| | |
|---|---|
| **Beats** | DendroPy and TreeSwift (Python), the common scriptable tree libraries; Gotree (Go), Genesis and CompactTree (C++), ape (R) and the phylotree crate also timed |
| **Claimed result** | Single thread: near 100x speedup in tree traversals and LCA retrieval, 10x in Robinson-Foulds distance, NNI and tree contraction; 10x over Dendropy and phylotree for RF distance; but slower than gotree by a factor of 10 at Yule tree simulation |
| **Workload** | Tree traversal, LCA, Robinson-Foulds distance, NNI, contraction and Yule simulation on random trees of 200 to 10,000 taxa; newick parsing memory up to 100K+ taxa. |
| **Metric** | time per operation and memory |
| **Hardware** | Intel Core i7-10700K @ 3.80GHz, single thread |
| **OS** | Arch Linux (kernel 6.6.28-2-lts) |
| **Measured** | 2025 |
| **Last commit** | 2026-08-08 |
| **Platforms** | Any Rust target, including WebAssembly |
| **Install** | cargo add phylo |
| **Links** | [repository](https://github.com/sriram98v/phylo-rs) · [documentation](https://docs.rs/phylo) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML) |

## Verdict

The BMC Bioinformatics paper reports, single-threaded on an i7-10700K, a near 100x speedup over all compared libraries in tree traversals and LCA queries and about 10x in Robinson-Foulds distance, NNI and contraction, with DendroPy and TreeSwift unable to read trees past 50K-100K taxa. The comparison is loose, though: each library was timed with its own language's timer, and ape and Gotree with the system time utility, which for a command-line tool like Gotree includes process start-up and tree parsing, so the 100x over Gotree on NNI is not like for like. Gotree was also 10 times faster than Phylo-rs at simulating Yule trees. Against the Python libraries the gap is real.

**Why tier C:** First-party; CPU, OS and single-thread setting are stated and benchmarks live in the repository, but timing methods differ per library and the results are given only as plots plus rounded multipliers.

## Use it when

- Pairwise RF distances or traversals over thousands of large trees, e.g. MCMC tree samples
- Trees too deep for DendroPy or TreeSwift (past the Python recursion limit)

## Skip it when

- Simulating Yule trees, where Gotree was 10x faster

## How it is fast

Trees are stored in flat, index-addressed node arenas with optional fxhash maps and bit-vector clade sets, so traversals and bipartition comparisons are cache-friendly loops without Python object overhead; rayon iterators and SIMD bit operations are optional.

## Problems with the evidence

- First-party benchmark with a different timer per library; command-line tools were timed with the system time utility
- Numbers are read from plots and rounded to orders of magnitude

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Each comparison was performed on an Intel(R) Core(TM) i7-10700K 3.80GHz CPU running Arch Linux v6.6.28-2-lts and was executed on a single thread.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML)

> Phylo-rs shows a near 100x speedup in tree traversals and least common ancestor retrievals, and a 10x speedup in computing the Robinson-Foulds distance, Nearest Neighbor Interchange, and tree contraction
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML)

> Phylo-rs achieves a 10x speedup compared to Dendropy and phylotree in computing the RF distance between trees.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML)

> In the simulation of Yule trees, Phylo-rs maintains a similar runtime to that of phylotree, but is still slower than gotree by a factor of 10. Phylo-rs shows a 100x speedup in performing an NNI operation on a tree compared to gotree.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML)

> The runtimes for each algorithm were recorded internally using the respective programming language time utilities;
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML)

> ], the system time utility for ape [
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML)

> Notably, Treeswift and Dendropy cannot read trees with over 50K and 100K taxa, respectively, as these trees exceed the Python depth recursion limit and were excluded from the analysis.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12309125/fullTextXML)

</details>
