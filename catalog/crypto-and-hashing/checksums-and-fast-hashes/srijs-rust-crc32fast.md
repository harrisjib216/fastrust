# crc32fast (SIMD CRC-32/IEEE)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> CRC-32/IEEE with runtime-selected PCLMULQDQ or ARMv8 CRC instructions; 7.3 GB/s in its own table, far ahead of table-driven CRC.

| | |
|---|---|
| **Beats** | crc crate 1.8.1 in the README table; today's crc 3.x defaults to a 256-entry table |
| **Claimed result** | 7314 MB/s (pclmulqdq) and 1499 MB/s (baseline table path) vs 207 MB/s for crc 1.8.1 (35x and 7x, derived from page data). Against crc 3.x measured on another machine: 0.516 GiB/s default bytewise, 3.30 GiB/s Slice16 (about 13x and 2x, derived from page data). |
| **Workload** | CRC-32 (IEEE) over one buffer; size not stated (the ns/iter and MB/s columns imply about 1 KB, derived from page data). |
| **Metric** | throughput |
| **Adoption** | 342 stars |
| **Last commit** | 2026-10-20 |
| **Platforms** | x86/x86_64 (SSE + PCLMULQDQ; VPCLMULQDQ with AVX2/AVX-512 on Rust 1.89+), aarch64 CRC32 instructions, table fallback elsewhere; no_std without SIMD |
| **Install** | cargo add crc32fast |
| **Links** | [repository](https://github.com/srijs/rust-crc32fast) · [documentation](https://docs.rs/crc32fast) · [benchmark](https://github.com/srijs/rust-crc32fast/blob/master/README.md) |

## Verdict

The README's 35x lead (7314 MB/s vs 207 MB/s) is against the long-superseded crc 1.8.1, but an independent same-machine run in December 2026 shows the lead holding against the current crate: on a Zen 5 core crc32fast 1.5 hashed 1 MiB at 66.3 GiB/s against 5.3 GiB/s for crc 3 even with its fastest slicing-by-16 table, about 12.5x, and level with libdeflate. Against crc's default single-table mode (0.516 GiB/s in crc 3.4's own figures on another machine) the gap is larger still. Small-input speed is not covered by that run.

**Why tier B:** Beyond crc32fast's own 1.0.0 table, an independent benchmark by a competing crate's author (crc-turbo-rs, December 2026, public criterion code, CPU stated) measures crc32fast and the current crc crate on the same machine.

## Use it when

- zip, gzip, PNG and other formats that need CRC-32/IEEE
- Checksumming large buffers on x86_64 or aarch64

## Skip it when

- You need CRC-32C (Castagnoli) or another polynomial: crc32fast computes CRC-32/IEEE only
- no_std builds, where runtime detection and so the SIMD paths are unavailable

## How it is fast

On x86 it folds the input with carry-less multiplication (PCLMULQDQ, or VPCLMULQDQ on 256- and 512-bit registers), processing many bytes per instruction instead of a table lookup per byte. On aarch64 it uses the hardware crc32 instructions with 3-way interleaving to hide latency. Hasher::new picks the implementation at runtime; the fallback still processes 16 bytes per iteration.

## What it costs

- unsafe SIMD intrinsics, fuzzed and run under AddressSanitizer in CI per the README

## Problems with the evidence

- The first-party table is from crc32fast 1.0.0; the newer AVX2/AVX-512 VPCLMULQDQ paths have no first-party numbers
- The baseline crc 1.8.1 is long superseded
- No CPU stated; the crc 3.x numbers come from a different machine
- An independent same-machine run in the crc-turbo-rs README (criterion, one core of an AWS c8a.large, AMD EPYC 9R45 Zen 5, 1 MiB of random data, December 2026) measured crc32fast 1.5 at 66.3 GiB/s on CRC-32/ISO-HDLC against 5.3 GiB/s for crc 3 with its fastest slicing-by-16 table, about 12.5x (derived from page data), level with libdeflate (66.1 GiB/s); it did not report crc32fast on small inputs.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> | [crc](https://crates.io/crates/crc) | 1.8.1   | n/a       | 4,926   | 207  |
>
> — [github.com/srijs/rust-crc32fast/blob/master/README.md](https://github.com/srijs/rust-crc32fast/blob/master/README.md)

> | crc32fast (this crate)              | 1.0.0   | baseline  | 683     | 1499 |
>
> — [github.com/srijs/rust-crc32fast/blob/master/README.md](https://github.com/srijs/rust-crc32fast/blob/master/README.md)

> | crc32fast (this crate)              | 1.0.0   | pclmulqdq | 140     | 7314 |
>
> — [github.com/srijs/rust-crc32fast/blob/master/README.md](https://github.com/srijs/rust-crc32fast/blob/master/README.md)

> with AMD Ryzen 7 3800X
>
> — [github.com/mrhooray/crc-rs/blob/master/README.md](https://github.com/mrhooray/crc-rs/blob/master/README.md)

> | 32    | 0.111   | 0.516    | 3.30    |
>
> — [github.com/mrhooray/crc-rs/blob/master/README.md](https://github.com/mrhooray/crc-rs/blob/master/README.md)

> is the default implementation, but this can be overridden
>
> — [github.com/mrhooray/crc-rs/blob/master/README.md](https://github.com/mrhooray/crc-rs/blob/master/README.md)

> one core of an AWS c8a.large (AMD EPYC 9R45, Zen 5, VPCLMULQDQ and AVX-512), on 1 MiB of random data. GiB/s:
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | Library | Lang | `unsafe` | CRC-16/IBM-3740 | CRC-32/BZIP2 | CRC-32/ISO-HDLC | CRC-32/ISCSI | CRC-64/NVME |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | [crc32fast](https://crates.io/crates/crc32fast) | Rust | yes | — | — | **66.3** | — | — |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | [crc](https://crates.io/crates/crc) (slicing-by-16) | Rust | none | 6.9 | 5.6 | 5.3 | 5.4 | 3.7 |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | [libdeflate](https://github.com/ebiggers/libdeflate) | C | — | — | — | **66.1** | — | — |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> static CRC_HDLC: Slice16<u32> = crc::Crc::<u32, crc::Table<16>>::new(&crc::CRC_32_ISO_HDLC);
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/benches/crc_bench.rs)

> ("crc32fast", "Crc32fast", |d| crc32fast::hash(d).into()),
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/benches/crc_bench.rs)

> crc32fast = "1.5"
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/Cargo.toml)

</details>
