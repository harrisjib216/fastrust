# bamrescue (BAM corruption check and rescue, against gzip -t)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `ISC` · 🟡 stale

> A BAM file checker and rescuer that only beats gzip -t's speed with two or more threads, but finds every corrupt BGZF block and saves nearly all the data.

| | |
|---|---|
| **Beats** | gzip -t on the BAM file (single-threaded integrity test) |
| **Claimed result** | Checking a 40 MiB non-corrupted BAM file: gzip -t 695 ms; bamrescue check 1181 ms with --threads=1, 661 ms with --threads=2, 338 ms with --threads=4. With two single-byte corruptions: gzip -t 93 ms and 18% rescuable, bamrescue check 1174 / 659 / 338 ms with 99.99% rescuable; one thread is about 1.7x slower than gzip -t and four threads about 2.1x faster (derived from page data) |
| **Workload** | Integrity check of a 40 MiB ENCODE BAM file (wgEncodeUwRepliSeqK562G1AlnRep1.bam), intact and with two single-byte corruptions |
| **Metric** | wall-clock time (ms) |
| **Hardware** | Intel Core i5-6500 |
| **OS** | Kubuntu 16.04.2 |
| **Toolchain** | rustc 1.18.0 |
| **Measured** | 2017-07-04 |
| **Last commit** | 2024-09-03 |
| **Platforms** | Command line; packages for Debian and Arch Linux (AUR) and an OCI image |
| **Install** | cargo install bamrescue |
| **Links** | [repository](https://github.com/arkanosis/bamrescue) · [documentation](https://docs.rs/bamrescue) · [benchmark](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/README.md) |

## Verdict

The README's 'even faster than gzip' holds only with two or more threads: on one thread bamrescue took 1,181 ms against 695 ms for gzip -t, about 1.7x slower, and it needs four threads to be about 2x faster. Its real advantage is completeness, finding every corrupt block and rescuing 99.99% of a damaged file where gzip stops at the first error.

**Why tier A:** Public input file and exact commands, with the CPU, OS and rustc version stated; first-party.

## Use it when

- You need to know which BGZF blocks of a BAM file are damaged and recover the rest
- You have several cores to spend on checking large BAM files

## Skip it when

- You only need a quick sanity check: samtools quickcheck looks at the header and EOF block without decompressing
- You have one core; single-threaded it was slower than gzip -t

## How it is fast

BAM files are BGZF: a series of independently compressed gzip blocks, each with its own CRC32. bamrescue inflates and checks the blocks on a thread pool, while gzip -t decompresses the file as one stream on one core and stops at the first error.

## What it costs

- Checks BGZF framing and CRCs, not whether the BAM payload follows the specification
- Slower per core than gzip's inflater

## Problems with the evidence

- Measured in 2017 with rustc 1.18 and the pure-Rust inflate crate
- gzip -t is a general-purpose baseline; samtools/htslib, the usual BAM tools, aren't compared
- One 40 MiB file on a four-core desktop

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> bamrescue is very fast. Actually, it is even faster than gzip while doing more.
>
> — [github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53…](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/README.md)

> 40 MiB, non-corrupted bam file
>
> — [github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53…](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/README.md)

> | gzip -t  | 695 ms | No | | bamrescue check -q --threads=1 | 1181 ms | No | | bamrescue check -q --threads=2 | 661 ms | No | | bamrescue check -q --threads=4 | 338 ms | No |
>
> — [github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53…](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/README.md)

> | gzip -t  | 93 ms | Yes | N/A | 21 Mio (18%) |
>
> — [github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53…](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/README.md)

> | bamrescue check --threads=1 | 1174 ms | Yes | 2 | 117 Mio (99.99%) | | bamrescue check --threads=2 | 659 ms | Yes | 2 | 117 Mio (99.99%) | | bamrescue check --threads=4 | 338 ms | Yes | 2 | 117 Mio (99.99%) |
>
> — [github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53…](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/README.md)

> Note: these benchmarks have been run on an Intel Core i5-6500 CPU running Kubuntu 16.04.2 and rustc 1.18.0.
>
> — [github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53…](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/README.md)

> inflate = "0.4"
>
> — [github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53…](https://github.com/arkanosis/bamrescue/blob/efb6f546caac1b890ca1ac783ae2d53869dc1209/Cargo.toml)

</details>
