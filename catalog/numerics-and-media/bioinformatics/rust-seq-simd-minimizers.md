# simd-minimizers (SIMD random minimizers, against minimizer-iter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SIMD minimizer computation over packed DNA, over 15x faster than minimizer-iter: a human genome's canonical minimizers in about 6 s on one thread.

| | |
|---|---|
| **Beats** | The minimizer-iter crate 1.2.1 (queue-based sliding-window minimum), and a scalar rescan implementation |
| **Claimed result** | Paper: up to 6.8× faster than scalar rescan at w = 5, 3.4× at w = 19; canonical minimizers over 15× faster than minimizer-iter; 3.2 Gbp human genome in 5.2 (canonical 6.7) seconds. Current README: 4 seconds (6 seconds canonical) single-threaded |
| **Workload** | Computing all random (forward and canonical) minimizers of a fixed random 100-million-base DNA string with the (w, k) settings of Kraken2 (5, 31), SSHash (11, 21) and minimap2 (19, 19), plus the human genome, single thread; median of five runs |
| **Metric** | time per base (ns/bp) and total time |
| **Hardware** | Intel Core i7-10750H, fixed 2.6 GHz, AVX2 (NEON results on Apple M1 in the appendix) |
| **Toolchain** | rustc 1.88.0-nightly, -C target-cpu=native |
| **Measured** | 2025 |
| **Last commit** | 2026-11-16 |
| **Platforms** | x86-64 with AVX2 (x86-64-v3) or aarch64 NEON |
| **Install** | cargo add simd-minimizers |
| **Links** | [repository](https://github.com/rust-seq/simd-minimizers) · [documentation](https://docs.rs/simd-minimizers) · [benchmark](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SEA.2025.20) |

## Verdict

The peer-reviewed SEA 2025 paper reports canonical minimizers over 15x faster than minimizer-iter and the SIMD forward kernel up to 6.8x faster than a scalar rescan at w = 5 (3.4x at w = 19), all single-threaded, with a 3.2 Gbp human genome processed in 5.2 s (6.7 s canonical). The paper puts minimizer-iter at about 26 ns/bp forward and 33 ns/bp canonical, largely independent of w and k because its queue pops are unpredictable. The gain is from processing 8 chunks of the sequence in SIMD lanes with a branch-predictable two-stacks sliding minimum.

**Why tier A:** Peer-reviewed paper with the benchmark code in the repository (bench/), stating the CPU (Intel Core i7-10750H at a fixed 2.6 GHz, hyperthreading off) and the compiler (rustc 1.88 nightly); the minimizer-iter baseline is by a co-author.

## Use it when

- Sketching, k-mer indexing or super-k-mer construction over large DNA collections

## Skip it when

- Targets without AVX2 or NEON (it requires them)
- You need a minimizer order other than random/hash-based

## How it is fast

Splits the packed sequence into 8 chunks streamed in parallel through AVX2/NEON lanes, hashes k-mers with a SIMD ntHash or mulHash, and finds window minima with the deterministic two-stacks sliding-window algorithm, which has no unpredictable branches.

## What it costs

- Input must be converted to packed 2-bit sequences (packed-seq)

## Problems with the evidence

- Baseline crate is by a co-author
- Requires compiling with target-cpu=native or x86-64-v3

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Our library is up to 6.8× faster than a scalar implementation of the rescan method when w = 5 is small, and 3.4× faster for larger w = 19.
>
> — [drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SEA.2025.20](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SEA.2025.20)

> Computing canonical minimizers is less than 50% slower than computing forward minimizers, and over 15× faster than the existing implementation in the minimizer-iter crate.
>
> — [drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SEA.2025.20](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SEA.2025.20)

> Our library finds all (canonical) minimizers of a 3.2 Gbp human genome in 5.2 (resp. 6.7) seconds.
>
> — [drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SEA.2025.20](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SEA.2025.20)

> It can compute all the minimizers of a human genome in 4 seconds using a single thread.
>
> — [github.com/rust-seq/simd-minimizers/blob/c09c1e1b13a9195747dc8b6823…](https://github.com/rust-seq/simd-minimizers/blob/c09c1e1b13a9195747dc8b6823877504fedc22db/README.md)

> which takes 6 seconds on a human genome.
>
> — [github.com/rust-seq/simd-minimizers/blob/c09c1e1b13a9195747dc8b6823…](https://github.com/rust-seq/simd-minimizers/blob/c09c1e1b13a9195747dc8b6823877504fedc22db/README.md)

> minimizer-iter = "1.2.1"
>
> — [github.com/rust-seq/simd-minimizers/blob/c09c1e1b13a9195747dc8b6823…](https://github.com/rust-seq/simd-minimizers/blob/c09c1e1b13a9195747dc8b6823877504fedc22db/bench/Cargo.toml)

</details>
