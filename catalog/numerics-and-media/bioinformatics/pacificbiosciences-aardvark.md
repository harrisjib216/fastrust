# Aardvark (small-variant and SV benchmarking against a truth set)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust variant-benchmarking tool with hap.py-compatible genotype scoring plus a basepair score, reported about 18x faster than hap.py.

| | |
|---|---|
| **Beats** | hap.py with vcfeval (Illumina/RTG), the de facto small-variant benchmarking tool |
| **Claimed result** | approximately 18x faster than hap.py, with genotype F1 near parity; no machine or thread counts in the main text (Aardvark's own resource charts use 16 threads) |
| **Workload** | Comparing query small-variant call sets (short- and long-read) against GIAB v4.2.1 truth sets with stratifications. |
| **Metric** | wall time |
| **Measured** | 2026 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS (Bioconda, release binaries) |
| **Install** | conda install -c bioconda aardvark (or a release binary) |
| **Links** | [repository](https://github.com/PacificBiosciences/aardvark) · [documentation](https://doi.org/10.1186/s13059-026-04165-0) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13520500/fullTextXML) |

## Verdict

The Genome Biology paper reports Aardvark running about 18x faster than hap.py while its genotype score stays near parity with hap.py's F1 (slightly higher from zygosity counting and representation matching). The main text gives no hap.py thread count or timing table, and the repository's performance page has placeholder text for the comparison and only charts of Aardvark's own resource use at 16 threads, so the ratio cannot be checked here.

**Why tier C:** First-party; the main text gives the ratio without a machine or thread settings (they may be in the supplement); binaries and VCFs are on Zenodo.

## Use it when

- Benchmarking variant callers against GIAB truth sets during method development
- Tandem repeats and medium SVs where representation differences mislead genotype matching

## Skip it when

- You need byte-for-byte hap.py numbers for comparison with published results

## How it is fast

Splits the comparison into independent regional sub-problems solved in parallel threads in compiled code, instead of hap.py's Python/C++ pipeline with vcfeval.

## What it costs

- Larger comparison windows improve basepair F1 but triple the runtime

## Problems with the evidence

- Thread counts and machine for the 18x not in the main text
- First-party

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> while running approximately 18x faster than hap.py to support rapid method development.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13520500/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13520500/fullTextXML)

> The genotyping scoring scheme is nearly identical to hap.py, with slightly increased F1 scores driven by minor differences in counting zygosity errors and improvements in representation matching.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13520500/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13520500/fullTextXML)

> This section is a placeholder for comparison metrics for Aardvark.
>
> — [github.com/PacificBiosciences/aardvark/blob/728f99b1456ef1babfdcd7f…](https://github.com/PacificBiosciences/aardvark/blob/728f99b1456ef1babfdcd7f66ca59fa3729cf9a6/docs/performance.md)

> The following figures show the distributions of CPU time, wall-clock time (16 threads), and peak memory consumption for `aardvark compare` on a collection of query datasets against GIAB v4.2.1.
>
> — [github.com/PacificBiosciences/aardvark/blob/728f99b1456ef1babfdcd7f…](https://github.com/PacificBiosciences/aardvark/blob/728f99b1456ef1babfdcd7f66ca59fa3729cf9a6/docs/performance.md)

</details>
