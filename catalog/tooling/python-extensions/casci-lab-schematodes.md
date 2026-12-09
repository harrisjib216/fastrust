# schematodes (exact two-symbol schema symmetry computation for CANA, Python package in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Python bindings via PyO3)` · `MIT` · 🟢 active

> Rust/PyO3 schema-symmetry engine behind CANA 1.0: 10-100x+ faster than CANA 0.1.2 on most random functions, and exact instead of heuristic.

| | |
|---|---|
| **Beats** | CANA 0.1.2's symmetry computation (Python/Cython), the previous implementation in the CANA Boolean-network package |
| **Claimed result** | ≥10x faster than CANA v0.1.2 in 87% and ≥100x in 44% of random k = 5 functions; whole random ensemble in under 10 s |
| **Workload** | Computing two-symbol schemata (input permutation symmetries) of random Boolean functions and the Cell Collective regulatory functions. |
| **Metric** | time per function |
| **Hardware** | 3.9 GHz Intel Core i5 |
| **Measured** | 2025 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Python wheels (PyPI) |
| **Install** | pip install schematodes (pulled in by CANA 1.0.0) |
| **Links** | [repository](https://github.com/CASCI-lab/schematodes) · [documentation](https://doi.org/10.1093/bioinformatics/btaf461) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML) |

## Verdict

In Bioinformatics, the CANA 1.0.0 paper reports that the new Rust/PyO3 schematodes backend finished every symmetry computation in its random ensemble in under 10 s, at least 10x faster than CANA 0.1.2 for 87% of random k = 5 functions and at least 100x for 44%, while being exact where the old sampling heuristic produced wrong schemata in 53% of random functions. The speedup comes from a new exact algorithm as much as from Rust, and highly symmetric functions gain less than 10x; numbers are given only as a scatter plot and these percentages.

**Why tier C:** First-party; the CPU is named and code is public, but per-function times are only plotted and the toolchain is not stated.

## Use it when

- Analysing canalization and symmetry of Boolean network models with CANA
- You need exact two-symbol schemata rather than the old heuristic

## Skip it when

- Highly symmetric functions, where the gain was under 10x

## How it is fast

An exact algorithm enumerates the maximal sets of input configurations invariant under permutation directly in compiled Rust, instead of CANA 0.1.2's sampling of permutations in Python.

## Problems with the evidence

- First-party benchmark; numbers only as percentages and a plot
- Algorithmic change, not a like-for-like port

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> algorithm is not heuristic, and is 100% accurate. It completed all computations in the random ensemble in under 10 s, and its speed is greatly improved for most functions (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML)

> faster in 87% and
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML)

> in 44% of random
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML)

> functions tested). Functions with
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML)

> v0.1.2 heuristic algorithm produces incorrect two-symbol schemata in 58 of the unique CC functions (12%) and in 53% of the randomly generated test ensemble.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML)

> . Benchmarks were run on a 3.9 GHz Intel core i5 CPU.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML)

> group actions as discussed in the Supporting Materials. We identify the maximal sets of input configurations that are invariant under such permutations using a new exact algorithm implemented in Rust as a Python package
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12512137/fullTextXML)

</details>
