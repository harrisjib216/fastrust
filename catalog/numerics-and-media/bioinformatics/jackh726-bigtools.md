# Bigtools (BigWig/BigBed library and UCSC-compatible command-line tools)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust BigWig/BigBed library with drop-in replacements for the UCSC kent tools; faster than UCSC on all four benchmarked commands, but the figures exist only in an image.

| | |
|---|---|
| **Beats** | The UCSC kent utilities (bedGraphToBigWig, bedToBigBed, bigWigMerge, bigWigAverageOverBed), the reference BigWig/BigBed tools |
| **Claimed result** | No figures in text. The README's benchmark table is an image showing Bigtools faster than the UCSC tools on all four commands, single-threaded and multi-threaded, with much lower peak memory; the abstract calls it 'high-performance'. |
| **Workload** | Converting bedGraph to bigWig and BED to bigBed, merging bigWigs and averaging a bigWig over BED intervals on ENCODE files, against the UCSC binaries downloaded from hgdownload. |
| **Metric** | wall time and peak memory (mean of replicates) |
| **Last commit** | 2026-08-14 |
| **Platforms** | Linux, macOS, Windows (cargo); Bioconda; Python bindings (pybigtools) |
| **Install** | cargo install bigtools (or conda install -c bioconda bigtools; pip install pybigtools) |
| **Links** | [repository](https://github.com/jackh726/bigtools) · [documentation](https://doi.org/10.1093/bioinformatics/btae350) · [benchmark](https://github.com/jackh726/bigtools/blob/b1fd2835a0981e9132500618b3d32dbcbfe5b62c/README.md) |

## Verdict

The README benchmarks four Bigtools commands against the matching UCSC kent binaries, single-threaded and multi-threaded, with the harness in bench/. Its results table is published only as an image: read from it, Bigtools was faster in every row single-threaded (for example bigWigAverageOverBed 6.1 vs 14.7 s, bigWigMerge 63.0 vs 110.1 s) and faster again with 6 threads, while using a fraction of UCSC's memory. Neither the preprint abstract nor the Bioinformatics abstract gives figures, so the claim is directional here.

**Why tier D:** First-party; the results table is an image with no text figures, and the README names no machine.

## Use it when

- Generating or querying many BigWig/BigBed files in pipelines or from Python
- You want UCSC-compatible flags with multi-core use and lower memory

## Skip it when

- You need published, text-form numbers for a procurement or methods section

## How it is fast

Async, multi-threaded encoding and querying across chromosomes, streaming inputs to keep memory low instead of the UCSC tools' single-threaded, load-everything approach.

## Problems with the evidence

- Results table is an image; no machine stated
- First-party benchmark

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> we present Bigtools, a feature-complete, high-performance, and integrable software library for generating and querying both BigWig and BigBed files.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:38837370%2…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:38837370%20AND%20SRC:MED&format=json&resultType=core)

> Multiple tools are compared against the comparable UCSC tools. For completeness, both single-threaded and multi-threaded (when available) benchmarks are included.
>
> — [github.com/jackh726/bigtools/blob/b1fd2835a0981e9132500618b3d32dbcb…](https://github.com/jackh726/bigtools/blob/b1fd2835a0981e9132500618b3d32dbcbfe5b62c/README.md)

> A number of binaries are available that parallel related existing binaries from [UCSC](https://hgdownload.soe.ucsc.edu/admin/exe/), with drop-in compatibility for the most common flags.
>
> — [github.com/jackh726/bigtools/blob/b1fd2835a0981e9132500618b3d32dbcb…](https://github.com/jackh726/bigtools/blob/b1fd2835a0981e9132500618b3d32dbcbfe5b62c/README.md)

> download('http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/bedGraphToBigWig', 'kent/bedGraphToBigWig')
>
> — [github.com/jackh726/bigtools/blob/b1fd2835a0981e9132500618b3d32dbcb…](https://github.com/jackh726/bigtools/blob/b1fd2835a0981e9132500618b3d32dbcbfe5b62c/bench/bench.py)

</details>
