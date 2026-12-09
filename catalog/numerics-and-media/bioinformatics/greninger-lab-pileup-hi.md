# pileup-hi (multithreaded samtools-compatible pileup)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (links htslib)` · `GPL-3.0` · 🟢 active

> Multithreaded Rust pileup with byte-identical samtools mpileup output: 1.8-2.1x faster than parallelized samtools at equal threads; the 13x headline is 12 threads against one.

| | |
|---|---|
| **Beats** | samtools mpileup (single-threaded, and a parallelized per-region samtools script); sambamba mpileup and perbase base-depth also timed |
| **Claimed result** | Up to 12.6 × vs samtools mpileup (12 threads vs one thread); 1.8–2.1× vs parallelized samtools mpileup at equivalent thread counts; up to 3.2 × vs sambamba mpileup and up to 7.4 × vs perbase base-depth, both using 12 threads; never exceeded 5 GB of memory |
| **Workload** | Generating mpileup output from BAMs across five datasets (bacterial WGS, a Rocoto pepper genome, human WGS from Ultima and others), output discarded to avoid disk bottlenecks, in triplicate. |
| **Metric** | time (wall time) and peak memory |
| **Measured** | 2026 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Linux and macOS (cargo; needs htslib 1.2.2+) |
| **Install** | cargo install pileup-hi |
| **Links** | [repository](https://github.com/greninger-lab/pileup-hi) · [documentation](https://doi.org/10.1093/bioinformatics/btag721) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML) |

## Verdict

The Bioinformatics paper's headline 'up to 13× faster than samtools mpileup' (12.6x in the results) compares pileup-hi on 12 threads with samtools on one thread. Against the parallelized samtools mpileup script at equal thread counts, pileup-hi reduced runtime by only 1.8-2.1x, though it does so with output hash-identical to samtools across all datasets and passes samtools' regression tests. At equal 12-thread counts it was also up to 3.2x faster than sambamba mpileup and up to 7.4x faster than perbase base-depth, which writes a different output format. Output was discarded during timing, so disk write cost is excluded.

**Why tier C:** First-party; triplicate runs, output hashes and samtools regression tests, with versions in the supplement, but no hardware in the text and the 13x headline mixes thread counts.

## Use it when

- Large eukaryotic references or deep alignments where single-threaded samtools mpileup is the bottleneck
- You need exactly samtools-identical mpileup output, or the compact histo format

## Skip it when

- You already split samtools mpileup by region across cores: the remaining gain is about 2x
- Unindexed alignments (multithreaded mode needs an index)

## How it is fast

Splits the reference into chunks processed by independent threads (rewinding to catch mates for overlap correction), each writing a temporary file that is merged at the end, instead of samtools' single read-process-write thread.

## What it costs

- samtools mpileup uses less memory; pileup-hi up to 1.73 GB more

## Problems with the evidence

- The 13x headline compares 12 threads with one
- Output discarded during timing, so write costs are not measured
- No hardware stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> is up to 13× faster than samtools mpileup, 3.2× faster than sambamba mpileup, and up to 8× faster than
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

> by up to 12.6 × (Rocoto pepper, 12 threads vs one thread), and faster than
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

> (run with the same thread count) by up to 7.4 × (Rocoto pepper, both using 12 threads).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

> by up to 3.2 × (Human WGS—Ultima, both using 12 threads). Compared to the parallelized
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

> still reduced runtime by 1.8–2.1×.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

> outputting the standard mpileup format. To ensure that throughput comparisons were not arbitrarily bottlenecked by disk speed, output of benchmarked tools was discarded for performance testing.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

> ). The resulting hashes were identical across all datasets, including instances where
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

> never exceeded 5 GB of memory usage across all thread counts and input files tested (mean = 1.04 GB), while
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13656176/fullTextXML)

</details>
