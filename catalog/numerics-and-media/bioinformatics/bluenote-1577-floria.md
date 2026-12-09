# Floria (strain haplotyping in metagenomes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Rust metagenomic strain phaser: with Flye assembly, a third of Strainberry's CPU time while recovering 21% more strain content.

| | |
|---|---|
| **Beats** | Strainberry (long-read strain-aware assembly) and StrainXpress (short reads) |
| **Claimed result** | 40-species/120-strain nanopore community: 5.3 CPU hours phasing + 82 CPU hours Flye assembly vs 263 CPU hours for Strainberry (3.0x, derived from page data) and 146 CPU hours for MetaFlye; short reads 2–6 × faster than StrainXpress |
| **Workload** | Strain-level phasing and assembly of a synthetic 40-species, 120-strain nanopore gut community; short-read strain recovery on simulated data. |
| **Metric** | CPU hours |
| **Measured** | 2024 |
| **Last commit** | 2025-04-10 |
| **Platforms** | Linux, macOS (cargo, Bioconda) |
| **Install** | conda install -c bioconda floria (or cargo install --path . from a clone) |
| **Links** | [repository](https://github.com/bluenote-1577/floria) · [documentation](https://doi.org/10.1093/bioinformatics/btae252) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML) |

## Verdict

On a 40-species, 120-strain nanopore community, Floria used 5.3 CPU hours to phase plus 82 CPU hours for Flye to assemble its haplosets, against 263 CPU hours for Strainberry's phasing and assembly: 3.0x in CPU time, which threads cannot inflate, while recovering 21% more strain content. The abstract's 'over an order of magnitude faster when only phasing is required' sets Floria's phasing alone against Strainberry's phasing plus assembly, so it is not like for like. On short reads Floria was 2-6x faster than StrainXpress but recovered less strain content (72% vs 84%).

**Why tier C:** First-party; CPU hours and thread counts are given, the machine and full benchmarking details are in the supplement.

## Use it when

- Recovering strain haplotypes from long-read metagenomes
- Phasing many samples where Strainberry is too slow

## Skip it when

- Short-read data where StrainXpress's higher recovery matters more than time

## How it is fast

Phases variants into strain haplosets with a fast local read-clustering heuristic over small genomic blocks, leaving base-level assembly to a standard assembler on the partitioned reads.

## What it costs

- Short reads: lower recovery than StrainXpress (72% vs 84%)

## Problems with the evidence

- Most end-to-end time is the downstream Flye assembly
- Phasing-only comparison in the abstract is not like for like

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> faster and recovers 21% more strain content than base-level assembly methods (Strainberry) while being over an order of magnitude faster when only phasing is required.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML)

> Floria’s phasing is fast, with only 5.3 CPU hours being used to phase samples, and an additional 82 CPU hours to assemble haplosets with Flye, in comparison to 263 CPU hours with Strainberry (phasing and assembly) and 146 CPU hours with MetaFlye
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML)

> We first compared Floria to MetaFlye and Strainberry on a 40 gut species (120 strains) synthetic community
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML)

> On average, Floria recovered 72% of the strain content compared to 50% and 84% for Megahit and StrainXPress but was 2–6
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC11211831/fullTextXML)

</details>
