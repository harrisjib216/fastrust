# oarfish (long-read transcript quantification)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Rust long-read transcript quantifier with a coverage-aware model; its paper reports it as the fastest alignment-based tool, but only in a chart, and lr-kallisto was faster.

| | |
|---|---|
| **Beats** | NanoCount, Bambu, IsoQuant and other alignment-based long-read quantifiers (ESPRESSO with assembly; lr-kallisto as the pseudoalignment comparator) |
| **Claimed result** | oarfish 6–22 minutes per simulated dataset; 'the fastest execution speed and lowest memory usage amongst the alignment-based tools' (chart only); ESPRESSO 14–30 hours (includes assembly); lr-kallisto 4–11 minutes, faster than oarfish |
| **Workload** | Quantifying simulated ONT direct-RNA/cDNA and PacBio long-read RNA-seq (H9, UHRR, NA12878-seeded) against a transcriptome. |
| **Metric** | elapsed time and peak memory |
| **Measured** | 2025 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, macOS (cargo, Bioconda) |
| **Install** | cargo install oarfish (or conda install -c bioconda oarfish) |
| **Links** | [repository](https://github.com/COMBINE-lab/oarfish) · [documentation](https://doi.org/10.1093/bioinformatics/btaf240) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML) |

## Verdict

oarfish's paper is about accuracy; on speed it says oarfish was the fastest of the alignment-based tools, but the comparators' times are only in Figure 3. The text gives 6–22 minutes for oarfish against 14–30 hours for ESPRESSO, which also assembles transcripts and which the authors say makes little sense to compare directly, and 4–11 minutes for lr-kallisto, which was faster. No text figure supports a ratio against NanoCount or Bambu.

**Why tier D:** First-party; the comparator runtimes are chart-only and no machine or thread count is given in the main text.

## Use it when

- Long-read transcript quantification where accuracy on primary isoforms matters
- You want alignment and quantification in one process without a BAM

## Skip it when

- Raw speed is the priority: lr-kallisto was faster in the same benchmark

## How it is fast

EM over equivalence classes with in-process minimap2-rs alignment, skipping the intermediate BAM and its largely serial parsing.

## Problems with the evidence

- Comparator runtimes are chart-only
- Speed is a secondary claim of an accuracy paper

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> demonstrates the fastest execution speed and lowest memory usage amongst the alignment-based tools, not far from that of the only pseudoalignment-based tool tested.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML)

> exhibited the highest resource demands, with runtimes approaching 14–30 hours and memory consumption nearing 140–160 GB.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML)

> which relies on pseudoalignment rather than full nucleotide-level alignment, required the least time and memory to complete quantification, as expected (generally 4–11 minutes and
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML)

> also demonstrated very fast quantification and low memory requirements, completing the analyses in just 6–22 minutes while using only
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML)

> The remaining methods were slower (some substantially) and required more (some substantially) memory than
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12261437/fullTextXML)

</details>
