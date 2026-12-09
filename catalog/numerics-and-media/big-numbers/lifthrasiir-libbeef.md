# libbeef (Rust translation of libbf)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust translation of Bellard's libbf arbitrary-precision floats; faster than the C original at small precisions, up to 1.3x slower at large ones.

| | |
|---|---|
| **Beats** | Fabrice Bellard's libbf (C, version 2025-06-03, clang -O2), the library it translates; rug 1.30 (GMP 6.3 / MPFR 4.2) also measured |
| **Claimed result** | ns per limb, lower is better, libbeef vs libbf (C): mul 23.1 vs 56.6 at 53 bits, 6.3 vs 15.8 at 256 bits, 64.7 vs 49.7 at 30 000 bits, 76.4 vs 62.8 at 300 000 bits (rug/GMP 77.5); sin at 53/112/256 bits 2158/1245/1002 vs 3008/1936/1473 (MPFR 476/325/288); exp at 256 bits 1415 vs 631. README: libbeef within a small constant factor of libbf at large precisions, and a 1.5–7× gap to MPFR on transcendentals |
| **Workload** | libbf's bftest methodology: pre-generated random operands, each call timed individually, results reused; core arithmetic from 53 to 300 000 bits and transcendentals at 53, 112 and 256 bits, round to nearest even; minimum of three alternating rounds. |
| **Metric** | time (ns per 64-bit limb per operation) |
| **Hardware** | Apple M4, 32 GiB |
| **OS** | macOS 27.0.1 |
| **Toolchain** | rustc 1.96.1, --release (libbf built with clang -O2) |
| **Measured** | 2026-11-27 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any target rustc supports, including WASM; no_std with alloc |
| **Install** | cargo add libbeef |
| **Links** | [repository](https://github.com/lifthrasiir/libbeef) · [documentation](https://docs.rs/libbeef) · [benchmark](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md) |

## Verdict

The translation beats the C original at small precisions (mul 23.1 vs 56.6 ns/limb at 53 bits) and on most transcendentals, but is slower at large sizes (mul 64.7 vs 49.7 at 30 000 bits, 76.4 vs 62.8 at 300 000) and on exp at 112-256 bits; MPFR through rug, the usual Rust choice for arbitrary-precision floats, stays 1.5-7x faster on transcendentals.

**Why tier A:** Public harness and reproduction commands, with CPU, OS, rustc version, release build, libbf build flags, seed and run-selection rule all stated.

## Use it when

- You need correctly rounded arbitrary-precision floats or IEEE formats wider than f64 without a C toolchain, GMP or MPFR (WASM, embedded, cross-compiling)
- Precisions up to a few hundred bits, where it beats libbf

## Skip it when

- Raw speed matters and rug/MPFR is available: MPFR is 1.5-7x faster on transcendentals and 3-6x on large division and square root
- exp at 112-256 bits is hot, where libbf is up to 2.2x faster

## How it is fast

It ports libbf's algorithms (NTT multiplication, Newton iteration for division and square root, AGM and binary splitting for transcendentals), so it keeps libbf's asymptotic behaviour; at small precisions it reuses result storage and avoids per-call overhead that the C original pays.

## What it costs

- Slower than GMP/MPFR, whose algorithms for division and transcendentals are better
- Decimal kernels are quadratic, as in libbf, so large decimal precisions are slow

## Problems with the evidence

- libbeef and libbf draw operands from a run-length random generator sized up to 2·prec, while rug uses full-width operands
- The C pow benchmark uses different inputs, so pow rows are only roughly comparable
- Instant on Apple Silicon ticks at about 41 ns, so small-precision differences of a few ns/limb should not be over-read
- Measured by the author on one machine

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | CPU / RAM | Apple M4, 32 GiB | | OS | macOS 27.0.1 | | Rust | rustc 1.96.1, `--release` |
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> | libbf (C) | version 2025-06-03, prebuilt `bftest` at `../libbf`, clang `-O2` |
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> | 53 | 23.1 | 56.6 | 15.5 | 18.2 | 17.2 |
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> | 256 | 6.3 | 15.8 | 6.8 | 6.0 | 5.7 |
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> | 30 000 | 64.7 | 49.7 | 34.9 | 130.2 | 70.0 | | 300 000 | 76.4 | 62.8 | 77.5 | 393.8 | 127.1 |
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> ns/limb at 53 / 112 / 256 bits.
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> | exp | 2794 / 1580 / 1415 | 4737 / 1366 / 631 | 491 / 382 / 304 |
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> | sin | 2158 / 1245 / 1002 | 3008 / 1936 / 1473 | 476 / 325 / 288 |
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/docs/benchmark-report.md)

> libbeef tracks the C libbf's throughput, ahead of it at small precisions and within a small constant factor at large ones
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/README.md)

> The 1.5–7× gap to MPFR is algorithmic
>
> — [github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b…](https://github.com/lifthrasiir/libbeef/blob/bb880e896cdb85990af270266adf03b187770956/README.md)

</details>
