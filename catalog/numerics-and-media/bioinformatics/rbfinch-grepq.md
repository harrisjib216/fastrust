# grepq (regex filtering of FASTQ files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust FASTQ regex filter; on an 874 MB file 15x faster than seqkit grep, 18.6x than ripgrep and about 1800x than grep, 4.4x ripgrep on 104 GB, but no faster than ripgrep on large gzip input.

| | |
|---|---|
| **Beats** | seqkit grep 2.9.0 (the common FASTQ filtering tool), ripgrep 14.1.1, GNU/BSD grep, awk and gawk; also fqgrep 1.02 |
| **Claimed result** | 874 MB FASTQ, 30 patterns, mean wall time: grepq 0.19 s, fqgrep 0.34 s, seqkit grep 2.89 s, ripgrep 3.57 s, grep 344.26 s, awk 165.45 s; speedup 1796.76x vs grep, 18.62x vs ripgrep, 863.52x vs awk. 104 GB file: 4.4 times faster than ripgrep; gzip-compressed: marginally slower or equivalent to ripgrep (874 MB gzip: grepq 1.71 s vs ripgrep 3.58 s, 2.10x) |
| **Workload** | Output the FASTQ records whose sequence matches any of 30 16S regex patterns, from an 874 MB uncompressed file (SRX26365298, 869,034 records), its gzip-compressed version, and a 104 GB file; mean of 10 hyperfine runs. |
| **Metric** | time |
| **Hardware** | 2022 Mac Studio, Apple M1 Max, 32 GB RAM, internal SSD |
| **OS** | macOS 15.0.1 |
| **Toolchain** | grepq v1.4.0, fqgrep 1.02, ripgrep 14.1.1, seqkit 2.9.0, grep 2.6.0-FreeBSD, gawk 5.3.1 |
| **Measured** | 2025-03 |
| **Last commit** | 2026-12-05 |
| **Platforms** | macOS, Linux, Windows (cargo install or prebuilt binaries) |
| **Install** | cargo install grepq |
| **Links** | [repository](https://github.com/Rbfinch/grepq) · [documentation](https://docs.rs/grepq) · [benchmark](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/paper/paper.md) |

## Verdict

In the grepq JOSS paper and README, filtering an 874 MB FASTQ file with 30 regex patterns takes 0.19 s against 2.89 s for seqkit grep (about 15x), 3.57 s for ripgrep (18.62x) and 344.26 s for grep (1796.76x). On a 104 GB file it was 4.4x faster than ripgrep. With gzip input the paper says it is marginally slower than or equal to ripgrep on the large file, while the README's small gzip test shows 2.10x. ripgrep and grep also scan quality lines, so they do extra work and can give false positives.

**Why tier A:** First-party (grepq's author), but run with hyperfine, with every tool's version, flags, the machine and the pattern file stated; the data is a public SRA run.

## Use it when

- You filter large uncompressed FASTQ files by many sequence patterns
- You need to avoid false positives from matches in quality strings

## Skip it when

- Large gzip-compressed input, where decompression dominates and ripgrep was as fast
- You need matching on read IDs or quality fields

## How it is fast

Matches only the sequence line of each record with a single compiled regex set (the regex crate) over a fast FASTQ reader (seq_io) with mimalloc, rather than scanning whole records line by line as grep, ripgrep and awk do.

## What it costs

- FASTQ-only, sequence-only matching; no colourized match output

## Problems with the evidence

- First-party benchmark on one Mac
- grep and ripgrep scan the full record, so part of the gap is work grepq skips
- The paper reports no speedup over ripgrep on large gzip files, while the README highlights 2.10x on a small gzip file

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> For an uncompressed FASTQ file 874MB in size, containing 869,034 records, *grepq* was significantly faster than the other tools tested, with a speedup of 1797 times relative to *grep*, 864 times relative to *awk*, and 19 times relative to *ripgrep*. For a larger uncompressed FASTQ file (104GB in size, and containing 139,700,067 records), *grepq* was 4.4 times faster than *ripgrep* and marginally s…
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/paper/paper.md)

> | _grepq_       | 0.19               | 0.01               | 1796.76          | 18.62               | 863.52          |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> | _fqgrep_      | 0.34               | 0.01               | 1017.61          | 10.55               | 489.07          |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> | _ripgrep_     | 3.57               | 0.01               | 96.49            | 1.00                | 46.37           |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> | _seqkit grep_ | 2.89               | 0.01               | 119.33           | 1.24                | 57.35           |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> | _grep_        | 344.26             | 0.55               | 1.00             | 0.01                | 0.48            |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> | _awk_         | 165.45             | 1.59               | 2.08             | 0.02                | 1.00            |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> 2022 model Mac Studio with 32GB RAM and Apple M1 max chip running macOS 15.0.1. The FASTQ file (SRX26365298.fastq) was 874MB in size and was stored on the internal SSD (APPLE SSD AP0512R). The pattern file contained 30 regex patterns (see `examples/16S-no-iupac.txt` for the patterns used). grepq v1.4.0, fqgrep v.1.02, ripgrep v14.1.1, seqkit grep v.2.9.0, grep 2.6.0-FreeBSD, awk v. 20200816, and g…
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> | _grepq_   | 1.71               | 0.00               | 2.10                |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

> | _ripgrep_ | 3.58               | 0.01               | 1.00                |
>
> — [github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752…](https://github.com/Rbfinch/grepq/blob/f95ce9fc68f57e0df4ac45b9c5ea2d2173752b72/README.md)

</details>
