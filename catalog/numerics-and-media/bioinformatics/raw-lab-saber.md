# SABER (seeded, banded Smith-Waterman protein and nucleotide homology search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `CC-BY-NC-4.0` · 🟢 active

> Seeded banded Smith-Waterman search with BLAST output; 5-21% faster than DIAMOND --very-sensitive with slightly better sensitivity on SCOP40, a lead that shrinks as databases grow.

| | |
|---|---|
| **Beats** | DIAMOND 2.2.8 (C++), mainly --very-sensitive, 2 threads |
| **Claimed result** | SABER default vs DIAMOND --very-sensitive with prebuilt indexes: 12.3 s vs 14.9 s (0.82x time) at 11.0M residues, 23.5 s vs 29.6 s (0.79x) at 38.2M, 43.4 s vs 49.4 s (0.88x) at 74.4M, 84.9 s vs 88.9 s (0.95x) at 146.8M; on machine B 0.95x and 0.99x; with index build included 100.0 vs 91.4 s (slower) at 147M |
| **Workload** | SCOP40 (SCOPe 2.08) 11,206 domains searched against themselves plus 20,000 to 320,000 reversed decoy proteins (11M to 147M residues), blastp-style, E-value ranked |
| **Metric** | wall time (median of 3, alternating runs), peak RSS, sensitivity and recall |
| **Hardware** | 2-vCPU cloud VMs: Intel Xeon @ 2.8 GHz, 33 MB L3 (machine A) and Intel Xeon @ 2.1 GHz, 260 MB L3 (machine B) |
| **Measured** | 2026 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Linux, macOS and Windows; AVX2 kernels on x86_64; experimental CUDA build |
| **Install** | git clone https://github.com/raw-lab/saber && cd saber && cargo install --path . |
| **Links** | [repository](https://github.com/raw-lab/saber) · [documentation](https://github.com/raw-lab/saber#readme) · [benchmark](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md) |

## Verdict

The README's own measurements are careful and mostly support a small edge: with prebuilt indexes SABER default was 15-21% faster than DIAMOND --very-sensitive up to 38M residues (12.3 s vs 14.9 s at 11M), 12% at 74M and 5% at 147M (84.9 s vs 88.9 s), with slightly higher sensitivity. But the lead is a near-constant 4-6 s, so the ratio heads to 1 and the authors extrapolate a crossover near 300M residues; on a second VM the same pairs were only 0.95x and 0.99x; DIAMOND's fast modes are quicker at low sensitivity; and with index building included SABER loses at 147M. Bigger gaps (about 2x to 4.6x, derived from page data) appear only when SABER's faster tiers are matched to DIAMOND's more sensitive ones on a small 9.1M-residue workload.

**Why tier C:** First-party; scripts and every run are committed and the comparisons alternate runs within one machine, but the machines are 2-vCPU cloud VMs that changed mid-session, the main scaling series is median of 3, and no rustc version is stated.

## Use it when

- You search protein queries against small to mid-sized databases (tens of millions of residues) and want DIAMOND --very-sensitive accuracy or better at similar or lower cost
- You need BLAST-format output with calibrated E-values and non-commercial use is acceptable

## Skip it when

- Your databases are hundreds of millions of residues or larger, where DIAMOND is expected to overtake it
- You want maximum speed at low sensitivity: DIAMOND --fast is quicker
- Commercial use: the licence is CC BY-NC 4.0

## How it is fast

Reduced-alphabet spaced seeds with the database streamed past the seed tables of a whole query batch, AVX2 affine-gap Smith-Waterman confined to a diagonal band around seeded regions, and banded traceback that widens only until it reproduces the band's score.

## What it costs

- Memory is dominated by per-batch seed tables (a fixed cost of about 160 MB for 11,206 queries)
- Non-commercial licence

## Problems with the evidence

- First-party benchmark on 2-vCPU VMs; results differ between the two CPU types (0.79x vs 0.95x at 38M residues)
- The lead is a near-constant few seconds, so the ratio approaches 1 with size; crossover near 300M residues is extrapolated, not measured
- Index construction takes 4.4x as long as DIAMOND's makedb, so one-off searches on large databases are slower
- SABER uses more memory than DIAMOND on the two smallest databases

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> SABER 1.4.0 against DIAMOND 2.2.8 (every mode) and SABER 1.3.0, 2 threads, one session
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> **Machine A** (Intel Xeon @ 2.8 GHz, 33 MB L3) measured the scaling and at-scale comparisons
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> **Machine B** (Intel Xeon @ 2.1 GHz, 260 MB L3) ran the other sections and repeated the headline pairs.
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> | 11.0 M residues | 12.3 s, 243 MB | 14.9 s, 132 MB | **0.82×** |
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> | 38.2 M | 23.5 s, 280 MB | 29.6 s, 385 MB | **0.79×** |
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> | 74.4 M | 43.4 s, 349 MB | 49.4 s, 722 MB | **0.88×** |
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> | 146.8 M | 84.9 s, 503 MB | 88.9 s, 1,400 MB | **0.95×** |
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> SABER's lead is therefore a nearly   constant 4–6 s, and the ratio moves towards 1. Extrapolating the 74–147 M   trend, DIAMOND would be faster beyond roughly 300 M residues (not   measured).
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> on machine B the same pairs gave 0.95×   at 38 M residues (26.0 vs 27.4 s) and 0.99× at 147 M (84.7 vs 85.7 s).
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> SABER is faster up to 74 M residues   (0.86–0.97×) and slower at 147 M (100.0 vs 91.4 s).
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> | `--very-sensitive` | 5.1 s | 108 MB | 0.922 | 0.965 | `fast` | 2.6 s | 73 MB | 0.922 | 0.970 |
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> | `--ultra-sensitive` | 17.1 s | 118 MB | 0.942 | 0.968 | `sensitive` | 3.7 s | 69 MB | 0.956 | 0.983 |
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/README.md)

> license = "CC-BY-NC-4.0"
>
> — [github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596…](https://github.com/raw-lab/saber/blob/bfc532f3075748e2a9f363f4ceac6c2d7f596c55/Cargo.toml)

</details>
