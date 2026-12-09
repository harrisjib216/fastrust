# Kun-peng (block-partitioned metagenomic read classification, Kraken2-compatible)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Kraken2-compatible Rust classifier: 4.73x faster than Kraken2 in full-memory mode, or Kraken2's speed in about a tenth of the memory, on the same 10-thread node.

| | |
|---|---|
| **Beats** | Kraken2 2.1.3 (C++), the standard k-mer metagenomic classifier, on the same RefSeq-built database, node and 10 threads; KrakenUniq, Centrifuger, Sylph, MetaPhlAn4 and mOTUs also timed |
| **Claimed result** | CAMI II, hot start, 10 threads: Kun-peng-F 4.73-fold faster than Kraken2 (1.5 vs 7.1 min) at similar memory; Kun-peng-M 17% faster with 9.1 GB vs 103.2 GB peak memory; up to 46-fold faster than Sylph |
| **Workload** | Classifying 15 CAMI II benchmark samples against a RefSeq complete-genome database (archaea, bacteria, fungi, protozoa, viruses), with the index loaded once per job (hot start) or per sample (cold start). |
| **Metric** | time (mean runtime per sample) and peak memory |
| **Hardware** | AMD EPYC 7742 (2 x 64 cores), 512 GB RAM; 10 threads per tool |
| **Toolchain** | Kraken2 2.1.3, KrakenUniq 1.0.4, Centrifuger 1.0.12, Sylph 0.6.1, Bracken 2.9 |
| **Measured** | 2025 |
| **Last commit** | 2026-09-05 |
| **Platforms** | Linux, macOS, Windows (release binaries, Homebrew, cargo) |
| **Install** | brew install eric9n/tap/kun_peng (or a release binary) |
| **Links** | [repository](https://github.com/eric9n/Kun-peng) · [documentation](https://doi.org/10.1093/bib/bbag119) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML) |

## Verdict

In Briefings in Bioinformatics, all classifiers ran on the same AMD EPYC 7742 node with 10 threads and a common RefSeq database. With the index loaded once per job, Kun-peng's Full-Speed Mode was 4.73-fold faster than Kraken2 (1.5 vs 7.1 min per sample) at a similar memory footprint, and its Memory-Efficient Mode was 17% faster while using about 11-fold less peak memory (9.1 GB vs 103.2 GB). The classifications are not identical: Kun-peng keeps only unique minimizers and reports fewer false positives than Kraken2. The 4.73x applies to the full-memory mode; the low-memory default is roughly Kraken2's speed.

**Why tier A:** First-party, but the hardware, thread count, versions of every compared tool, the shared database and the parameters (confidence 0.3) are stated, and the code is public.

## Use it when

- Kraken2-style classification against very large RefSeq/GenBank databases that do not fit in RAM
- You want Kraken2 database and Bracken compatibility with fewer false positives

## Skip it when

- You need classifications identical to Kraken2's, since Kun-peng's unique-minimizer rule changes calls

## How it is fast

Splits the hash-table database into blocks that are loaded on demand and processes reads in parallel per block; the full-speed mode keeps all blocks in memory, while the memory-efficient mode streams 4 GB blocks.

## What it costs

- Two modes trade memory for speed

## Problems with the evidence

- First-party benchmark on 15 of the 42 CAMI II samples
- The 4.73x is the full-memory mode; the low-memory mode is only 17% faster than Kraken2

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Kun-peng substantially reduces the memory usage of database-building and querying by up to 24-fold, and accelerates sample classification by up to 4.73-fold compared with Kraken2.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> ). Kun-peng-F (Full-Speed Mode) was 4.73-fold faster than Kraken2 (1.5 vs. 7.1 min) with a similar memory footprint (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> ). Under hot-start conditions (index loaded once per job), Kun-peng-M (Memory-Efficient Mode) was 17% faster than Kraken2 while using ~11-fold lower peak memory (9.1 GB vs. 103.2 GB) (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> All classification benchmarks were run on the same CPU node (AMD EPYC 7742; 512 GB RAM) using 10 threads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> Raw reads were quality-filtered and trimmed using fastp (v0.21.0) and subsequently split into paired-end files. We benchmarked Kraken2 (v2.1.3), KrakenUniq (v1.0.4), Centrifuger (v1.0.12), Sylph (v0.6.1), MetaPhlAn4 (v4.2.2), and mOTUs (v2.6.0;
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> All tools were executed with default parameters, except that Kraken2 and Kun-peng applied a confidence threshold of 0.3.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> ). Unlike Kraken2, Kun-peng retains only unique minimizers to reduce over-counting and false positives, significantly enhancing classification accuracy.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

> Compared with Sylph, Kun-peng achieved up to a 46-fold speedup while requiring 21-fold less memory.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12991049/fullTextXML)

</details>
