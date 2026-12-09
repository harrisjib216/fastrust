# fastlin (Mycobacterium tuberculosis lineage typing from reads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust MTBC lineage typer that answers in 2-14 s per sample, 'at least an order of magnitude' faster than TB-profiler or SKA, which do much more than lineage typing.

| | |
|---|---|
| **Beats** | TB-profiler 4.4.2 (read mapping, the usual way MTBC lineages are assigned) and SKA 1.0 (split k-mers) |
| **Claimed result** | 16 SRA samples, single CPU: at least an order of magnitude faster than SKA and TB-profiler; 2 to 14 s per sample (under 5 s with an 80× k-mer coverage cap); 4 MB peak memory vs several GB |
| **Workload** | Assigning MTBC lineages (and detecting mixtures) from paired-end 150 bp FASTQ files of 16 SRA samples of varying depth by scanning reads for lineage barcode k-mers. |
| **Metric** | time (wall time per sample) and peak memory |
| **Hardware** | Apple M2 MacBook Air (2022), 8 GB RAM, single CPU |
| **OS** | macOS |
| **Toolchain** | fastlin 0.1.0, SKA 1.0, TB-profiler 4.4.2 |
| **Measured** | 2023 |
| **Last commit** | 2025-06-22 |
| **Platforms** | Linux and macOS (cargo, bioconda) |
| **Install** | cargo install fastlin (or conda install -c bioconda fastlin) |
| **Links** | [repository](https://github.com/rderelle/fastlin) · [documentation](https://doi.org/10.1093/bioinformatics/btad648) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10627351/fullTextXML) |

## Verdict

The Bioinformatics application note reports fastlin at least an order of magnitude faster than SKA and TB-profiler on 16 SRA samples on one CPU of an M2 MacBook Air, with 2 to 14 s per sample and at most 4 MB of memory against several GB. The authors note that both baselines are not dedicated to lineage typing and produce much more (all SNPs, drug-resistance predictions), so the comparison is between different jobs, and the baseline runtimes appear only in a figure. The claim holds only in the narrow sense that, if lineage is all you need, fastlin gets it in seconds.

**Why tier D:** First-party; the ratio is given only as 'at least an order of magnitude' with baseline timings in a figure, though the machine and tool versions are stated.

## Use it when

- Lineage typing and mixture detection across thousands of M. tuberculosis read sets
- Very low-memory environments

## Skip it when

- You also need drug-resistance calls or full SNP sets, which TB-profiler produces anyway

## How it is fast

Looks only for the k-mers that span lineage-barcode SNPs (split k-mers with a variable middle base) and can stop reading a sample early once enough barcode coverage is seen, instead of mapping or counting all reads.

## What it costs

- Limited to lineages defined by its barcode set

## Problems with the evidence

- Baselines generate much more information than fastlin, so the speedup compares different tasks
- Ratio given only as an order of magnitude; baseline timings are in a figure

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> It is important to note that these two bioinformatics tools are not fully dedicated to lineage typing and generate more information than fastlin does (e.g. all SNPs, drug resistance predictions). For this benchmark we used 16 SRA samples representing a large range of sequencing depths, all composed of paired-end 150 bp reads. We observed that fastlin was at least an order of magnitude faster than …
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10627351/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10627351/fullTextXML)

> ). Using a maximum k-mer coverage threshold of 80×, fastlin’s running times were consistently under 5 s. Fastlin also exhibited minimal memory footprint, reaching a maximum use of only 4 MB in this benchmark, whereas both SKA and TB-profiler require several GB.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10627351/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10627351/fullTextXML)

> Runtime benchmarks were performed with SKA v1.0 and TB-profiler v4.4.2 (with 6G RAM memory) and fastlin v0.1.0 on a Macbook Air laptop (M2, 8G RAM, 2022) using a single CPU.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10627351/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10627351/fullTextXML)

</details>
