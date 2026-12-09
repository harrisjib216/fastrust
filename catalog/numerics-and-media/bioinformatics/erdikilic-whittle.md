# whittle (annotation-preserving long-read trimming and filtering)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust long-read trimmer that keeps base-modification and signal annotations in step: 1.2-1.4x faster than chopper and 5.1-5.8x faster than fastplong at eight threads.

| | |
|---|---|
| **Beats** | chopper (Rust) and fastplong (C++), the long-read quality/length filters and croppers |
| **Claimed result** | At eight threads, crop-and-filter of untagged gzip FASTQ: 1.2 to 1.4 times as fast as chopper and 5.1 to 5.8 times as fast as fastplong |
| **Workload** | Fixed cropping plus quality and length filtering of public ONT and PacBio FASTQ (gzip in, gzip out), untagged track. |
| **Metric** | wall time |
| **Toolchain** | whittle 1.0.0 |
| **Measured** | 2026 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS (binaries, Bioconda, crates.io); AVX2 needed on x86-64 |
| **Install** | conda install -c conda-forge -c bioconda whittle (or RUSTFLAGS="-C target-cpu=x86-64-v3" cargo install whittle) |
| **Links** | [repository](https://github.com/erdikilic/whittle) · [documentation](https://doi.org/10.64898/2026.11.27.769621) · [benchmark](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495%20AND%20SRC:PPR&format=json&resultType=core) |

## Verdict

The preprint reports that at eight threads whittle cropped and filtered untagged gzip FASTQ 1.2-1.4x as fast as chopper and 5.1-5.8x as fast as fastplong, while also rewriting move tables, modification calls and PacBio kinetics that the others leave stale. The archived benchmark harness runs each tool with matched worker threads and output compression, so the comparison looks fair; the gain over chopper is modest.

**Why tier C:** First-party preprint abstract; the benchmark scripts and results are archived on Zenodo, but the quoted figures come from the abstract, which states no machine.

## Use it when

- Trimming or filtering ONT/PacBio reads whose MM/ML, move-table or kinetics tags must stay valid
- Replacing chopper or fastplong in a long-read QC step

## Skip it when

- x86-64 CPUs without AVX2

## How it is fast

Multi-threaded record processing with SIMD (AVX2) adapter search and a native gzip/BAM path, rather than piping through an external compressor.

## Problems with the evidence

- Figures from the preprint abstract; machine not stated there
- First-party benchmark

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> At eight threads, whittle cropped and filtered untagged gzip FASTQ 1.2 to 1.4 times as fast as chopper and 5.1 to 5.8 times as fast as fastplong.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495%20AND%20SRC:PPR&format=json&resultType=core)

> In the tested reads, its move tables, retained modification calls and PacBio kinetic arrays matched values calculated independently from the untrimmed input.
>
> — [ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495…](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:PPR1380495%20AND%20SRC:PPR&format=json&resultType=core)

> The adapter search requires AVX2 on x86-64
>
> — [github.com/erdikilic/whittle/blob/33f66d6c40c91e1924bca9a4f9ac23d5e…](https://github.com/erdikilic/whittle/blob/33f66d6c40c91e1924bca9a4f9ac23d5e3e30f0f/README.md)

</details>
