# ML-Rules 3 (rule-based simulator for dynamic compartments)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust rewrite of the ML-Rules cell-biology simulator that ran a fission-yeast benchmark in 0.124 s against 12.4 s for the Java ML-Rules 2.

| | |
|---|---|
| **Beats** | ML-Rules 2, the previous Java implementation of the ML-Rules multi-level rule-based modelling language |
| **Claimed result** | Fission yeast model to 1000 min: ML-Rules 2 12.4 s vs ML-Rules 3 0.124 s with templates (roughly 2-order speedup; 100x, derived from page data), 0.259 s without templates and 0.321 s with network-free attributes (26 to 18 times faster) |
| **Workload** | Stochastic simulation of a multi-cellular fission yeast model with cell division and mating-type switching, run to 1000 minutes of simulated time, 20 replications |
| **Metric** | Run time and reactions per second |
| **Hardware** | Intel Core i9-13900K |
| **Toolchain** | Rust 1.74 |
| **Measured** | 2024 |
| **Last commit** | 2025-08-15 |
| **Platforms** | Native command line (cargo) and WebAssembly in the browser (mlrules.pages.dev) |
| **Install** | git clone https://git.informatik.uni-rostock.de/mosi/ml-rules3-official.git && cargo build --release |
| **Links** | [repository](https://git.informatik.uni-rostock.de/mosi/ml-rules3-official) · [documentation](https://doi.org/10.1371/journal.pone.0312813) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML) |

## Verdict

In the peer-reviewed paper, a multi-cellular fission-yeast model run to 1000 minutes (20 replications) takes 12.4 s in ML-Rules 2 and 0.124 s in ML-Rules 3 with performance templates (100x, derived from page data), 0.259 s without templates and 0.321 s with network-free attributes enabled, which the authors summarise as 26 to 18 times faster. It is one model and the authors' own comparison, but hardware, Rust version and code are all given.

**Why tier A:** First-party but peer reviewed (PLOS ONE 2024), with the CPU and Rust version stated and the simulator and benchmark models public in the institute's GitLab.

## Use it when

- Rule-based stochastic models with nested, dynamic compartments (cells dividing, merging or moving)
- You want the same models runnable in the browser through WebAssembly

## Skip it when

- Your model is a flat reaction network that existing SSA tools already handle
- You rely on ML-Rules 2 language features or tooling not ported to ML-Rules 3

## How it is fast

Rate expressions that would otherwise be interpreted as ASTs are replaced by generated, partially evaluated Rust code (performance templates) that is cached and reused across runs, reaction selection uses a propensity tree with likely reactions sorted towards the root, and the model runs as a flat static network that is re-optimized only when the compartment structure changes.

## What it costs

- The fastest mode depends on generated performance templates, which have to be built the first time a new expression is met

## Problems with the evidence

- One benchmark model, measured by the authors
- Enabling network-free attributes cuts the gain to 18x
- Measured with Rust 1.74 in 2024

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> All performance experiments were conducted using an intel i9-13900K CPU, running Rust 1.74.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML)

> ML-Rules 2 12.4 40.8 ML-Rules 3 0.124 (0.190) 4190 (2690) ML-Rules 3—network free 0.321 (0.352) 1590 (1440) ML-Rules 3—w/o templates 0.259 (0.331) 1950 (1530)
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML)

> ML-Rules 3 is significantly faster than the previous Java implementation, ML-Rules 2. If performance templates are used, we observe a roughly 2-order speedup. Even without the templates, the performance is 26 to 18 times faster.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML)

> The fission yeast model is executed until 1000 minutes (20 replications).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11527154/fullTextXML)

</details>
