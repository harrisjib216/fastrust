# ITSxRust (ITS region extraction for long-read fungal amplicons)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust ITS extractor for long-read amplicons: 4.6x faster than ITSx with more reads recovered, using the same HMMER profiles.

| | |
|---|---|
| **Beats** | ITSx (Perl over HMMER), the standard ITS extractor; ITSxpress v2 |
| **Claimed result** | 54,659 ONT ITS reads: 4.6× faster than ITSx, extracting the full ITS from 75.3% of reads vs 69.9% (ITSx) and 41.4% (ITSxpress v2) |
| **Workload** | Extracting full ITS (and ITS1/5.8S/ITS2) from an Oxford Nanopore fungal ITS amplicon dataset with the ITSx fungal HMMs. |
| **Metric** | wall time |
| **Measured** | 2026 |
| **Last commit** | 2026-08-26 |
| **Platforms** | Linux, macOS (Bioconda; needs HMMER) |
| **Install** | conda install -c bioconda -c conda-forge itsxrust |
| **Links** | [repository](https://github.com/ayobi/ITSxRust) · [documentation](https://doi.org/10.64898/2026.02.25.707950) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1222097%20AND%20SRC:PPR&format=json&resultType=core) |

## Verdict

On 54,659 Oxford Nanopore ITS reads, ITSxRust ran 4.6x faster than ITSx and extracted the full ITS from more reads (75.3% vs 69.9%; ITSxpress v2 41.4%). The repository's harness gives ITSx (--cpu) and ITSxRust (--hmmer-cpu) the same thread count, and both use HMMER with the same fungal profiles, so the gain comes from coordinating the searches, optional dereplication and native I/O rather than a faster aligner. Abstract-only figures; no machine stated.

**Why tier C:** First-party preprint abstract; the benchmark script is public but the abstract states no machine or thread count.

## Use it when

- ONT or HiFi fungal ITS metabarcoding at scale
- nf-core/ampliseq runs where ITSx is the bottleneck

## Skip it when

- Short-read ITS data already well served by ITSxpress

## How it is fast

Batches reads into nhmmer searches against the conserved flanks with optional dereplication and Rust-native parsing and chaining, rather than ITSx's Perl orchestration.

## Problems with the evidence

- Abstract-only figures
- Still calls HMMER, so speed is bounded by it

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> On an Oxford Nanopore ITS dataset (54,659 reads), ITSxRust extracted the full ITS region from 75.3% of reads, exceeding both ITSx (69.9%) and ITSxpress v2 (41.4%), while running 4.6× faster than ITSx.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1222097…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1222097%20AND%20SRC:PPR&format=json&resultType=core)

> ITSxRust coordinates HMMER searches with efficient Rust-native I/O and sequence processing, optionally reduces redundant searches via dereplication
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1222097…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1222097%20AND%20SRC:PPR&format=json&resultType=core)

> --cpu "$THREADS"
>
> — [github.com/ayobi/ITSxRust/blob/94f42b567e80887297c0b5c238065d2eae2b…](https://github.com/ayobi/ITSxRust/blob/94f42b567e80887297c0b5c238065d2eae2b5e8a/bench/run_benchmark.sh)

> --hmmer-cpu "$THREADS"
>
> — [github.com/ayobi/ITSxRust/blob/94f42b567e80887297c0b5c238065d2eae2b…](https://github.com/ayobi/ITSxRust/blob/94f42b567e80887297c0b5c238065d2eae2b5e8a/bench/run_benchmark.sh)

> ITSxRust uses the same fungal HMM profiles as [ITSx](https://microbiology.se/software/itsx/).
>
> — [github.com/ayobi/ITSxRust/blob/94f42b567e80887297c0b5c238065d2eae2b…](https://github.com/ayobi/ITSxRust/blob/94f42b567e80887297c0b5c238065d2eae2b5e8a/README.md)

</details>
