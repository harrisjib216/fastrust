# Sepia (taxonomic read classifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `GPL-3.0` · 🟡 stale

> Rust Kraken 2-style read classifier; its JOSS paper reports Kraken 2 15-30% faster on Illumina reads and equal on Nanopore, so no speed gain over the default.

| | |
|---|---|
| **Beats** | Kraken 2 (C++), whose compact hash table Sepia reimplements |
| **Claimed result** | None: Kraken 2 was between 30% and 15% faster on Illumina short-read datasets (HiSeq 125bp and MiSeq 300bp paired-end) and similar on an Oxford Nanopore dataset |
| **Workload** | Taxonomic classification of simulated and real read sets against the same type of compact hash table index: Illumina HiSeq 125 bp and MiSeq 300 bp paired-end, and an Oxford Nanopore run (SRR15372305). |
| **Metric** | time |
| **Measured** | 2021-12 |
| **Last commit** | 2025-12-12 |
| **Platforms** | Linux, macOS (build from source) |
| **Install** | cargo build --release in a clone of the repository |
| **Links** | [repository](https://github.com/hcdenbakker/sepia) · [benchmark](https://github.com/openjournals/joss-papers/blob/f939728bd6c6bb71a1c6a80c2fc06b4e357f5832/joss.03839/10.21105.joss.03839.jats) |

## Verdict

Sepia is a Rust reimplementation of the Kraken 2 classification algorithm. Its own JOSS paper reports Kraken 2 as between 30% and 15% faster on Illumina HiSeq and MiSeq paired-end data, and similar speed on an Oxford Nanopore dataset, with no significant difference in sensitivity or specificity. So it is not faster than the default. Its advantages are features: a batch mode that loads a large index once for many samples, a perfect-hash index option and k-mer ratio output.

**Why tier C:** First-party statement in the published JOSS paper, with no timing table, hardware or versions; the direction (Kraken 2 faster) is against the authors' own tool.

## Use it when

- You classify many samples in one run against a very large index, where loading the index once matters more than per-read speed
- You need mixed taxonomies (e.g. GTDB plus NCBI viral) or average k-mer ratios per taxon

## Skip it when

- Single-sample Illumina classification, where Kraken 2 was 15-30% faster

## How it is fast

Same compact hash table and minimizer scheme as Kraken 2 (murmurHash3, 70% load factor) with LCA inference on taxa encoded as ordered u32 values; the batch mode saves time by loading a large index into RAM only once for many samples.

## What it costs

- Smaller community than Kraken 2; index format is not Kraken 2 compatible

## Problems with the evidence

- Statement only; no published timings, hardware or versions
- 2021 paper

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> we found Sepia to be very similar in performance to Kraken 2; We found not significant differences in sensitivity and specificity of read classifications, however, we found Kraken 2 to be between 30% and 15% faster for Illumina short read datasets (HiSeq 125bp paired-end and MiSeq 300bp paired-end, respectively), however Sepia and Kraken 2 classified reads at a similar speed for an Oxford Nanopore…
>
> — [github.com/openjournals/joss-papers/blob/f939728bd6c6bb71a1c6a80c2f…](https://github.com/openjournals/joss-papers/blob/f939728bd6c6bb71a1c6a80c2fc06b4e357f5832/joss.03839/10.21105.joss.03839.jats)

> the time needed to load a large index into RAM (e.g., 47,894 accessions for reference sequences of GTDB rs202 requires a minimum of 98 Gb of RAM) can take longer than the actual classification process.
>
> — [github.com/openjournals/joss-papers/blob/f939728bd6c6bb71a1c6a80c2f…](https://github.com/openjournals/joss-papers/blob/f939728bd6c6bb71a1c6a80c2fc06b4e357f5832/joss.03839/10.21105.joss.03839.jats)

</details>
