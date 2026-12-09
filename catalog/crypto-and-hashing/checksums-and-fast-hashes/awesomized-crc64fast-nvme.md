# crc64fast-nvme (SIMD CRC-64/NVME)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> SIMD CRC-64/NVME (the AWS S3 checksum) forked from TiKV's crc64fast, with an inherited table showing about 56x over the crc crate; now deprecated in favour of crc-fast-rust.

| | |
|---|---|
| **Beats** | The crc crate (labelled 3.0.1; the x86 figure was measured against crc 1.8.1) computing a 64-bit CRC with its default table |
| **Claimed result** | Throughput x86_64 / aarch64: crc 3.0.1 0.5 GiB/s / 0.3 GiB/s; crc64fast-nvme table 2.3 GiB/s / 1.8 GiB/s; SIMD 28.2 GiB/s / 20.0 GiB/s; VPCLMULQDQ 52 GiB/s on x86_64 (m7i.8xlarge, Sapphire Rapids, approximately doubling from ~26GiB/s to ~52GiB/s). The same 0.5 / 2.3 / 28.2 GiB/s x86 figures appear in crc64fast's original README against crc 1.8.1. SIMD is 56x (x86_64) and 67x (aarch64) the crc crate; VPCLMULQDQ is 104x (derived from page data). |
| **Workload** | CRC-64 over random buffers (the criterion bench uses 768 B, 12 KiB and 192 KiB inputs fed in three writes); the README does not say which size the table reports |
| **Metric** | throughput |
| **Hardware** | Unnamed x86_64 and aarch64 machines; VPCLMULQDQ figure on an AWS m7i.8xlarge (4th gen Xeon, Sapphire Rapids) |
| **Toolchain** | Nightly with the vpclmulqdq feature for the 52 GiB/s figure; otherwise not stated |
| **Measured** | 2019-11 |
| **Last commit** | 2025-11-14 |
| **Platforms** | x86/x86-64 with PCLMULQDQ and SSE 4.1, aarch64 with PMULL; table fallback elsewhere; C shared library build |
| **Install** | cargo add crc64fast-nvme |
| **Links** | [repository](https://github.com/awesomized/crc64fast-nvme) · [documentation](https://docs.rs/crc64fast-nvme) · [benchmark](https://github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107e7353e019a576f9/README.md) |

## Verdict

The table shows 28.2 GiB/s on x86-64 and 20.0 GiB/s on aarch64 against 0.5 and 0.3 GiB/s for the crc crate, 56x and 67x, and 52 GiB/s with nightly-only VPCLMULQDQ. But the table is copied from the crc64fast crate it forked, whose x86 row was measured in 2019 against crc 1.8.1 and relabelled crc 3.0.1 in 2024 without re-running; no CPU is named except for the VPCLMULQDQ figure. The crate is deprecated and its authors point to crc-fast-rust.

**Why tier C:** First-party throughput table with criterion benches in the repository, but no CPU, OS or rustc version for the main rows, and the rows predate this fork.

## Use it when

- Existing code already depends on it for CRC-64/NVME (AWS S3 CRC64NVME) checksums

## Skip it when

- New code: the crate is deprecated and its authors point to crc-fast-rust
- You compare against a current crc crate configured with a slicing table, which the table does not measure

## How it is fast

Carry-less multiplication (PCLMULQDQ on x86, PMULL on ARM) folds 128 bits of input per step following Intel's generic-polynomial CRC paper, with recalculated constants for the NVME polynomial; a 16-bytes-at-a-time table handles CPUs without it, and VPCLMULQDQ on AVX-512 machines folds wider registers.

## What it costs

- unsafe SIMD intrinsics
- Only the CRC-64/NVME polynomial

## Problems with the evidence

- The x86 throughput row is copied from crc64fast, whose 2019 README measured it against crc 1.8.1; it was relabelled crc 3.0.1 in 2024 without new numbers
- No CPU, OS or rustc version for the main rows, and no input size for the table
- The bench's crc baseline computes CRC-64/XZ, a different polynomial at the same cost
- The 52 GiB/s VPCLMULQDQ path needed nightly Rust

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> | Algorithm                   | Throughput (x86_64) | Throughput (aarch64) |
>
> — [github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107…](https://github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107e7353e019a576f9/README.md)

> | [crc 3.0.1]                 |           0.5 GiB/s |            0.3 GiB/s | | crc64fast-nvme (table)      |           2.3 GiB/s |            1.8 GiB/s | | crc64fast-nvme (SIMD)       |          28.2 GiB/s |           20.0 GiB/s | | crc64fast-nvme (VPCLMULQDQ) |            52 GiB/s |                 n/a  |
>
> — [github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107…](https://github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107e7353e019a576f9/README.md)

> Specifically, on an `m7i.8xlarge` EC2 instance (4th gen Xeon, aka Sapphire Rapids), throughput approximately _doubles_ from ~26GiB/s to ~52GiB/s.
>
> — [github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107…](https://github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107e7353e019a576f9/README.md)

> **We recommend using [crc-fast-rust](https://github.com/awesomized/crc-fast-rust) instead**, which offers better performance, more features, and active maintenance.
>
> — [github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107…](https://github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107e7353e019a576f9/README.md)

> forked from [crc64fast](https://github.com/tikv/crc64fast)
>
> — [github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107…](https://github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107e7353e019a576f9/README.md)

> | [crc 1.8.1]           |  0.5 GiB/s          | | crc64fast (table)     |  2.3 GiB/s          | | crc64fast (pclmulqdq) | 28.2 GiB/s          |
>
> — [github.com/tikv/crc64fast/blob/5858feb84238c76e0456a961003d1e5d12bf…](https://github.com/tikv/crc64fast/blob/5858feb84238c76e0456a961003d1e5d12bf2594/README.md)

> const CRC: Crc<u64> = Crc::<u64>::new(&CRC_64_XZ);
>
> — [github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107…](https://github.com/awesomized/crc64fast-nvme/blob/45116ba606e32c521e887e107e7353e019a576f9/benches/benchmark.rs)

</details>
