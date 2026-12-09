# rscrypto (pure-Rust cryptography, hashes and checksums)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (with assembly backends; no C or C++)` · `Apache-2.0 AND ISC` · 🟢 active

> One pure-Rust crate for hashes, checksums, AEADs, signatures and post-quantum KEMs; beats the fastest rival crate at 65% of 8,253 points, 1.37x geomean on Intel Linux.

| | |
|---|---|
| **Beats** | For each operation, the fastest of the established crates measured beside it: RustCrypto (sha2, sha3, aes-gcm, chacha20poly1305, p256, ml-kem and others), ring, aws-lc-rs, libcrux, dalek, blake3, crc-fast/crc32fast, xxhash-rust and twox-hash |
| **Claimed result** | v0.14 release record, headline points, fastest external median / rscrypto median: Intel Linux 670 faster, 262 tie, 100 slower, geomean 1.37x; AMD Linux geomean 1.38x; Graviton5 1.35x; IBM Z 2.89x; RISC-V 1.15x. By family on Intel Linux: CRC 7.44x, HPKE 2.04x, ML-KEM 1.64x, AEAD 1.38x, SHA-2 1.04x, BLAKE3 0.95x, XXH3 0.94x. |
| **Workload** | 1,032 headline points per lane: the primary operations of each primitive (hashing, MACs, KDFs, password hashing, AEAD seal/open, signatures, key exchange, KEMs, checksums) over a range of input sizes, each library through its best public API for the same task |
| **Metric** | ratio of median times (fastest external / rscrypto), summarized as geomean and median |
| **Hardware** | Intel Xeon 6975P-C (AWS c8i.2xlarge), AMD EPYC 9R45 (AWS c8a.2xlarge), AWS Graviton5 (c9g.2xlarge), IBM POWER10, IBM Z, RISE RISC-V runner |
| **OS** | Linux and Windows (x86-64 lanes); Linux elsewhere |
| **Toolchain** | nightly-2026-10-24, default target CPU; Criterion with 10 samples, 50 ms warm-up, 200 ms measurement |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-09 |
| **Platforms** | x86-64, aarch64, POWER, IBM Z, RISC-V and WASM; no_std; MSRV 1.100 (some POWER, IBM Z and RISC-V backends need nightly) |
| **Install** | cargo add rscrypto |
| **Links** | [repository](https://github.com/loadingalias/rscrypto) · [documentation](https://docs.rs/rscrypto) · [benchmark](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md) |

## Verdict

Each ratio divides the fastest external crate's median by rscrypto's for the same task, and the v0.14 record still shows rscrypto ahead overall: faster at 5,377 of 8,253 headline points (65.2%), tied at 25.2% and slower at 9.7%, with a headline geomean of 1.37x on Intel Linux and 1.38x on AMD Linux. The lead is uneven: CRC (5.9x to 7.4x on x86-64), HPKE, X-Wing and composite ML-DSA carry it, SHA-2, BLAKE2 and Ascon sit within a few percent, and XXH3 and BLAKE3 are ties or losses on x86-64.

**Why tier A:** First-party, but the Criterion benches, comparison rules and scoring scripts are public, the toolchain (nightly-2026-10-24) and the cloud instance types and CPUs are stated, and every row checks its output against an independent oracle before timing; each point is one short CI run with no load or thermal control.

## Use it when

- You want one dependency for checksums, hashes, AEADs, signatures and ML-KEM/ML-DSA instead of a dozen crates with different APIs
- You target IBM Z, POWER10, RISC-V or Windows, where its margin over existing crates is largest
- CRC computation is hot: its CRC family geomean is 5.6x to 12.9x across lanes

## Skip it when

- You need XXH3 or BLAKE3 on x86-64, where xxhash-rust and the blake3 crate tie or win
- You need a long-audited, widely deployed library: it is young and pre-1.0

## How it is fast

Portable Rust reference code plus per-architecture SIMD and assembly backends chosen at runtime (AVX-512, VAES and PCLMULQDQ on x86-64, PMULL and SVE2 on Arm, CPACF and the PCC instruction on IBM Z, VPMSUM on POWER, Zvbc on RISC-V), so one API reaches hardware acceleration that per-primitive crates often only have on x86-64.

## What it costs

- Pre-1.0 API that still changes between minor versions
- Newer, less reviewed code than ring, aws-lc-rs or RustCrypto for security-critical use

## Problems with the evidence

- Each point is one CI run of 10 samples on a shared cloud host; the authors say a difference of a few percent is not confirmed
- The baseline is the fastest external crate per point, so a ratio near 1.0 means it matches the best, not the default (for example sha2 alone may be slower than ring)
- The June 2026 forum post for v0.3.1 quoted different figures (1.61x Linux geomean, 2.31x over the blake3 crate on large inputs); the current record shows BLAKE3 at 0.95x on Intel Linux
- The current record has no Apple M1 Pro lane and leaves out the OpenSSL peers

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> ## v0.14 release source
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> A ratio divides the fastest external library's median time by the `rscrypto` median time for the same work, so a ratio above 1.00x favors `rscrypto`.
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> Toolchain `nightly-2026-10-24` and the default target CPU. Both runs set 10 samples, 50 ms warm-up, and 200 ms measurement
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> Each point comes from one run on a cloud or partner host with no load or thermal checks, so a difference of a few percent is not confirmed.
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> The Intel lanes ran on a Xeon 6975P-C (AWS c8i.2xlarge), and the AMD lanes on an EPYC 9R45 (AWS c8a.2xlarge). Graviton5 ran on AWS c9g.2xlarge.
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | Intel Linux | 2244 | 1300 | 594 | 350 | 1032 | 670 | 262 | 100 | 1.10x | 1.37x | | AMD Linux | 2244 | 1307 | 636 | 301 | 1032 | 678 | 288 | 66 | 1.12x | 1.38x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | Graviton5 | 2210 | 1230 | 667 | 313 | 1032 | 626 | 312 | 94 | 1.10x | 1.35x | | POWER10 | 2210 | 1247 | 610 | 353 | 1032 | 522 | 397 | 113 | 1.05x | 1.46x | | IBM Z | 2205 | 1668 | 268 | 269 | 1029 | 791 | 168 | 70 | 2.11x | 2.89x | | RISC-V | 2210 | 1112 | 585 | 513 | 1032 | 595 | 284 | 153 | 1.08x | 1.15x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> Over the eight lanes, `rscrypto` is faster at 5,377 of the 8,253 headline points (65.2%). It ties at 2,078 (25.2%) and is slower at 798 (9.7%).
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | CRC | 77 | 7.44x | 5.94x | 7.19x | 5.86x | 5.62x | 12.92x | 12.30x | 1.60x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | XXH3 | 34 | 0.94x | 0.95x | 0.93x | 0.94x | 0.96x | 1.19x | 1.39x | 0.75x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | SHA-2 | 65 | 1.04x | 1.07x | 1.07x | 1.02x | 1.06x | 1.00x | 4.63x | 1.04x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | BLAKE3 | 26 | 0.95x | 0.96x | 0.92x | 1.01x | 1.20x | 1.48x | 1.35x | 0.95x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | AEAD | 186 | 1.38x | 1.51x | 1.58x | 1.64x | 1.32x | 1.36x | 5.23x | 1.13x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | ML-KEM | 15 | 1.64x | 1.67x | 1.94x | 1.69x | 1.41x | 0.89x | 1.56x | 1.12x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> | HPKE | 14 | 2.04x | 2.17x | 2.96x | 3.48x | 1.97x | 2.20x | 2.59x | 2.09x |
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/benchmark_results/OVERVIEW.md)

> Each library joins a group with its best public API for that task, and with its best supported build.
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/docs/benchmarking.md)

> The overview gives the results by family, the losses, and what the record leaves out: the Apple M1 Pro lane and the OpenSSL peers.
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/README.md)

> ring = "0.17.14"
>
> — [github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7…](https://github.com/loadingalias/rscrypto/blob/2bed4d86dea0b648d6bfce4d61cd7dd5434406e4/Cargo.toml)

> BLAKE3 large inputs, >=64 KiB : 2.31x Linux CI geomean vs the blake3 crate; 1.80x on the MBP M1 run.
>
> — [users.rust-lang.org/t/rscrypto-v0-3-1-pure-rust-crypto-no-c-libs-br…](https://users.rust-lang.org/t/rscrypto-v0-3-1-pure-rust-crypto-no-c-libs-broad-cpu-coverage/140406)

</details>
