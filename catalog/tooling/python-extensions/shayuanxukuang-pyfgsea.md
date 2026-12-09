# PyFgsea (Rust-backed preranked GSEA for Python, aligned with R fgseaMultilevel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust core with Python bindings (PyO3)` · `MIT` · 🟢 active

> Rust-backed Python GSEA matching fgseaMultilevel: 1.35 s vs 189 s for GSEApy on a large run, but those tools use different estimators, and fgsea's own time looks dominated by R start-up.

| | |
|---|---|
| **Beats** | GSEApy 1.1.11 (the common Python GSEA package) and BlitzGSEA 1.3.54, plus the R reference fgsea 1.32.2 (fgseaMultilevel), all with 4 threads |
| **Claimed result** | Large benchmark (20k genes, 5k sets, 4 threads): PyFgsea 1.35 s / 68.0 MB vs BlitzGSEA 18.00 s / 611.4 MB and GSEApy 189.42 s / 5891.1 MB; R fgsea 8.415143728256226 s (repo table); rolling-window runner ∼1.9-fold end-to-end and up to 7.47-fold vs per-window runs |
| **Workload** | Preranked GSEA on synthetic rankings at three sizes (12k genes/200 sets to 20k genes/5k sets), and rolling-window GSEA along a single-cell pseudotime trajectory. |
| **Metric** | time (wall-clock, mean of three runs) and peak RSS |
| **Hardware** | 2x Intel Xeon Platinum 8352Y (64 cores / 128 threads), 1.5 TiB RAM; 4 threads per tool |
| **OS** | Ubuntu 22.04.1 LTS |
| **Toolchain** | Python 3.10.19, R 4.4.3 with fgsea 1.32.2, GSEApy 1.1.11, BlitzGSEA 1.3.54; PyFgsea 0.1.4 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-09-02 |
| **Platforms** | Python 3.9+ (PyPI) |
| **Install** | pip install pyfgsea |
| **Links** | [repository](https://github.com/shayuanxukuang/pyfgsea) · [documentation](https://doi.org/10.1093/bioinformatics/btag257) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML) |

## Verdict

In Bioinformatics, on the large case (20k genes, 5k gene sets, 4 threads, dual Xeon Platinum 8352Y), PyFgsea took 1.35 s and 68 MB. BlitzGSEA took 18.00 s and 611 MB, and GSEApy 189.42 s and 5.9 GB. Those are real gains for Python users, but the three tools do not compute the same thing: GSEApy uses classic permutation testing, BlitzGSEA an analytic approximation, and PyFgsea the multilevel estimator. Against R fgsea, the implementation it reproduces, the main text gives no runtime; the repository's table has fgsea at 8.42 s on the large case and 6.37 s on the small one (200 sets) against PyFgsea's 0.16 s. A near-constant R time across a 25x change in gene-set count suggests that R start-up and package loading dominate the fgsea wall clock (inferred from page data), so the roughly 6x over fgsea (derived from page data) is mostly fixed overhead. The headline 1.9x and 7.47x are PyFgsea's stateful rolling-window runner against its own per-window runs.

**Why tier A:** First-party, but the hardware, OS, tool versions and thread settings are stated, and the repository includes reproduction scripts, pinned R environments and the results table.

## Use it when

- You want fgseaMultilevel-style P values from Python without calling R
- Hundreds of rolling-window GSEA runs along a single-cell trajectory

## Skip it when

- You already run fgsea inside a long-lived R session; the per-call gap there is likely much smaller

## How it is fast

A Rust core, called through PyO3, scores pathways in parallel with work-stealing threads, reuses intermediate buffers, and implements fgsea's multilevel adaptive sampling instead of brute-force permutations. A stateful runner reuses work across overlapping trajectory windows.

## What it costs

- Rolling-window significance uses only within-window FDR correction

## Problems with the evidence

- First-party benchmark; the fgsea comparison is only in the supplement and repository table
- The Python baselines use different P-value estimators

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> online). In the large benchmark (20k genes, 5k gene sets), PyFgsea completed in 1.35 s with 68.0 MB PeakRSS, compared with 18.00 s and 611.4 MB for BlitzGSEA and 189.42 s and 5891.1 MB for GSEApy. These gains are primarily attributable to the Rust backend, pathway-level parallelism, and careful reuse of intermediate buffers.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML)

> Benchmarks were conducted on a server equipped with dual Intel Xeon Platinum 8352Y CPUs (64 cores/128 threads, @2.20 GHz) and 1.5 TiB RAM, running Ubuntu 22.04.1 LTS. Software versions were Python 3.10.19, R 4.4.3 (fgsea 1.32.2), GSEApy 1.1.11, and BlitzGSEA 1.3.54. To ensure fairness, multithreading was controlled: PyFgsea and Python baselines used 4 threads (via
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML)

> values relative to the R fgseaMultilevel reference. Its stateful rolling-window engine further reduces repeated trajectory-analysis overhead, yielding ∼1.9-fold end-to-end wall-time speedup in a conservative stress test and, in a narrower 100-window component benchmark, up to 7.47-fold acceleration.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML)

> ), machine-precision identical for enrichment scores (ES), and statistically faithful for nominal
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13197117/fullTextXML)

> Tool,,,BlitzGSEA,GSEApy,PyFgsea,R_fgsea,BlitzGSEA,GSEApy,PyFgsea,R_fgsea
>
> — [github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf2…](https://github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf24b5aa013a61b/results/table1_formatted.csv)

> Large,20000,5000,18.004592180252075,189.42145991325378,1.348646879196167,8.415143728256226,611.41015625,5891.078125,68.015625,1620.01953125
>
> — [github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf2…](https://github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf24b5aa013a61b/results/table1_formatted.csv)

> Small,12000,200,5.219288349151611,5.055093288421631,0.15512871742248535,6.370843172073364,570.0234375,269.95703125,49.921875,1309.24609375
>
> — [github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf2…](https://github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf24b5aa013a61b/results/table1_formatted.csv)

> The paper used PyFgsea 0.1.4 with R fgsea 1.32.2.
>
> — [github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf2…](https://github.com/shayuanxukuang/pyfgsea/blob/ff239cd74af0016ab46b14caaaf24b5aa013a61b/README.md)

</details>
