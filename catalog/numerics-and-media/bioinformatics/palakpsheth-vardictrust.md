# VarDictRust (variant caller, against VarDictJava)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of VarDictJava with byte-identical calls by default: 5.6-30x faster than the Java/R/Perl pipeline on WGS/WES slices, 1.5-2.3x faster than the C++ port on most.

| | |
|---|---|
| **Beats** | The VarDictJava 1.8.3 pipeline (Java caller plus teststrandbias.R/testsomatic.R and var2vcf Perl scripts), with the C++ port vardictcpp as a second reference |
| **Claimed result** | GCP n2-standard-32, -th 8 unless noted, VarDictJava / vardictcpp / VarDictRust wall time: amplicon panel 0:02.05 / 0:03.75 / 0:00.04 (51.2× faster); GIAB HG002 chr20:10M–30M 1:31.72 / 0:18.87 / 0:10.88 (8.4×); SEQC2 exome at -th 4 51:10.05 / 7:11.99 / 3:10.57 (16.1×); SEQC2 slices 0:27.44 / 0:06.14 / 0:00.91 (30.2×); HG008 at -th 4 1:19.70 / 0:21.96 / 0:14.32 (5.6×). Peak RSS 4.02 GiB / 853.1 MiB / 247.2 MiB on HG002. Ratios against vardictcpp of 1.5x-6.7x are derived from page data |
| **Workload** | Somatic and germline variant calling on GIAB HG002 and HG008, SEQC2 HCC1395 exome and slices, and an amplicon panel, with VCF/TSV output compared to VarDictJava's |
| **Metric** | wall time and peak RSS (GNU time -v), one run per cell in the evidence files |
| **Hardware** | GCP n2-standard-32 (Intel Xeon @ 2.80 GHz), local NVMe RAID-0 |
| **OS** | Linux x86_64 |
| **Toolchain** | Rust 1.96.0 (rust-toolchain.toml); VarDictJava 1.8.3; vardictcpp 3 (bioconda) |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux x86_64 (glibc and musl static); single binary |
| **Install** | cargo install vardictrust |
| **Links** | [repository](https://github.com/palakpsheth/VarDictRust) · [documentation](https://docs.rs/vardictrust) · [benchmark](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md) |

## Verdict

With output checked identical to VarDictJava 1.8.3, it ran 5.6x-30.2x faster than the Java/R/Perl pipeline on WGS and exome slices at the same thread count and used 6.2x-16.7x less memory. Against the native C++ port vardictcpp the margin is smaller: 1.5x-2.3x on the HG002, HG008 and exome runs and 6.7x on the SEQC2 slices (derived from page data), and vardictcpp's calls differ from Java's on several of them. The 51.2x amplicon figure is 0.04 s against 2.05 s, mostly JVM start-up.

**Why tier A:** First-party, but each row links a JSON evidence artifact with the exact harness command, timings and parity result, the toolchain is pinned (Rust 1.96.0) and the host is a named GCP instance type.

## Use it when

- You run VarDictJava in production and want the same calls faster and in less memory
- Whole-chromosome or exome runs where VarDictJava runs out of memory at 8 threads

## Skip it when

- You already use vardictcpp and its calls suit you: the gain there is 1.5x-2.3x on most runs
- You need a caller other than VarDict's model; this is a port, not a new method

## How it is fast

One native binary replaces the JVM caller and the R and Perl post-processing steps, so there is no JVM start-up or text hand-off between three runtimes, and statistics run in-process. Regions are processed in bounded tiles across threads, which keeps memory flat where VarDictJava runs out of memory at 8 threads.

## What it costs

- Opt-in --compat=off fixes change results relative to VarDictJava

## Problems with the evidence

- The Java baseline is the whole Java + R + Perl pipeline; vardictcpp is the closer like-for-like native comparison
- Two rows run at -th 4 because VarDictJava is OOM-killed at -th 8 on a 31 GiB host
- The README is dense with self-assessed claims; the evidence JSON files are the thing to check
- Single maintainer; first release October 2026

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Evaluated on an isolated GCP `n2-standard-32` host (Intel Xeon @ 2.80 GHz, Linux x86_64, local NVMe RAID-0), 8 worker threads (`-th 8`; `hg008-tier2` and `seqc2-exome-tier2` at `-th 4`²), comparing `vardictrust` against the `VarDictJava v1.8.3` pipeline (Java + R + Perl) and `vardictcpp`¹:
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

> | **Targeted Amplicon Panel** | `8` (`-th 8`) | `0:02.05` | `0:03.75` (`CPP-3`) | **`0:00.04`** | **51.2× faster** |
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

> | **GIAB HG002 (chr20:10M–30M, 30×)** | `8` (`-th 8`) | `1:31.72` | `0:18.87` (`CPP-9`) | **`0:10.88`** | **8.4× faster** | `4.02 GiB` | `853.1 MiB` | **`247.2 MiB`** | **16.7× less** |
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

> | **SEQC2 HCC1395 Somatic Exome** | `4` (`-th 4`²) | `51:10.05` | `7:11.99` (`CPP-9`) | **`3:10.57`** | **16.1× faster** |
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

> | **SEQC2 HCC1395 Somatic Slices** | `8` (`-th 8`) | `0:27.44` | `0:06.14` (`CPP-1`) | **`0:00.91`** | **30.2× faster** | `2.29 GiB` | `247.1 MiB` | **`377.4 MiB`** | **6.2× less** |
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

> | **GIAB HG008 Somatic PDAC** | `4` (`-th 4`²) | `1:19.70` | `0:21.96` (`CPP-9`) | **`0:14.32`** | **5.6× faster** |
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

> ² `hg008-tier2` and `seqc2-exome-tier2` run at `-th 4` because `VarDictJava` at `-th 8` is OOM-killed on 31 GiB hosts (bisected `1✓ / 4✓ / 8✗`); exact commands in evidence.
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

> delivers byte-identical results to [VarDictJava](https://github.com/AstraZeneca-NGS/VarDictJava) v1.8.3 by default
>
> — [github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00…](https://github.com/palakpsheth/VarDictRust/blob/709153de4f7f37b286e5b791e00ae3e57a54c3a5/README.md)

</details>
