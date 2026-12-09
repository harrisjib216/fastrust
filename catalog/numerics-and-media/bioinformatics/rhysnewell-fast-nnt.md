# fast-nnt (neighbour-net splits networks for R, Python and the CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (R and Python bindings)` · `GPL-3.0` · 🟢 active

> Scriptable Rust neighbour-net that reproduces SplitsTree: about 11x faster than SplitsTree6 at 3333 taxa with less than half the memory.

| | |
|---|---|
| **Beats** | SplitsTree6 (Java, the reference neighbour-net implementation), plus SplitsPy and R phangorn |
| **Claimed result** | 3333 taxa: ∼148 seconds vs ∼1640 seconds for SplitsTree6 (11-fold); ∼8× and ∼11× at the two largest sizes; small inputs: ∼0.02–0.28 s vs ∼8–13 s for SplitsTree6, ∼0.9–21 s for SplitsPy and ∼0.8–187 s for phangorn |
| **Workload** | Building neighbour-net splits networks from distance matrices of simulated populations (msprime with migration) from 30 to 3333 taxa, ten replicates per size. |
| **Metric** | time (elapsed) and peak RAM |
| **Measured** | 2026 |
| **Last commit** | 2026-08-08 |
| **Platforms** | Linux, macOS, Windows (CLI via cargo; pip fastnntpy; R via r-universe) |
| **Install** | pip install fastnntpy (or the fastnntr R package) |
| **Links** | [repository](https://github.com/rhysnewell/fast-nnt) · [documentation](https://doi.org/10.1093/bioinformatics/btag577) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML) |

## Verdict

In the Bioinformatics application note, fast-nnt finished 3333 taxa in about 148 seconds against about 1640 seconds for SplitsTree6 (11-fold), and 2500 taxa about 8x faster, with less than half the memory (766-959 MiB vs 2-2.3 GiB); at 100 taxa or fewer it took 0.02-0.28 s against 8-13 s for SplitsTree6, which is largely JVM and workflow overhead. The timed configuration is fast-nnt's fastest (Closest-Pair ordering + Active-Set), while the configuration that reproduces SplitsTree6 output is Multi-Way + Active-Set, and thread counts are not stated, so the 11x is an upper figure for like-for-like output.

**Why tier C:** First-party; ten replicates (three for SplitsTree6 at the largest size), a public repository and archive, but no hardware or thread counts in the text and the fastest fast-nnt configuration is compared.

## Use it when

- Neighbour networks inside R or Python pipelines or on HPC, without the SplitsTree GUI
- Thousands of taxa, where SplitsPy and phangorn do not scale

## Skip it when

- Interactive exploration and editing of networks, which SplitsTree's GUI does

## How it is fast

A direct Rust translation of the SplitsTree4/6 neighbour-net ordering and split-weight algorithms with optional threading, run as a native binary or in-process from R/Python instead of a Java GUI workflow with file round-trips.

## What it costs

- Output is near-identical, not byte-identical, to SplitsTree for some configurations

## Problems with the evidence

- The fastest configuration is timed, not the one that exactly reproduces SplitsTree6
- No hardware or thread counts in the text

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> fast-nnt is substantially faster and more memory-efficient than existing tools, completing analyses of 3333 taxa in ∼148 seconds compared to ∼1640 seconds for SplitsTree6, an 11-fold improvement, while using less than half the memory.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML)

> = 3333 in ∼148 s, representing an ∼8× and ∼11× speedup over SplitsTree6 respectively. Memory usage at
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML)

> already outperforms all alternatives: completion in ∼0.02–0.28 s versus ∼0.9–21 s for SplitsPy, ∼8–13 s for SplitsTree6, and ∼0.8–187 s for
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML)

> The fastest fast-nnt configuration is shown (Closest-Pair ordering + Active-Set inference; all combinations in
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML)

> The ordering method and inference algorithm are independently selectable, and the default configuration (MW ordering + AS inference) reproduces SplitsTree6 output.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13481693/fullTextXML)

</details>
