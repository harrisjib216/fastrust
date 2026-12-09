# FastDedup (FASTX PCR-duplicate removal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust FASTQ deduplicator that hashes each read (pair) to a 64- or 128-bit xxh3 fingerprint: over 10x faster than fastp on paired-end reads.

| | |
|---|---|
| **Beats** | fastp's duplicate removal and other FASTQ deduplicators (clumpify, prinseq++) |
| **Claimed result** | Paired-end synthetic human WGS, up to 300 million reads: more than 10 times faster than fastp; fastest on uncompressed single-end data (a million reads in a second) |
| **Workload** | Exact PCR-duplicate removal on synthetic human WGS FASTQ, single- and paired-end, up to 300 million reads. |
| **Metric** | wall time |
| **Measured** | 2026 |
| **Last commit** | 2026-04-29 |
| **Platforms** | Linux, macOS (binaries, Bioconda as fdedup, crates.io) |
| **Install** | cargo install fastdedup (or pixi add bioconda::fdedup) |
| **Links** | [repository](https://github.com/RaphaelRibes/FastDedup) · [documentation](https://doi.org/10.64898/2026.04.29.721745) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1212196%20AND%20SRC:PPR&format=json&resultType=core) |

## Verdict

The preprint abstract reports FastDedup more than 10 times faster than fastp on paired-end synthetic human WGS of up to 300 million reads, and fastest of seven tools on uncompressed single-end data; by omission it did not lead on compressed single-end input. The README's chart has no figures, and neither source gives thread counts, although the README lists multithreading as future work, so FastDedup ran single-threaded. Plausible for an exact-duplicate hash filter; only the abstract's numbers can be checked.

**Why tier C:** First-party preprint abstract; no machine, versions or thread settings in it, and the README chart has no figures.

## Use it when

- Removing exact PCR duplicates from large paired-end FASTQ before alignment
- Memory is tight and you want incremental, resumable deduplication

## Skip it when

- Compressed single-end input, where it was not reported as fastest
- You need fastp's other QC steps in the same pass

## How it is fast

Zero-allocation needletail parsing and a compact xxh3 fingerprint per read or pair in an fxhash set, so the run is bound by disk I/O rather than sequence storage.

## Problems with the evidence

- Abstract-only figures
- Hash fingerprints can collide; it switches to 128-bit when the estimated risk exceeds a threshold

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked against six competing tools on synthetic human WGS datasets up to 300 million reads,  FastDedup consistently leads on paired-end data, running more than 10 times faster than  fastp .
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1212196…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1212196%20AND%20SRC:PPR&format=json&resultType=core)

> It also outperforms all tools on uncompressed single-end data, deduplicating a million reads in a second.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1212196…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1212196%20AND%20SRC:PPR&format=json&resultType=core)

> - [ ] Add **Multithreading** to parallelize sequence hashing and processing.
>
> — [github.com/RaphaelRibes/FastDedup/blob/c17b49cb5a9cb0f8ff1e81055467…](https://github.com/RaphaelRibes/FastDedup/blob/c17b49cb5a9cb0f8ff1e81055467dbda4351bddc/README.md)

> If the probability is higher than the specified threshold, FDedup will automatically switch to 128-bit hashing to nullify the risk of collisions.
>
> — [github.com/RaphaelRibes/FastDedup/blob/c17b49cb5a9cb0f8ff1e81055467…](https://github.com/RaphaelRibes/FastDedup/blob/c17b49cb5a9cb0f8ff1e81055467dbda4351bddc/README.md)

</details>
