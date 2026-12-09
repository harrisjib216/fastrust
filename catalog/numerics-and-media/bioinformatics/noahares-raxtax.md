# raxtax (k-mer-based taxonomic classifier for DNA barcodes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0-or-later` · 🟢 active

> Rust barcode classifier, 2.7x faster than 48-thread SINTAX on BOLD COX1 at equal accuracy, but slower than SINTAX on Greengenes and heavier on memory.

| | |
|---|---|
| **Beats** | SINTAX in vsearch 2.28.1 (C++), the common fast barcode classifier, run with the same 48 threads on the same node; RDP 2.14 (two threads only), IDTAXA (DECIPHER 3.2.0) and BayesANT 1.0 also timed |
| **Claimed result** | Same 48 threads, BOLD COX1: 2.7 times faster than SINTAX per cross-validation fold, 5.62 times faster on the BOLD snapshot; speedup over SINTAX rises from 1.3 to 2.9 between 100 000 and 1 000 000 total sequences. Abstract: 2.7–100 times faster than competing tools on the largest database (the high end is against two-thread RDP) |
| **Workload** | Taxonomic assignment of barcode sequences in 10-fold cross-validation on UNITE ITS, Greengenes 16S and BOLD COX1 references, plus classifying the sequences added between two BOLD snapshots taken 11 months apart; 48 h limit. |
| **Metric** | time (wall time per cross-validation fold) and peak memory |
| **Hardware** | 2x Intel Xeon Platinum 8260 @ 2.40 GHz (48 physical cores); 48 threads per tool, RDP 2 threads |
| **Toolchain** | raxtax 1.2.2, vsearch 2.28.1 (SINTAX), RDP 2.14, DECIPHER 3.2.0 (IDTAXA), BayesANT 1.0 |
| **Measured** | 2025 |
| **Last commit** | 2026-05-12 |
| **Platforms** | Linux, macOS (Bioconda, cargo, Galaxy toolshed) |
| **Install** | conda install bioconda::raxtax (or cargo install raxtax) |
| **Links** | [repository](https://github.com/noahares/raxtax) · [documentation](https://github.com/noahares/raxtax) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML) |

## Verdict

In Bioinformatics, raxtax 1.2.2 and SINTAX both ran with 48 threads on a dual Xeon Platinum 8260 and were equally accurate. On the large BOLD COX1 database raxtax was 2.7x faster per cross-validation fold (13 vs 35 min in Table 2) and 5.62x faster on the BOLD snapshot test. Its advantage grows with dataset size, from 1.3x to 2.9x as total sequences go from 100,000 to 1,000,000. The abstract's '2.7–100 times' stretches the claim: the high end is against RDP, which can use only two threads, and IDTAXA, which hit the 48 h limit. Table 2 also shows SINTAX faster on the Greengenes 16S set (94 s vs 237 s), and SINTAX used about 2.6x less memory on BOLD (3.78 vs 9.93 GiB). The speedup is real on large COX1 references, but it is not a general one.

**Why tier A:** First-party, but tool versions, hardware, thread counts and the cross-validation protocol are stated, and the paper scripts are in a public repository.

## Use it when

- Classifying many queries against large barcode references such as BOLD COX1
- You want calibrated uncertainty scores alongside the assignment

## Skip it when

- Smaller 16S references like Greengenes, where SINTAX was faster
- Memory is tight: SINTAX needs less and scales better in memory

## How it is fast

It matches a random subset of each query's k-mers against a k-mer-to-sequence index, caches best-match probabilities per lineage, parallelizes with rayon, and can save the parsed reference database as a bincode file for reuse.

## What it costs

- About 2.6x the memory of SINTAX on BOLD (derived from page data)

## Problems with the evidence

- First-party benchmark
- The 100x end of the headline is against RDP limited to two threads and IDTAXA timing out

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> on three widely-used empirical reference databases and show that it is 2.7–100 times faster than competing state-of-the-art tools on the largest database while being equally accurate.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> is 2.7 times faster than SINTAX for the comparatively large BOLD database and exhibits growing speedups as we simultaneously increase the number of query
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> is 5.62 times faster than SINTAX.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> Going from 100 000 to 1 000 000 total sequences the speedup over SINTAX increases from 1.3 to 2.9.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> The experiments were conducted on a 2-socket machine with 2x Intel(R) Xeon Platinum 8260 CPUs @ 2.40 GHz with 48 physical cores (96 threads) in total. Each tool was executed with 48 threads (except RDP, which can only use two threads) to avoid hyper-threading, unless stated otherwise.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> (v1.2.2) against four other taxonomic assignment tools: SINTAX (vsearch v2.28.1), RDP (v2.14–0), IDTAXA (DECIPHER v3.2.0), and BayesANT (v1.0).
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> SINTAX exhibits lower memory requirements and better scaling when we increase the total number of sequences.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> We argue that the increased memory requirements compared to SINTAX are an acceptable tradeoff for the reduced run-times.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12677947/fullTextXML)

> `raxtax` is a fast and efficient k-mer-based non-Bayesian taxonomic classifier for barcoding DNA sequences.
>
> — [github.com/noahares/raxtax/blob/ebd4298da6dc356b9225a90f50e4f49bee7…](https://github.com/noahares/raxtax/blob/ebd4298da6dc356b9225a90f50e4f49bee756578/README.md)

</details>
