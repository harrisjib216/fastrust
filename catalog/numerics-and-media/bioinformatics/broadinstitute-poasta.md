# POASTA (optimal gap-affine partial order alignment)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Optimal partial order aligner in Rust: 4.1x faster than SPOA on average (up to 9.8x) with less memory, though banded abPOA is faster still.

| | |
|---|---|
| **Beats** | SPOA (C++, SIMD; the only other partial order aligner that guarantees optimal alignments); abPOA (banded, non-optimal) also compared |
| **Claimed result** | Full MSAs of 13 bacterial gene sets vs SPOA: average speed-up of 4.1×, up to 9.8×, faster in 12 of 13; SPOA used 2.6× more memory; abPOA (non-optimal) is 3.5× faster than POASTA |
| **Workload** | Progressive partial order alignment of 140-2385 bacterial housekeeping-gene sequences per set (1-4 kbp, 82-97% pairwise ANI) into a full MSA, gap-affine scoring, optimal alignment. |
| **Metric** | time and peak memory |
| **Measured** | 2024 |
| **Last commit** | 2026-10-22 |
| **Platforms** | Linux and macOS (build from source with cargo) |
| **Install** | cargo install --git https://github.com/broadinstitute/poasta |
| **Links** | [repository](https://github.com/broadinstitute/poasta) · [documentation](https://doi.org/10.1093/bioinformatics/btae757) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML) |

## Verdict

In the Bioinformatics paper, POASTA built complete MSAs of 13 bacterial housekeeping-gene sets faster than SPOA in 12 of them, with an average speed-up of 4.1x and up to 9.8x, while SPOA needed 2.6x more memory on average. The gain comes from an A* search that prunes alignment states and is largest above 90% identity and for genes longer than 1500 bp. SPOA was faster on the most divergent set (82.6% ANI), and abPOA, which does not guarantee optimal alignments, was 3.5x faster than POASTA while finding the optimum 99.8% of the time.

**Why tier C:** First-party (Broad Institute authors) with a public benchmark suite (poa-bench), but the text states no hardware or tool versions and the per-dataset runtimes are plotted.

## Use it when

- You need guaranteed-optimal POA/MSA of similar sequences (above 90% identity)
- Long sequences where SPOA's full DP matrix runs out of memory

## Skip it when

- Highly divergent sequences, where SPOA was faster
- Near-optimal is enough: abPOA was 3.5x faster and optimal 99.8% of the time

## How it is fast

Treats alignment to the graph as an A* shortest-path search with a gap-cost heuristic, greedily extends exact matches, and prunes states that cannot be on the optimal path (using superbubble topology), so it computes far fewer DP cells than SPOA's full SIMD matrix.

## What it costs

- No prebuilt binaries or conda package listed in the README; build from source

## Problems with the evidence

- First-party benchmark with no hardware or version details in the text
- Gains depend strongly on sequence identity and length

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> We benchmarked POASTA against the state-of-the-art on several diverse bacterial gene datasets and demonstrated an average speed-up of 4.1× and up to 9.8×, using less memory.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

> For 12 of 13 datasets, POASTA computed the complete MSA faster than SPOA, achieving an average speed-up of 4.1×. The highest speed-up was 9.8× (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

> ). The one instance where SPOA was faster corresponded to the gene set with the lowest pairwise ANI (82.6%). POASTA’s strongest relative performance was in settings with ANIs of 90%–100% and sequences longer than 1500 bp (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

> ). Furthermore, SPOA required, on average, 2.6× more memory than POASTA (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

> ). As expected, due to its adaptive banding strategy, abPOA is faster than POASTA (3.5×;
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

> For our dataset, we found that abPOA found the optimal alignment the vast majority (99.8%) of the time
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

> We assessed POASTA’s runtime and memory compared to SPOA, the only other POA algorithm that guarantees optimal POAs (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

> POASTA is written in Rust and available under the BSD-3-clause license at
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11755094/fullTextXML)

</details>
