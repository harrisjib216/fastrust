# chelae (FASTQ adapter and quality trimmer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust FASTQ trimmer that ran 2.6x faster than cutadapt and 4.6-5.7x faster than fastp at 8 threads, and was the most accurate on 8 of 11 simulated datasets.

| | |
|---|---|
| **Beats** | cutadapt 5.2 and fastp 1.3.7 (also AdapterRemoval 3.0.2, trim-galore-rs, Trimmomatic, bbduk) |
| **Claimed result** | 50 M read pairs, 8 threads, median of 3: WGS library 29.7 s vs cutadapt 77.6 s (2.61x), fastp 169.6 s (5.71x), AdapterRemoval 37.4 s (1.26x); cfDNA library 29.0 s vs cutadapt 81.9 s (2.83x) and fastp 132.5 s (4.58x). User CPU 207 s vs 358 s for cutadapt and 1,251 s for fastp. |
| **Workload** | Paired-end 2x150 reads simulated from GRCh38 with TruSeq adapters (WGS insert 350 bp, cfDNA insert 170 bp), trimmed for adapters, poly-G, sliding-window quality, length and N content; inputs and outputs on tmpfs, gzip level 1 output. |
| **Metric** | time |
| **Hardware** | EC2 r8a.2xlarge: AMD EPYC 9R45 (Zen 5), 8 cores, 64 GiB RAM |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | chelae 0.2.0 cargo-multivers launcher running its x86-64-v4 build; rustc version not stated |
| **Measured** | 2026-09-25 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Linux and macOS |
| **Install** | conda install -c bioconda chelae |
| **Links** | [repository](https://github.com/fulcrumgenomics/chelae) · [benchmark](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md) |

## Verdict

Trimming 50 M simulated read pairs at 8 threads, chelae took 29.7 s against 77.6 s for cutadapt and 169.6 s for fastp, with the lowest median trim-point error on 8 of 11 datasets. The runner-up, AdapterRemoval (C++), was only 1.26x slower, and the data are simulated reads trimmed on a RAM disk.

**Why tier A:** Public benchmark pipeline with exact command lines per tool, tool versions, host CPU, OS, threads, storage and replicate count stated, and per-run data committed. First-party, simulated reads, and the rustc version is not given (cargo-multivers build).

## Use it when

- You trim large paired-end short-read libraries with cutadapt or fastp and want the same steps in less wall and CPU time
- You care about accurate adapter trim points on short inserts such as cfDNA

## Skip it when

- You already use AdapterRemoval 3: the gap is about 1.25x
- Your workload is single-end short or miRNA reads, where chelae was not the most accurate in its own tables

## How it is fast

It trims and filters in a single multi-threaded pass over the reads with SIMD kernels for the matching work; in the benchmark it used 207 user-CPU seconds against 358 for cutadapt and 1,251 for fastp, so the gain is less work per read, not just more threads.

## What it costs

- Uses more memory than cutadapt or AdapterRemoval, though far less than fastp

## Problems with the evidence

- Reads are simulated; the timing runs used a RAM disk, so storage is excluded
- First-party benchmark from the same group that wrote the read simulator (holodeck)
- AdapterRemoval used less memory (55 MB vs 117 MB)

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> Wall seconds for 50 M read pairs at 8 threads, median of 3 runs
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | **chelae**     |             **29.7** |               **29.0** |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | adapterremoval |         37.4 (1.26×) |           36.1 (1.25×) |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | cutadapt       |         77.6 (2.61×) |           81.9 (2.83×) |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | fastp          |        169.6 (5.71×) |          132.5 (4.58×) |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | **chelae**     |             207 |               202 |   117 MB |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | cutadapt       |             358 |               418 |    76 MB |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | fastp          |           1,251 |               974 | 1,274 MB |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | adapterremoval |             257 |               237 |    55 MB |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> Inputs and outputs were on a RAM disk so the timings measure the tools rather than storage, and every tool with a compression option wrote gzip at level 1.
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> | **chelae**     |      **8 of 11** |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> - **Date**: 2026-09-25
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md)

> - **Host**: EC2 r8a.2xlarge - AMD EPYC 9R45 (Zen 5), 8 cores (no SMT) sharing one 32 MiB L3, 64 GiB RAM
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md)

> - **OS**: Ubuntu 24.04 (kernel 7.0)
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md)

> - **chelae**: 0.2.0, the x86-64 cargo-multivers launcher (which runs its x86-64-v4 build on this CPU)
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md)

> | cutadapt         | 5.2                       |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md)

> | fastp            | 1.3.7                     |
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md)

> - **Data**: simulated with holodeck 0.2.1 from GRCh38
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/benchmark-pipeline/RESULTS.md)

> SIMD kernels and a pipeline built for many cores trimmed about 1.7 M read pairs per second on 8 cores in our benchmark.
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

> `chelae` trims and filters short-read FASTQ in one multi-threaded pass
>
> — [github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd82…](https://github.com/fulcrumgenomics/chelae/blob/8a427dd7ae1fb313f1cf3e74dd8250fdc3f9223a/README.md)

</details>
