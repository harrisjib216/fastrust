# crc64fast (SIMD CRC-64/XZ)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> TiKV's SIMD CRC-64/XZ, about 56x the crc crate's default table in a 2019 measurement, closer to 10x against crc's slice-by-16 mode.

| | |
|---|---|
| **Beats** | The crc crate computing CRC-64/XZ with its default 256-entry table (measured as crc 1.8.1 in 2019; relabelled crc 3.0.1 in 2024) |
| **Claimed result** | Throughput x86_64 / aarch64: crc 3.0.1 (first measured as crc 1.8.1) 0.5 / 0.3 GiB/s; crc64fast table 2.3 / 1.8 GiB/s; SIMD 28.2 / 20.0 GiB/s. SIMD is 56x (x86_64) and 67x (aarch64) the crc crate's default table (derived from page data). The crc crate's own README lists 64-bit Bytewise at 0.517 and Slice16 at 2.92 GiB/s on an AMD Ryzen 7 3800X, about 10x below the SIMD figure on a different machine (derived from page data). |
| **Workload** | CRC-64/XZ over in-memory buffers |
| **Metric** | throughput |
| **Hardware** | Unnamed x86-64 and aarch64 machines |
| **Toolchain** | Not stated (2019-2020 nightly for the original x86 figure) |
| **Measured** | 2019-11 |
| **Last commit** | 2026-11-17 |
| **Platforms** | x86/x86-64 with PCLMULQDQ and SSE 4.1, aarch64 with PMULL; 16-byte table fallback elsewhere |
| **Install** | cargo add crc64fast |
| **Links** | [repository](https://github.com/tikv/crc64fast) · [documentation](https://docs.rs/crc64fast) · [benchmark](https://github.com/tikv/crc64fast/blob/a2e789229e92fa6e831187b65525e25bb6e0d159/README.md) |

## Verdict

The README shows 28.2 GiB/s on x86-64 and 20.0 GiB/s on aarch64 for the carry-less-multiply path against 0.5 and 0.3 GiB/s for the crc crate, 56x and 67x. Those rows date from 2019-2020 on unnamed CPUs and were relabelled crc 3.0.1 without new numbers. The crc crate now also offers a slice-by-16 table that its own README puts at 2.92 GiB/s for 64-bit CRCs, so against a tuned crc the gap is roughly 10x, not 56x.

**Why tier C:** First-party throughput table with benches in the repository, but no CPU, OS, rustc version or input size, and the rows predate the current baseline label.

## Use it when

- You need CRC-64/XZ (CRC-64/GO-ECMA) on large buffers

## Skip it when

- You need other CRC-64 polynomials such as CRC-64/NVME (see crc64fast-nvme, or crc-fast-rust)
- Small inputs or targets without carry-less multiply, where crc with Table<16> is close

## How it is fast

Carry-less multiplication (PCLMULQDQ on x86, PMULL on aarch64) folds 128 bits of input per step, following Intel's CRC-folding method; CPUs without it fall back to a table that processes 16 bytes at a time. The fastest path is chosen at runtime.

## What it costs

- unsafe SIMD intrinsics
- One fixed polynomial (CRC-64/XZ)

## Problems with the evidence

- Numbers date from 2019-2020 and were relabelled crc 3.0.1 in 2024 without re-running
- The baseline is crc's default bytewise table; crc 3.2 added a slice-by-16 mode about 5.6x faster than that table on its authors' machine
- No CPU, OS, rustc or input size stated
- The README says the crate is mainly intended for TiKV and further features are unlikely

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> | Algorithm         | Throughput (x86_64) | Throughput (aarch64) |
>
> — [github.com/tikv/crc64fast/blob/a2e789229e92fa6e831187b65525e25bb6e0…](https://github.com/tikv/crc64fast/blob/a2e789229e92fa6e831187b65525e25bb6e0d159/README.md)

> | [crc 3.0.1]       |  0.5 GiB/s          |  0.3 GiB/s           | | crc64fast (table) |  2.3 GiB/s          |  1.8 GiB/s           | | crc64fast (simd)  | 28.2 GiB/s          | 20.0 GiB/s           |
>
> — [github.com/tikv/crc64fast/blob/a2e789229e92fa6e831187b65525e25bb6e0…](https://github.com/tikv/crc64fast/blob/a2e789229e92fa6e831187b65525e25bb6e0d159/README.md)

> This crate is mainly intended for use in TiKV only.
>
> — [github.com/tikv/crc64fast/blob/a2e789229e92fa6e831187b65525e25bb6e0…](https://github.com/tikv/crc64fast/blob/a2e789229e92fa6e831187b65525e25bb6e0d159/README.md)

> | [crc 1.8.1]           |  0.5 GiB/s          | | crc64fast (table)     |  2.3 GiB/s          | | crc64fast (pclmulqdq) | 28.2 GiB/s          |
>
> — [github.com/tikv/crc64fast/blob/5858feb84238c76e0456a961003d1e5d12bf…](https://github.com/tikv/crc64fast/blob/5858feb84238c76e0456a961003d1e5d12bf2594/README.md)

> `cargo bench` with AMD Ryzen 7 3800X
>
> — [github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1…](https://github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1b8df4/README.md)

> | Width | NoTable | Bytewise | Slice16 |
>
> — [github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1…](https://github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1b8df4/README.md)

> | 64    | 0.139   | 0.517    | 2.92    |
>
> — [github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1…](https://github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1b8df4/README.md)

> `Table<1>` is the default implementation, but this can be overridden by specifying `I` in `Crc<W, I>`.
>
> — [github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1…](https://github.com/mrhooray/crc-rs/blob/1894aa9f184d44cf1226aeb3048a3e91fc1b8df4/README.md)

</details>
