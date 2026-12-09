# caugi (causal graph interface for R with a Rust CSR core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust (extendr) with an R interface` · `MIT` · 🟢 active

> A Rust-backed causal graph package for R whose precomputed indexes answer descendant and subgraph queries in milliseconds where bnlearn, pcalg and dagitty take hundreds of milliseconds to seconds.

| | |
|---|---|
| **Beats** | The R causal-graph packages igraph, bnlearn, dagitty, ggm and pcalg (with Python pgmpy and Java Tetrad as reference points) |
| **Claimed result** | Dense n = 10000 DAG: descendants caugi roughly a tenth of a millisecond vs pcalg and bnlearn several hundred milliseconds vs Tetrad about ten seconds; subgraph caugi and igraph around 1-2 ms vs bnlearn over two seconds; ggm and dagitty one to two orders of magnitude slower by n = 1000 |
| **Workload** | Parent, child, descendant, Markov-blanket, d-separation and subgraph queries on random DAGs with 100 to 10,000 nodes and average in-degree 3 or 6 |
| **Metric** | query time (bench::mark, charted) |
| **OS** | Linux |
| **Toolchain** | caugi 1.2.0.9000, igraph 2.2.2, bnlearn 5.1, dagitty 0.3.4, ggm 2.5.2, pcalg 2.7.12, pgmpy 1.1.2, Tetrad 7.6.10 |
| **Measured** | 2026-06-17 |
| **Last commit** | 2026-11-20 |
| **Platforms** | R (CRAN) |
| **Install** | install.packages("caugi") |
| **Links** | [repository](https://github.com/frederikfabriciusbjerre/caugi) · [documentation](https://caugi.org/) · [benchmark](https://caugi.org/articles/performance.html) |

## Verdict

The package's performance vignette (precomputed 2026-06-17) shows the query-side win it designs for: on a dense 10,000-node DAG, a descendants query took roughly a tenth of a millisecond in caugi against several hundred milliseconds for pcalg and bnlearn and about ten seconds for Tetrad, and subgraph() stayed around 1-2 ms where bnlearn took over two seconds. Graph construction is deliberately more expensive and every mutation triggers a rebuild, and the results are given as charts with rounded figures in the text.

**Why tier D:** First-party; benchmark code and package versions are in the vignette, but results are plotted and the text gives only rounded magnitudes, with no hardware beyond a host name.

## Use it when

- Many queries (d-separation, ancestors, Markov blankets) against moderately large causal graphs from R
- Causal discovery or simulation loops that query a fixed graph repeatedly

## Skip it when

- Workloads that mutate the graph between nearly every query, which pay the rebuild each time
- Tiny graphs, where all packages answer in microseconds

## How it is fast

Graphs are stored as an immutable compressed-sparse-row structure in Rust with parent, child and neighbour indexes built up front, so queries are array lookups and traversals in native code; the price is a full lazy rebuild after any change.

## What it costs

- Higher memory and construction cost than adjacency-matrix packages

## Problems with the evidence

- Results are in charts; the text gives rounded magnitudes only
- Measured with a development version (1.2.0.9000) on one unnamed Linux host

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks below are precomputed , with the last run on 2026-06-17T10:37:16+0200 on host terra (Linux). Versions: caugi 1.2.0.9000 igraph 2.2.2 bnlearn 5.1 dagitty 0.3.4 ggm 2.5.2 pcalg 2.7.12 pgmpy 1.1.2 Tetrad 7.6.10.
>
> — [caugi.org/articles/performance.html](https://caugi.org/articles/performance.html)

> Descendants on the dense n = 10000 n = 10000 fixture is where the design differences blow up: Tetrad takes about ten seconds , while pcalg and bnlearn reach several hundred milliseconds— caugi finishes the same query in roughly a tenth of a millisecond
>
> — [caugi.org/articles/performance.html](https://caugi.org/articles/performance.html)

> caugi and igraph are the only packages that stay in the low-single-digit milliseconds at n = 10000 n = 10000 (around 1-2 ms).
>
> — [caugi.org/articles/performance.html](https://caugi.org/articles/performance.html)

> pgmpy reaches tens to hundreds of milliseconds, Tetrad several hundred, and bnlearn over two seconds.
>
> — [caugi.org/articles/performance.html](https://caugi.org/articles/performance.html)

> by n = 1000 n = 1000 they are already one to two orders of magnitude slower than the rest
>
> — [caugi.org/articles/performance.html](https://caugi.org/articles/performance.html)

> The caugi graph objects are expensive to build. This is the performance downside of using caugi .
>
> — [caugi.org/articles/performance.html](https://caugi.org/articles/performance.html)

</details>
