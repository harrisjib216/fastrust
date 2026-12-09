# SNPsplit 1.0 (Rust rewrite, allele-specific read splitting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> SNPsplit 1.0 rewrites the Perl allele-specific read splitter in Rust with the same output, about 9x less memory and an opt-in parallel mode.

| | |
|---|---|
| **Beats** | SNPsplit 0.9.x, the Perl scripts calling samtools |
| **Claimed result** | with --parallel 8 it ran 3 to 5 times faster; under 1 GB where the Perl used about 9 GB |
| **Workload** | Splitting aligned reads by allele with SNPsplit on the authors' test data |
| **Metric** | Wall time and memory (not tabulated) |
| **Last commit** | 2026-11-16 |
| **Platforms** | Linux x86_64/aarch64, macOS Apple Silicon (prebuilt binaries, Bioconda) |
| **Install** | cargo install snpsplit (or conda install -c conda-forge -c bioconda snpsplit) |
| **Links** | [repository](https://github.com/FelixKrueger/SNPsplit) · [documentation](https://felixkrueger.github.io/SNPsplit/rust/) · [benchmark](https://github.com/FelixKrueger/SNPsplit/blob/75de7b60e4571ed0ed650e28a52297b01870f881/README.md) |

## Verdict

The README reports 3 to 5 times faster with --parallel 8 and under 1 GB of memory against about 9 GB for Perl, but gives no timings, dataset sizes or hardware. The Perl version has no parallelism, so the speed figure sets an 8-way Rust run against a single-threaded Perl one; the per-thread gain is not stated.

**Why tier C:** First-party prose summary of the authors' test data without published measurements.

## Use it when

- You run SNPsplit on large BAMs and memory or samtools dependencies are a problem

## Skip it when

- You need a documented per-thread speedup before switching

## How it is fast

A single binary reads BAM natively instead of piping through samtools, and --parallel N spreads the tagging work across threads; it also drops the Perl version's deliberate pauses after warnings.

## Problems with the evidence

- No timings, data sizes or hardware published
- Speed figure compares 8 threads against single-threaded Perl

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> On our test data it used under 1 GB where the Perl used about 9 GB, and with `--parallel 8` it ran 3 to 5 times faster;
>
> — [github.com/FelixKrueger/SNPsplit/blob/75de7b60e4571ed0ed650e28a5229…](https://github.com/FelixKrueger/SNPsplit/blob/75de7b60e4571ed0ed650e28a52297b01870f881/README.md)

> | Parallelism | none | `--parallel N`, opt-in |
>
> — [github.com/FelixKrueger/SNPsplit/blob/75de7b60e4571ed0ed650e28a5229…](https://github.com/FelixKrueger/SNPsplit/blob/75de7b60e4571ed0ed650e28a52297b01870f881/docs/rust.md)

</details>
