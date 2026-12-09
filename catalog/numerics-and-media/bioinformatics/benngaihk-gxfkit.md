# gxfkit (AGAT-compatible GFF3-to-GTF conversion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of AGAT's GFF3-to-GTF conversion; 40-57x faster than AGAT with matching output on its test corpus.

| | |
|---|---|
| **Beats** | AGAT 1.7.0 agat_convert_sp_gff2gtf.pl (Perl) |
| **Claimed result** | gff2gtf, best of cold runs: human_chr1 1.19 s vs 47.19 s for AGAT (39.7x), human_chr21 150 ms vs 6.94 s (46.3x), yeast 100 ms vs 5.70 s (57.0x); peak memory 2.13 GB vs 5.50 GB on chr1. |
| **Workload** | GFF3 to GTF conversion of pinned Ensembl annotation files (human chr1, human chr21, yeast), both tools in the same Linux container, timed with /usr/bin/time; output diffed against AGAT after order-only normalization. |
| **Metric** | time |
| **OS** | Linux container |
| **Toolchain** | rust:1-slim image, cargo build --release --locked; release profile opt-level 3, thin LTO, codegen-units 1 |
| **Last commit** | 2026-07-07 |
| **Platforms** | Linux x86_64 static binaries; crates.io and Bioconda packages |
| **Install** | cargo install gxfkit, or bioconda gxfkit |
| **Links** | [repository](https://github.com/benngaihk/gxfkit) · [benchmark](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/README.md) |

## Verdict

Converting Ensembl GFF3 annotations to GTF, gxfkit took 1.19 s against 47.19 s for AGAT on human chr1 (39.7x) and 100 ms against 5.70 s on yeast, with 100% parity after order-only normalization. Only gff2gtf is production-supported; the rest of AGAT is not covered, and the project is alpha.

**Why tier C:** A Docker-based harness (rust:1-slim, cargo build --release, AGAT 1.7.0 biocontainer, best of 5 cold runs) is in the repository, but the host hardware is not stated. First-party.

## Use it when

- A pipeline spends time in agat_convert_sp_gff2gtf.pl on large annotations
- You want AGAT-shaped CLI flags so the swap is a one-line change

## Skip it when

- You need other AGAT scripts: only gff2gtf is production-supported, gxf2gxf is beta
- Your annotations are unusual: parity is verified on three Ensembl files, with documented residuals elsewhere

## How it is fast

A compiled converter that does one job replaces a general Perl toolkit; the README gives no further mechanism. Peak memory is also about 2.5x lower on human chr1.

## What it costs

- Covers a small subset of AGAT's commands

## Problems with the evidence

- Host hardware and benchmark date are not stated
- Alpha status; parity is measured after order-only normalization, not byte for byte
- First-party; no independent benchmark found

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Numbers are produced by `benchmark/run.sh` — both tools run in the **same Linux container** (AGAT 1.7.0 + gxfkit, timed with `/usr/bin/time`, best of N cold runs — AGAT caches per-input, so each run clears that cache), against pinned public Ensembl annotation files.
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/README.md)

> | `human_chr1` | 47.19 s | 1.19 s | **39.7×** | 5.50 GB | 2.13 GB | 100.00% |
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/README.md)

> | `human_chr21` | 6.94 s | 150 ms | **46.3×** | 967 MB | 300 MB | 100.00% |
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/README.md)

> | `yeast` | 5.70 s | 100 ms | **57.0×** | 778 MB | 229 MB | 100.00% |
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/README.md)

> The production-supported path is `gff2gtf`, byte-identical
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/README.md)

> It is not yet a full AGAT
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/README.md)

> FROM rust:1-slim AS build
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/benchmark/Dockerfile)

> RUN cargo build --release --locked --bin gxfkit && strip target/release/gxfkit
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/benchmark/Dockerfile)

> FROM quay.io/biocontainers/agat:1.7.0--pl5321hdfd78af_0
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/benchmark/Dockerfile)

> RUNS="${RUNS:-5}"
>
> — [github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617…](https://github.com/benngaihk/gxfkit/blob/1ced6e440aef1d2856d182677221a7a617f30239/benchmark/bench.sh)

</details>
