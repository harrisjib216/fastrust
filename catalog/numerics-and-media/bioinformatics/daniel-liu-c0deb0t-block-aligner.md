# block-aligner (adaptive SIMD sequence alignment)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Adaptive block-based SIMD aligner for sequences and PSSMs; about 9-12x faster than Parasail on proteins in its paper, at the cost of occasional suboptimal scores.

| | |
|---|---|
| **Beats** | Parasail's striped SIMD (Farrar) global alignment in C for proteins; Edlib, ksw2 and WFA (WFA2-lib) for DNA reads |
| **Claimed result** | Protein global alignment (Uniclust30), block size 32–256, score only: around 9–12 times faster than Parasail. Oxford Nanopore DNA reads: two times faster than Edlib on short sequences and around six times faster than WFA, at less than 3% error rate. Abstract: over 5–10 times faster than some previous methods. WFA is much faster than Block Aligner on accurate Illumina reads. |
| **Workload** | Global alignment of Uniclust30 protein pairs at varying identity and length, protein domains against SCOP-derived PSSMs, and Illumina and Oxford Nanopore read pairs (1 kbp to 50 kbp) against their references; run time for the whole dataset, single-threaded. |
| **Metric** | time |
| **Hardware** | 2019 MacBook Pro, 2.3 GHz Intel Core i9, 16 GB RAM; 256-bit AVX2 |
| **OS** | macOS |
| **Toolchain** | Rust nightly (rust-toolchain file); version and flags not stated |
| **Measured** | 2023-08-03 |
| **Last commit** | 2024-06-22 |
| **Platforms** | x86 SSE2/AVX2, ARM Neon and WebAssembly SIMD; C bindings available |
| **Install** | cargo add block-aligner |
| **Links** | [repository](https://github.com/Daniel-Liu-c0deb0t/block-aligner) · [documentation](https://docs.rs/block-aligner) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML) |

## Verdict

The peer-reviewed paper reports about 9-12x faster than Parasail for score-only protein alignment and, on Nanopore reads, about 2x faster than Edlib and 6x faster than WFA, with an error rate under 3%. The claim is stated with its cost: results are heuristic, not guaranteed optimal, and WFA is much faster on accurate Illumina reads.

**Why tier C:** First-party, peer-reviewed (Bioinformatics 2023). Benchmark scripts are in the repository and the machine and SIMD width are stated, but the speed comparisons are in figures with only approximate ratios in the text, and no rustc version is given beyond a nightly toolchain.

## Use it when

- You align many protein sequences or sequence-to-profile (PSSM) pairs and can accept rare suboptimal scores
- You align long, noisy reads (Nanopore) with large gaps, where WFA slows down
- You need one SIMD aligner across x86, ARM and WebAssembly

## Skip it when

- You need provably optimal scores: use a full DP aligner such as Parasail
- Your reads are accurate short reads (Illumina): the paper shows WFA much faster
- You want a maintained dependency: there have been no commits since mid-2024

## How it is fast

Rather than filling the full dynamic-programming matrix (Parasail) or a fixed band, it computes a small square block that shifts right or down toward the best scores at its edges and grows or shrinks its size by heuristics, so far fewer cells are computed. Inside the block, cells are filled with 16-bit SIMD lanes and a prefix scan, and scoring-matrix lookups use vector shuffles.

## What it costs

- Some alignments are suboptimal; accuracy depends on choosing the block size range
- Scores are 16-bit, so very long alignments can saturate and need a smaller block size
- Tests and benchmarks need nightly Rust (the library builds on stable)

## Problems with the evidence

- Heuristic: error rates reach 2.8% of Nanopore read pairs under 50 kbp in the paper's Table 1, and higher with small fixed block sizes
- The Parasail comparison is score-only; Parasail computed no traceback, and its 8-bit lanes fall back to 16-bit on overflow
- One laptop, single-threaded, first-party; no independent benchmark found
- Evidence is cited from the Europe PMC full-text XML because the journal and PMC HTML pages block automated fetches

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Block Aligner with a block size of 32–256 is around 9–12 times faster for score only.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> Global alignment of proteins from the Uniclust30 dataset with Block Aligner.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> Our algorithm reaches over 5–10 times faster than some previous methods while incurring an error rate of less than 3% on protein and long read datasets, despite large gaps and low sequence identities.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> resulted in less than 3% error rate overall, while running two times faster than Edlib for short sequences and around six times faster than WFA on erroneous Oxford Nanopore reads.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> (with block sizes being at least 32)
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> As expected, for accurate Illumina short reads, WFA is much faster than Block Aligner.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> All of our benchmarks are conducted on a 2019 MacBook Pro with 2.3 GHz Intel Core i9 CPUs and 16 GB of RAM.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> Our benchmarks use 256-bit AVX2 vector registers.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> This implementation will attempt to align with 8-bit SIMD lanes for speed, and only fall back to 16-bit lanes if an overflow is detected.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> Parasail is used to only compute the score.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> Tracebacks are computed for all algorithms except Parasail.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10457662/fullTextXML)

> By trading off some accuracy for speed, block aligner is able to efficiently handle a variety of scoring matrices and adapt to sequences of varying sequence identities.
>
> — [github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b57…](https://github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b578fe63971f210e1dc958791/README.md)

> Both block growing and shrinking are based on heuristics.
>
> — [github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b57…](https://github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b578fe63971f210e1dc958791/README.md)

> Currently, SSE2 (128-bit vectors), AVX2 (256-bit vectors), Neon (128-bit vectors), and WASM SIMD (128-bit vectors) are supported.
>
> — [github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b57…](https://github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b578fe63971f210e1dc958791/README.md)

> The nightly channel is needed for running tests and benchmarks.
>
> — [github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b57…](https://github.com/Daniel-Liu-c0deb0t/block-aligner/blob/4fcf630cf775de5b578fe63971f210e1dc958791/README.md)

</details>
