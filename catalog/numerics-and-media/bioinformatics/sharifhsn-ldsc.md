# ldsc-rs (LD score regression)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Rust rewrite of LDSC with bit-identical LD scores in compat mode; LD-score computation about 38x faster than Python LDSC on 1000 Genomes and h2/rg about 9x faster.

| | |
|---|---|
| **Beats** | Python LDSC (Bulik-Sullivan et al.), the standard tool for SNP heritability and genetic correlation from GWAS summary statistics |
| **Claimed result** | 1000G panel (N = 2,490, 1.66M SNPs), l2: Python LDSC 25 min 49 s vs Rust f64 41.1 s (~38×), --fast-f32 ~32 s (~48×). Biobank N = 50,000: Python 6,541 s (109 min, on r6a.8xlarge) vs 358 s for --fast-f32 chunked-exact (18×) on c6a.4xlarge; CountSketch modes 15-21 s (approximate). Apple M4: h2 0.90 s vs 7.81 s (8.68×), rg 2.93 s vs 28.09 s (9.59×), munge-sumstats 3.74 s vs 62.65 s (16.75×). |
| **Workload** | LD-score computation (l2) from PLINK BED reference panels (1000 Genomes N = 2,490 and a 50,000-individual panel, 1.66M SNPs), plus munge-sumstats, h2 and rg on Pan-UKBB summary statistics. |
| **Metric** | time |
| **Hardware** | AWS c6a.4xlarge (AMD EPYC 7R13, 16 vCPU); Python biobank baseline on r6a.8xlarge (32 vCPU, 240 GiB); other subcommands on an Apple M4 (10-core) |
| **OS** | Linux (static musl binary) |
| **Toolchain** | Static musl binary with mimalloc, AVX2+FMA target features; release profile opt-level 3, thin LTO, codegen-units 1; rustc version not stated (MSRV 1.85) |
| **Measured** | 2026-05-12 |
| **Last commit** | 2026-05-22 |
| **Platforms** | Linux x86_64 (static musl), macOS; optional GPU feature |
| **Install** | cargo install ldsc, or bioconda ldsc-rs |
| **Links** | [repository](https://github.com/sharifhsn/ldsc) · [documentation](https://docs.rs/ldsc) · [benchmark](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md) |

## Verdict

LD-score computation on the 1000 Genomes panel took 41.1 s against 25 min 49 s for Python LDSC (~38x), with bit-identical LD scores under --python-compat, and h2/rg regressions ran 8.68-9.59x faster. Part of the default-mode gain comes from a larger chunk size than Python's default, and the biobank-scale 18x compares runs on two different AWS instance types.

**Why tier A:** First-party, with hyperfine timings (1 warmup + 3 runs), the instance and CPU (AWS c6a.4xlarge, EPYC 7R13), and the build (static musl, mimalloc, AVX2+FMA, thin LTO, one codegen unit) stated; the exact rustc version is not given. The biobank and Apple M4 tables are single-shot.

## Use it when

- You compute LD scores from your own reference panel, especially at biobank scale
- You run many h2 or rg regressions and want LDSC-compatible output

## Skip it when

- You only use precomputed LD scores for a single h2 run: Python takes seconds there
- You need results identical to published Python LDSC analyses and forget --python-compat: the default chunk size changes per-SNP LD scores slightly

## How it is fast

LD scores are computed with chunked matrix multiplication over a ring buffer of standardized genotypes, so memory is bounded by the LD window rather than the SNP count; the default chunk size is 200 instead of Python's 50 (about 4x faster GEMM), --fast-f32 halves BED bytes read per chunk, and an optional fused CountSketch reads packed BED bytes and scatter-adds straight into a small sketch buffer.

## What it costs

- Sketch modes trade exactness for speed; the README documents which settings match which h2 truth
- A 28 GB container is recommended at N = 50K

## Problems with the evidence

- Without --python-compat the default chunk size (200 vs 50) changes LD scores (Pearson r = 0.9997 on chr22) and supplies part of the speedup
- The 18x biobank figure divides a Python run on an r6a.8xlarge by Rust runs on a c6a.4xlarge
- The 311x-436x CountSketch numbers are for an approximation with its own accuracy trade-offs
- First-party; GPL-3.0

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks on AWS c6a.4xlarge (AMD EPYC 7R13, 16 vCPU). Static musl binary with mimalloc, AVX2+FMA target features. 1000G timings are hyperfine (1 warmup + 3 timed runs); biobank V0.5.0 sketch+masking timings are single-shot AWS Batch on-demand.
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | Python LDSC | 25 min 49 s | 1.0× | reference |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | **Rust f64** (default) | **41.1 s** | **~38×** | exact (`max_abs_diff = 0` on chr22 EUR with `--python-compat`) |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | Rust f32 (`--fast-f32`) | ~32 s | ~48× | `max_abs_diff ≈ 0.008` chr22 EUR |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> #### 1000G reference panel (N = 2,490, 1.66M SNPs)
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> Python LDSC at biobank measured on r6a.8xlarge (32 vCPU, 240 GiB, same chunk-size 200 + ld-wind-kb 1000 as Rust); Rust modes measured on c6a.4xlarge (16 vCPU, 28 GiB).
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | Python LDSC | 6,541 s (109 min) | 1.0× |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | `--fast-f32` (chunked-exact, ≡ Python h²) | 358 s | 18× |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> #### Biobank scale (N = 50,000, 1.66M SNPs, h² accuracy on real GWAS)
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | `--sketch 200` (default, fastest) | 15 s | 436× |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | **`--sketch 1600`** (matches Python h² within 0.001) | **21 s** | **311×** |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | munge-sumstats | 3.74 s | 62.65 s | **16.75×** |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | h2 | 0.90 s | 7.81 s | **8.68×** |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> | rg (two traits) | 2.93 s | 28.09 s | **9.59×** |
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> ### Other subcommands (UKBB I/O, Apple M4 / 10-core)
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> ldsc-rs `l2` defaults to `--chunk-size 200` (vs Python's 50) for ~4× faster GEMM. Chunked windowing changes per-SNP LD scores by ~0.2 mean / ~6 max on chr22 EUR (Pearson r=0.9997).
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> The release profile sets `opt-level = 3`, `lto = "thin"`, `codegen-units = 1`.
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> Full tables in `docs/perf-log.md` 2026-05-12 entry.
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> The ring-buffer algorithm keeps memory bounded by the LD window size, not total SNP count.
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> Fused CountSketch reads packed BED bytes and scatter-adds directly into the d×c sketch buffer, eliminating the N×c intermediate entirely.
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> `--fast-f32` halves BED read bytes per chunk.
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

> A 28 GB container is recommended for N=50K.
>
> — [github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231a…](https://github.com/sharifhsn/ldsc/blob/413a7c3254fcb5c9283e17c8b8050178231aef22/README.md)

</details>
