# rusty_erasure (Reed-Solomon erasure coding, against Intel ISA-L)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Erasure coding (Reed-Solomon)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust, byte-identical port of ISA-L's Reed-Solomon erasure coding that matched or beat Intel's GFNI assembly on one CPU: encode 0.99-1.64x, recovery 1.22-1.26x.

| | |
|---|---|
| **Beats** | Intel ISA-L 2.32.1's dispatched erasure-code assembly (avx2_gfni on the test CPU), the fastest common C implementation; reed-solomon-erasure is the usual Rust default |
| **Claimed result** | i7-14650HX, best of 3, source GB/s vs ISA-L avx2_gfni: encode (4,2) 4 KiB 59.35 vs 54.46 (1.09×), (10,4) 64 KiB 25.27 vs 19.02 (1.33×), (10,4) 1 MiB 21.65 vs 13.22 (1.64×), (17,3) 64 KiB 1.06×, (20,8) 64 KiB 10.40 vs 10.51 (0.99×); RAID pq 65.37 vs 64.01 (1.02×); recover e=1 64.86 vs 53.11 (1.22×), e=2 45.10 vs 35.92 (1.26×) |
| **Workload** | GF(2^8) Reed-Solomon encode, RAID-6 XOR and P+Q, and recovery of one or two lost shards over stripes of 4 KiB to 1 MiB, outputs byte-identical to ISA-L |
| **Metric** | throughput (GB/s of source bytes, process CPU time), best of 3 interleaved rounds |
| **Hardware** | Intel Core i7-14650HX (AVX2 + GFNI, no AVX-512), pinned core |
| **OS** | Windows (Rust arm) and WSL2 Ubuntu (ISA-L arm) on the same machine |
| **Toolchain** | ISA-L 2.32.1 built with autotools and nasm; Rust toolchain pinned in rust-toolchain.toml |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-05 |
| **Platforms** | x86-64 (SSSE3, AVX2, AVX2-GFNI), aarch64 NEON, wasm SIMD128, 32-bit bare metal for the core |
| **Install** | cargo add rusty_erasure |
| **Links** | [repository](https://github.com/remade-with-rust/rusty_erasure) · [documentation](https://docs.rs/rusty_erasure) · [benchmark](https://github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679d6f4e27a55223d29ef40/README.md) |

## Verdict

On one i7-14650HX, interleaved and pinned, its byte-identical encoder ran 1.09x-1.64x ISA-L's GFNI assembly on most stripe shapes and 0.99x on (20,8), RAID-6 P+Q 1.02x, and recovery 1.22x-1.26x, where the README notes the timing favours ISA-L. The margins are modest and from one Raptor Lake laptop CPU without AVX-512, so other CPUs (and ISA-L's AVX-512 paths) could reverse them.

**Why tier C:** First-party; the method is careful (ABBA interleaving, CPU time, parity checksums proving equal work, a ledger recording every run and reverted change) and the bench CLI is in the repository, but there is one CPU, the ISA-L arm ran under WSL2 while the Rust arm ran natively on Windows, and figures are best of 3.

## Use it when

- Storage or networking code that needs ISA-L-compatible erasure coding without a C/NASM build
- WebAssembly or aarch64 targets, where it ships SIMD kernels too

## Skip it when

- You already link ISA-L and its speed suffices: the measured gains are 0-64%
- AVX-512 servers, where ISA-L's AVX-512 paths were not compared

## How it is fast

The same table-driven GF(2^8) arithmetic as ISA-L, with one GF2P8AFFINEQB per multiply on GFNI CPUs, PSHUFB nibble tables on SSSE3/AVX2 and NEON, and four parity rows fused per pass over the source shards so each source byte is loaded once.

## What it costs

- unsafe SIMD kernels (with Kani proofs over the arithmetic they rely on)
- Younger than ISA-L, which is widely deployed

## Problems with the evidence

- One CPU (i7-14650HX), no AVX-512 comparison
- The ISA-L arm ran under WSL2, the Rust arm natively on Windows
- Best-of-3 figures; ISA-L's own harness swung 33 to 11 GB/s across invocations

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured against **ISA-L's own dispatched `avx2_gfni` assembly** on the same i7-14650HX, arms alternating ABBA inside one harness so session drift cancels, work identity gated by parity checksums. Source-bytes basis, best-of-3.
>
> — [github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679…](https://github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679d6f4e27a55223d29ef40/README.md)

> | S1 encode (4,2) 4 KiB | 59.35 GB/s | 54.46 | **1.09×** | | S2 encode (10,4) 64 KiB | 25.27 GB/s | 19.02 | **1.33×** | | S3 encode (10,4) 1 MiB | 21.65 GB/s | 13.22 | **1.64×** | | S5a encode (17,3) 64 KiB | 30.34 GB/s | 28.74 | **1.06×** | | S5b encode (20,8) 64 KiB | 10.40 GB/s | 10.51 | 0.99× | | RAID xor (10) 64 KiB | 89.48 GB/s | 86.60 | **1.03×** | | RAID pq (10) 64 KiB | 65.37 GB/s | 64.01…
>
> — [github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679…](https://github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679d6f4e27a55223d29ef40/README.md)

> the recovery rows give ISA-L the advantage, amortizing its matrix work *outside* the timed loop while ours stays *inside*; and ISA-L's own harness swings 33→11 GB/s across invocations on a single cell
>
> — [github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679…](https://github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679d6f4e27a55223d29ef40/README.md)

> **Byte-identical to ISA-L**, proven rather than asserted: **902/902**   full-grid configurations
>
> — [github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679…](https://github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679d6f4e27a55223d29ef40/README.md)

> cross-OS-layer caveat (ours Windows native, theirs WSL2) unchanged and compute-bound
>
> — [github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679…](https://github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679d6f4e27a55223d29ef40/corpus/LEDGER.md)

> full autotools+nasm v2.32.1 build on the WSL Ubuntu rig (same i7-14650HX silicon: AVX2+GFNI, no AVX-512)
>
> — [github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679…](https://github.com/remade-with-rust/rusty_erasure/blob/9dfaa7a889d923f3c679d6f4e27a55223d29ef40/corpus/LEDGER.md)

</details>
