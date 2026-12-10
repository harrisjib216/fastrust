# biobear (Rust-backed Python readers for bioinformatics formats, via Arrow)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python package)` · `MIT` · 🟡 stale

> Python package that reads FASTA/FASTQ/VCF/BAM/GFF into Arrow via Rust; counted FASTA records about 1.4x faster than BioPython for one file and 5.3x for five in parallel.

| | |
|---|---|
| **Beats** | BioPython's Bio.SeqIO.parse for FASTA |
| **Claimed result** | Counting records in 1M-record FASTA files: 1 file 4.605 s vs 6.654 s, 5 files 6.420 s vs 34.254 s (about 1.4x and 5.3x, derived from page data); committed hyperfine run: 1.86601730074 s vs 6.66350475094 s mean |
| **Workload** | Iterating over and counting the records of one, or five, FASTA files of 1 million UniRef records each |
| **Metric** | wall time (hyperfine mean ± sd) |
| **Hardware** | M1 MacBook Pro |
| **OS** | macOS |
| **Last commit** | 2025-01-19 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install biobear |
| **Links** | [repository](https://github.com/wheretrue/biobear) · [documentation](https://www.wheretrue.dev/docs/exon/biobear/) · [benchmark](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/README.md) |

## Verdict

The README's table has biobear reading one 1M-record FASTA in 4.605 s against BioPython's 6.654 s (about 1.4x) and five such files in 6.420 s against 34.254 s (about 5.3x, because biobear reads files in parallel). The committed hyperfine results.json shows a larger single-file gap (1.866 s vs 6.664 s mean). Either way the benchmark only counts records: biobear hands back Arrow batches while SeqIO.parse builds a SeqRecord object per record, and BioPython's lighter SimpleFastaParser was not tried. A real but narrow, favourable comparison, and the project has had no commits since January 2025.

**Why tier C:** First-party; scripts and hyperfine output are committed and the machine is named, but the input (a UniRef split on the author's disk) is not published and the README table and committed results disagree.

## Use it when

- You load whole sequence or variant files into polars or DuckDB for column-wise analysis
- You read many files at once, where parallel reading gave the 5x gap

## Skip it when

- You need per-record Python objects anyway (SeqRecord manipulation), where the single-file gap was only about 1.4x
- You need an actively maintained dependency: no commits since January 2025

## How it is fast

Parsing happens in Rust (the exon/noodles stack) and results cross into Python as Arrow record batches, so no Python object is built per record; several files are read in parallel.

## What it costs

- Pulls in an Arrow-based stack; results are tables, not SeqRecord objects

## Problems with the evidence

- Only record counting was benchmarked, which favours a columnar reader
- BioPython's faster SimpleFastaParser was not compared
- README numbers and the committed results.json differ (4.605 s vs 1.866 s for biobear)
- An independent but competing benchmark by the polars-bio developers (blog post dated 2026-07-05 and still marked draft, Apple M3 Max, median of 2 runs, biobear 0.23.7 against pysam 0.24, both single-threaded and eager) read 10.8M FASTQ reads in 11.07 s against 11.41 s, 19.3M BAM records in 20.05 s against 165.6 s and 86.8M VCF rows without INFO in 42.10 s against 108.3 s, so roughly 1.0x, 8.3x and 2.6x (derived from page data), while using 32 GB of RAM on the BAM file and failing on the VCF with INFO fields.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> here's quick benchmarks for reading one FASTA file with 1 million records and reading 5 FASTA files each with 1 million records for the local file system on an M1 MacBook Pro:
>
> — [github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd…](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/README.md)

> | BioBear   | 4.605 s ±  0.166 s | 6.420 s ±  0.113 s  | | BioPython | 6.654 s ±  0.003 s | 34.254 s ±  0.053 s |
>
> — [github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd…](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/README.md)

> The larger difference multiple files is due to biobear's ability to read multiple files in parallel.
>
> — [github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd…](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/README.md)

> for record in parse(handle, "fasta"):             total_records += 1
>
> — [github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd…](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/benchmarks/biopython-scan.py)

> for batch in FastaReader(DATA).to_arrow():     total_records += len(batch)
>
> — [github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd…](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/benchmarks/biobear-scan.py)

> "command": "biopython",       "mean": 6.66350475094,
>
> — [github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd…](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/benchmarks/results.json)

> "command": "biobear",       "mean": 1.86601730074,
>
> — [github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd…](https://github.com/wheretrue/biobear/blob/ba756fe55baadd9eb8137e1bb516b64bd4e36955/benchmarks/results.json)

> Methodology: median of 2 runs of the timed read section; peak RSS (process + children) via `psutil`; each benchmark in its own subprocess; hardware Apple M3 Max.
>
> — [raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333…](https://raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333babb7a96c3c01447142c1b2/docs/blog/posts/genomic-formats-benchmark-2026-07.md)

> | biobear 0.23.7 | eager | 11.07 s | 3.3 GB | | pysam 0.24 | eager | 11.41 s | 8.3 GB |
>
> — [raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333…](https://raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333babb7a96c3c01447142c1b2/docs/blog/posts/genomic-formats-benchmark-2026-07.md)

> | biobear 0.23.7 | eager | 20.05 s | 32.2 GB |
>
> — [raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333…](https://raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333babb7a96c3c01447142c1b2/docs/blog/posts/genomic-formats-benchmark-2026-07.md)

> | pysam 0.24 | eager | 165.6 s | 36.2 GB |
>
> — [raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333…](https://raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333babb7a96c3c01447142c1b2/docs/blog/posts/genomic-formats-benchmark-2026-07.md)

> | biobear 0.23.7 | eager | 42.10 s | 19.2 GB |
>
> — [raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333…](https://raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333babb7a96c3c01447142c1b2/docs/blog/posts/genomic-formats-benchmark-2026-07.md)

> | pysam 0.24 | eager | 108.3 s | 19.8 GB |
>
> — [raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333…](https://raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333babb7a96c3c01447142c1b2/docs/blog/posts/genomic-formats-benchmark-2026-07.md)

> | biobear 0.23.7 | — | ✗ fails on this dataset | — |
>
> — [raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333…](https://raw.githubusercontent.com/biodatageeks/polars-bio/a870b2eb43a488333babb7a96c3c01447142c1b2/docs/blog/posts/genomic-formats-benchmark-2026-07.md)

</details>
