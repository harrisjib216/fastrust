# prseq (FASTA/FASTQ reading for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust-backed FASTA/FASTQ reader for Python that parses about 2x (FASTA) to 4x (FASTQ) faster than Biopython and near C speed.

| | |
|---|---|
| **Beats** | Biopython SeqIO and a pure-Python parser |
| **Claimed result** | FASTA: prseq 8.090 s vs BioPython 15.920 s and pure Python 16.744 s; FASTQ: 15.822 s vs BioPython 62.411 s; about 2.0x and 3.9x faster than Biopython (derived from page data) |
| **Workload** | Parsing 1,000,000 synthetic sequences (100-20,000 bases) from a ~9.8 GB FASTA and a ~19.5 GB FASTQ in Python |
| **Metric** | Elapsed time and throughput (MB/s) |
| **Hardware** | Apple M2 Max, 96 GB RAM |
| **OS** | macOS |
| **Last commit** | 2026-10-22 |
| **Platforms** | Python wheels (PyPI) and a Rust crate |
| **Install** | pip install prseq |
| **Links** | [repository](https://github.com/VirologyCharite/prseq) · [documentation](https://docs.rs/prseq) · [benchmark](https://github.com/VirologyCharite/prseq/blob/e89a866bad24818a8f106f3e5da52ee3537b0040/README.md) |

## Verdict

On ~9.8 GB of FASTA and ~19.5 GB of FASTQ the table gives prseq 8.090 s vs Biopython 15.920 s and 15.822 s vs 62.411 s, about 2x and 3.9x, and within 3% of a plain C parser. Single runs on one machine, and the inputs are synthetic.

**Why tier C:** First-party table with the machine named and the C and Python comparators in the repo; no versions or repeat counts.

## Use it when

- Python pipelines that iterate over large FASTA/FASTQ files

## Skip it when

- You need Biopython SeqRecord objects and annotations

## How it is fast

Records are parsed by a buffered Rust reader and handed to Python through PyO3, instead of Biopython's per-line Python parsing.

## What it costs

- Returns plain id/sequence/quality records rather than Biopython objects

## Problems with the evidence

- Single synthetic dataset, one machine, no repeat counts
- No Biopython version stated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> - Test machine: Apple M2 Max with 96 GB RAM
>
> — [github.com/VirologyCharite/prseq/blob/e89a866bad24818a8f106f3e5da52…](https://github.com/VirologyCharite/prseq/blob/e89a866bad24818a8f106f3e5da52ee3537b0040/README.md)

> | Rust/Python (prseq) |       8.090 |          1,207.79 |         1.021 | | C/Python            |       8.650 |          1,129.61 |         1.091 | | BioPython           |      15.920 |            613.74 |         2.009 | | Pure Python         |      16.744 |            583.54 |         2.113 |
>
> — [github.com/VirologyCharite/prseq/blob/e89a866bad24818a8f106f3e5da52…](https://github.com/VirologyCharite/prseq/blob/e89a866bad24818a8f106f3e5da52ee3537b0040/README.md)

> | Rust/Python (prseq) |      15.822 |          1,230.31 |         1.027 | | C/Python            |      16.880 |          1,153.18 |         1.096 | | BioPython           |      62.411 |            311.89 |         4.051 |
>
> — [github.com/VirologyCharite/prseq/blob/e89a866bad24818a8f106f3e5da52…](https://github.com/VirologyCharite/prseq/blob/e89a866bad24818a8f106f3e5da52ee3537b0040/README.md)

</details>
