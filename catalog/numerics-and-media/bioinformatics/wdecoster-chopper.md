# chopper (long-read quality/length filtering and contaminant removal)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust replacement for NanoFilt and NanoLyse: one tool for long-read quality, length and contaminant filtering, reported 7x faster than the Python originals.

| | |
|---|---|
| **Beats** | NanoFilt + NanoLyse (Python), the NanoPack read filters it replaces |
| **Claimed result** | 7-fold speed up compared to the Python implementation (NanoFilt/NanoLyse) |
| **Workload** | Filtering and trimming long reads by quality and length, and removing contaminant (e.g. lambda control) reads; details not given. |
| **Metric** | time |
| **Measured** | 2023 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS (Bioconda, cargo, musl binaries) |
| **Install** | conda install -c bioconda chopper |
| **Links** | [repository](https://github.com/wdecoster/chopper) · [documentation](https://doi.org/10.1093/bioinformatics/btad311) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10196664/fullTextXML) |

## Verdict

The NanoPack2 paper in Bioinformatics states that chopper, which merges NanoFilt and NanoLyse, 'delivers a 7-fold speed up compared to the Python implementation', and the README says it aims to give the same results with almost the same functionality. A gain of that size is plausible for a compiled rewrite of a per-read Python filter, but the paper gives no dataset, hardware or timings behind the single number. chopper also runs 4 threads by default while NanoFilt is single-threaded, so the per-core gain may be smaller.

**Why tier D:** A single first-party sentence with no workload, hardware, thread count or raw timings.

## Use it when

- Filtering or trimming ONT/PacBio FASTQ or uBAM by quality and length in a pipeline
- Replacing a NanoFilt | NanoLyse pipe with one binary

## Skip it when

- You need NanoFilt's sequencing_summary-based filtering, which chopper does not support

## How it is fast

Reads are parsed with rust-bio and filtered in parallel threads in compiled code, and contaminant matching uses Rust bindings to minimap2 in the same process instead of piping between two Python tools.

## Problems with the evidence

- The 7-fold figure comes with no published benchmark details
- Benchmark predates many later chopper releases
- chopper uses 4 threads by default while NanoFilt is single-threaded, so the 7-fold may not be per core
- The only third-party timing found is in the November 2026 preprint of whittle, a competing Rust read trimmer by unrelated authors: at eight threads on untagged gzip FASTQ, whittle cropped and filtered 1.2-1.4x as fast as chopper and 5.1-5.8x as fast as the C++ fastplong, which puts chopper several times ahead of fastplong; it does not time NanoFilt or NanoLyse, so the 7-fold claim remains unchecked.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-10</summary>

> Chopper is a tool that combines the utility of NanoFilt and NanoLyse, for filtering sequencing reads based on quality, length, and contaminating sequences, delivers a 7-fold speed up compared to the Python implementation, making use of the Rust-Bio library (
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10196664/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10196664/fullTextXML)

> The cramino, chopper, kyber, and phasius tools are written in Rust and available as executable binaries without requiring installation or managing dependencies.
>
> — [ebi.ac.uk/europepmc/webservices/rest/PMC10196664/fullTextXML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10196664/fullTextXML)

> Compared to the Python implementation the scope is to deliver the same results, almost the same functionality, at much faster execution times. At the moment this tool does not support filtering using a sequencing_summary file.
>
> — [github.com/wdecoster/chopper/blob/89fee2bbb9d9bf41e6a6e1fb0ab406aea…](https://github.com/wdecoster/chopper/blob/89fee2bbb9d9bf41e6a6e1fb0ab406aeaf2bc43e/README.md)

> -t, --threads <THREADS>           Use N parallel threads                      [default: 4]
>
> — [github.com/wdecoster/chopper/blob/89fee2bbb9d9bf41e6a6e1fb0ab406aea…](https://github.com/wdecoster/chopper/blob/89fee2bbb9d9bf41e6a6e1fb0ab406aeaf2bc43e/README.md)

> At eight threads, whittle cropped and filtered untagged gzip FASTQ 1.2 to 1.4 times as fast as chopper and 5.1 to 5.8 times as fast as fastplong.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495%20AND%20SRC:PPR&format=json&resultType=core)

> the benchmark data and scripts at  https://doi.org/10.5281/zenodo.24051464
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495%20AND%20SRC:PPR&format=json&resultType=core)

</details>
