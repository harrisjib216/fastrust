# hmmibd-rs (parallel identity-by-descent detection, Rust port of hmmIBD)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of hmmIBD with the same HMM: about 40% faster per thread, and ~100x on 128 threads because hmmIBD itself is single-threaded.

| | |
|---|---|
| **Beats** | hmmIBD (C, single-threaded), the standard IBD caller for Plasmodium genomic surveillance |
| **Claimed result** | 128 threads vs single-threaded hmmIBD: 1.3 h vs an estimated 5.2 days (approximately 100 ×); both on one thread: run times about 40% shorter |
| **Workload** | Pairwise IBD inference over 220 million pairs of simulated P. falciparum-like chromosomes (n up to 30,000), plus MalariaGEN Pf7. |
| **Metric** | time (wall clock) |
| **Hardware** | AMD EPYC 9654, 128 threads |
| **Measured** | 2026 |
| **Last commit** | 2026-10-14 |
| **Platforms** | Linux and macOS (build from source, Docker) |
| **Install** | cargo build --release (from a clone) |
| **Links** | [repository](https://github.com/bguo068/hmmibd-rs) · [documentation](https://doi.org/10.1186/s12936-026-05814-2) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML) |

## Verdict

In Malaria Journal, hmmibd-rs keeps hmmIBD's HMM and finished a 220-million-pair simulated data set in 1.3 h on 128 threads of an AMD EPYC 9654, against an estimated 5.2 days for single-threaded hmmIBD, which the abstract calls approximately 100x. That headline compares 128 threads with one. With both forced to a single thread, hmmibd-rs was only about 40% faster, from a more compact genotype matrix and less disk I/O; the rest is parallelism the C tool lacks. The 5.2 days is itself an estimate, not a completed run.

**Why tier C:** First-party; CPU model, thread counts and data sizes are stated, but the baseline time is extrapolated and the single-thread comparison is only in a figure.

## Use it when

- IBD detection over thousands of Plasmodium genomes on a many-core server
- You want recombination-map-aware IBD calling or direct BCF input

## Skip it when

- Single-core runs, where the gain over hmmIBD is only about 40%

## How it is fast

The same per-pair HMM, but genome pairs (or groups of pairs) are spread across a rayon thread pool, the genotype matrix is stored compactly in memory, and BCF input and output filtering happen in-process instead of through intermediate files.

## Problems with the evidence

- The ~100x compares 128 threads with one
- The hmmIBD time for the large data set is an estimate

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Our new implementation significantly reduces IBD detection computation time nearly linearly with the increased number of CPU threads used; using 128 threads shortens IBD detection time from 5.2 days to 1.3 h for 220 million pairs of simulated
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML)

> -like chromosomes, increasing computational speed by approximately 100 × over the single-threaded
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML)

> are forced to use a single thread, run times with
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML)

> were about 40% shorter than those of
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML)

> Our new implementation completed the IBD detection from the simulated data set in 1.3 h using 128 threads with the AMD EPYC 9654 CPU model, whereas the single-threaded
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML)

> took an estimated 5.2 days to complete IBD detection (Fig.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC12922355/fullTextXML)

> While retaining the same HMM model and related mathematical calculations as the original C version, `hmmibd-rs` integrates the recombination rate map and enables parallelization.
>
> — [github.com/bguo068/hmmibd-rs/blob/ac72000b01f5a2f1dd28733fe2412fc7e…](https://github.com/bguo068/hmmibd-rs/blob/ac72000b01f5a2f1dd28733fe2412fc7eee34c1a/README.md)

</details>
