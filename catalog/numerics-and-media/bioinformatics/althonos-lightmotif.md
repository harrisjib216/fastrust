# lightmotif (SIMD position weight matrix scanning)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SIMD motif scanner with position weight matrices; about 93x faster than rust-bio's PSSM at finding the best hit in a 10 kb sequence.

| | |
|---|---|
| **Beats** | rust-bio 1.1.0's PSSM scanner (bio::pattern_matching::pssm::DNAMotif::score), plus lightmotif's own generic (scalar) backend |
| **Claimed result** | Best position in a 10 kb sequence: lightmotif AVX2 12,797 ns/iter vs SSE2 62,597 vs generic 671,900 vs bio 1,193,911 ns/iter (about 93x for AVX2, derived from page data); scoring every position of the E. coli genome: AVX2 4,510,794 ns/iter (1029 MB/s) vs generic 317,731,004 ns/iter (14 MB/s) |
| **Workload** | PRODORIC motif MX000001 scored against the E. coli K12 genome (U00096): every position of the whole genome, and the arg-max position in a 10 kb slice |
| **Metric** | time per iteration (libtest bench, ns/iter) and throughput |
| **Hardware** | Intel Core i7-10710U at 1.10 GHz |
| **Toolchain** | nightly libtest #[bench]; --target-cpu=native |
| **Measured** | 2023-07-28 |
| **Last commit** | 2026-03-25 |
| **Platforms** | Any Rust target; AVX2 and SSE2 backends on x86-64, NEON on Arm, a generic fallback elsewhere; Python bindings on PyPI |
| **Install** | cargo add lightmotif |
| **Links** | [repository](https://github.com/althonos/lightmotif) · [documentation](https://docs.rs/lightmotif) · [benchmark](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md) |

## Verdict

Finding the best-scoring motif position in a 10 kb sequence takes 12,797 ns/iter with the AVX2 backend against 1,193,911 ns/iter for rust-bio's PSSM, about 93x (derived from page data); even the portable generic backend (671,900 ns/iter) beats rust-bio. The harness is in the repository and calls both libraries on the same motif and sequence.

**Why tier A:** First-party, but the benchmark (lightmotif-bench/dna.rs) is public and the README states the CPU and the target-cpu=native flag; the toolchain is nightly libtest bench, version unstated.

## Use it when

- Scanning genomes or long sequences with position weight matrices (transcription-factor binding sites and the like)
- You need the best hit or all hits above a threshold across many sequences

## Skip it when

- You only score a handful of short sequences, where encoding and striping dominate
- You need rust-bio's broader API rather than just PWM scoring

## How it is fast

Sequences are encoded to small symbol codes and laid out as striped matrices (after Farrar), so a vector register scores many positions at once; AVX2 permute instructions do the matrix row look-ups.

## What it costs

- The fastest path needs AVX2 and a striped sequence layout, which costs an encoding pass and memory

## Problems with the evidence

- The numbers date from July 2023 and were measured against bio 1.1.0; the bench now depends on bio 3.0 and has not been republished
- One laptop CPU at a low base clock; maintainer-run

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks were run on a [i7-10710U CPU](https://ark.intel.com/content/www/us/en/ark/products/196448/intel-core-i7-10710u-processor-12m-cache-up-to-4-70-ghz.html) running @1.10GHz, compiled with `--target-cpu=native`
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> test bench_avx2    ... bench:   4,510,794 ns/iter (+/-     9,570) = 1029 MB/s
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> test bench_generic ... bench: 317,731,004 ns/iter (+/- 2,567,370) =   14 MB/s
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> Find the highest-scoring position for a motif in a 10kb sequence
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> test bench_avx2    ... bench:      12,797 ns/iter (+/-   380) = 781 MB/s
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> test bench_sse2    ... bench:      62,597 ns/iter (+/-    43) = 159 MB/s
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> test bench_generic ... bench:     671,900 ns/iter (+/- 1,150) =  14 MB/s
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> test bench_bio     ... bench:   1,193,911 ns/iter (+/- 2,519) =   8 MB/s
>
> — [github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e…](https://github.com/althonos/lightmotif/blob/9df9a1596e07e168649f9f81184549e8bd63f549/README.md)

> bio = "1.1.0"
>
> — [github.com/althonos/lightmotif/blob/9bdb14ee8057c69554a656a9dc32393…](https://github.com/althonos/lightmotif/blob/9bdb14ee8057c69554a656a9dc323939fe075fd6/lightmotif-bench/Cargo.toml)

</details>
