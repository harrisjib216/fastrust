# synpact (PacBio HiFi read mapper on locally-consistent syncmer blocks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · 🟢 active

> Memory-light Rust HiFi mapper: about 13x less memory than minimap2 on human and 10-13x faster on rye, but placement-only and not faster on every genome.

| | |
|---|---|
| **Beats** | minimap2 (C), the default long-read mapper |
| **Claimed result** | Simulated HiFi reads: about 10 to 13 times faster than minimap2 on rye, faster only on large or repetitive genomes; 5-13 times less peak memory (0.8GB vs. 10.7GB on human) |
| **Workload** | Mapping simulated and real PacBio HiFi reads to four reference genomes, including human and rye. |
| **Metric** | mapping time and peak memory |
| **Toolchain** | synpact 0.1.0 |
| **Measured** | 2026 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Linux, macOS (build from source) |
| **Install** | cargo build --release (from a clone) |
| **Links** | [repository](https://github.com/mahmudsami/synpact) · [documentation](https://doi.org/10.64898/2026.06.28.735066) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1271587%20AND%20SRC:PPR&format=json&resultType=core) |

## Verdict

The preprint's speed claim is narrow: synpact maps faster than minimap2 'on large or repetitive genomes', with about 10-13x on rye as the example, and matches or approaches minimap2's accuracy; on other genomes it is not claimed to be faster. It also does less work: it outputs one placement per read in PAF with no base-level alignment. Its clear win is memory (about 0.8 vs 10.7 GB on human). Figures are from the abstract of a first preprint of version 0.1.0.

**Why tier C:** First-party preprint abstract; no benchmark details or machine in the repository.

## Use it when

- Placing HiFi reads on very large or repetitive genomes under tight memory
- You only need read placements (chromosome, position, strand, MAPQ)

## Skip it when

- You need base-level alignments (CIGAR) for variant calling
- Small or typical genomes, where minimap2 is not claimed to be slower

## How it is fast

Indexes only the coarse levels of a locally-consistent-parsing hierarchy over syncmers, so the index holds several times fewer entries, and places reads by voting on block matches instead of chaining and extending.

## What it costs

- Accuracy matches or approaches, rather than exceeds, minimap2

## Problems with the evidence

- Abstract-only figures
- No base-level alignment in the output
- Unlicensed repository

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> For simulated PacBio HiFi data, synpact matches or approaches minimap2 accuracy with higher precision in most cases, while using roughly 5-13 times less peak memory (e.g., about 0.8GB vs. 10.7GB on human) and mapping faster on large or repetitive genomes (e.g., about 10 to 13 times faster than minimap2 on rye).
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1271587…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1271587%20AND%20SRC:PPR&format=json&resultType=core)

> The output is standard PAF: one placement (chromosome, position, strand, MAPQ) per read, no base-level alignment.
>
> — [github.com/mahmudsami/synpact/blob/6188dd9c07d49645db2a684ea5d7ee8d…](https://github.com/mahmudsami/synpact/blob/6188dd9c07d49645db2a684ea5d7ee8d07837cf1/README.md)

</details>
