# crc-turbo-rs (every CRC up to 64 bits, SIMD-folded, safe Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `0BSD OR Apache-2.0` · 🟢 active

> Any CRC up to 64 bits at about 66 GiB/s: 10x to 18x the crc crate, level with crc32fast on CRC-32.

| | |
|---|---|
| **Beats** | The crc crate (slicing-by-16); crc32fast for CRC-32; crc-fast and libdeflate |
| **Claimed result** | 1 MiB, GiB/s: CRC-32/ISO-HDLC 66.2 vs crc 5.3 and crc32fast 66.3; CRC-64/NVME 66.3 vs crc 3.7; CRC-16/IBM-3740 66.3 vs crc 6.9. README: 10–18× faster than the crc crate. 64-byte inputs: 11.6 GiB/s vs crc-fast 4.2–4.8 and libdeflate 14.1 |
| **Workload** | CRC of 1 MiB (and 64 bytes) of random data for five catalogue algorithms on one core. |
| **Metric** | throughput (GiB/s) |
| **Hardware** | AWS c8a.large (AMD EPYC 9R45, Zen 5, VPCLMULQDQ and AVX-512) |
| **Measured** | 2026 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; SIMD on x86_64 and aarch64; no_std |
| **Install** | cargo add crc-turbo-rs |
| **Links** | [repository](https://tee-git.com/hacer-bark/crc-turbo) · [documentation](https://docs.rs/crc-turbo-rs) · [benchmark](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md) |

## Verdict

On 1 MiB it ran every algorithm at about 66 GiB/s against 3.7 to 6.9 GiB/s for the crc crate, 9.6x to 18x (derived from page data), matching the README's 10-18x. For CRC-32 specifically there is nothing to gain at that size over crc32fast or libdeflate, which hit the same ceiling; at 64 bytes it does 11.6 GiB/s, ahead of crc-fast but behind libdeflate's 14.1.

**Why tier C:** First-party; Criterion benches are in the repository and the instance type and CPU are stated, but not the compiler.

## Use it when

- CRC-8, CRC-16 or CRC-64 variants, or less common CRC-32 polynomials, where the crc crate's table method is the only portable option

## Skip it when

- Plain CRC-32 (zlib/gzip): crc32fast is already as fast on large inputs

## How it is fast

Carry-less-multiplication folding (VPCLMULQDQ/AVX-512 or PCLMUL/PMULL) for every width: an n-bit CRC by G is computed as a 64-bit CRC by G·x^(64−n), so one SIMD engine serves all 112 catalogue algorithms, with constants built at compile time.

## Problems with the evidence

- One cloud instance, compiler unstated
- Only 1 MiB and 64-byte sizes reported
- Crate first published November 2026

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> as fast as libdeflate's CRC-32 and 10–18× faster than the `crc` crate.
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> AWS c8a.large (AMD EPYC 9R45, Zen 5, VPCLMULQDQ and AVX-512), on 1 MiB of random data. GiB/s:
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | Library | Lang | `unsafe` | CRC-16/IBM-3740 | CRC-32/BZIP2 | CRC-32/ISO-HDLC | CRC-32/ISCSI | CRC-64/NVME |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | **crc-turbo-rs** | Rust | none | **66.3** | **66.3** | **66.2** | **66.3** | **66.3** |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | [crc32fast](https://crates.io/crates/crc32fast) | Rust | yes | — | — | **66.3** | — | — |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> | [crc](https://crates.io/crates/crc) (slicing-by-16) | Rust | none | 6.9 | 5.6 | 5.3 | 5.4 | 3.7 |
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> On 64-byte inputs, crc-turbo-rs does 11.6 GiB/s on every algorithm, `crc-fast` 4.2–4.8
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

> CRC-32/ISCSI) and libdeflate 14.1.
>
> — [tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be94032854…](https://tee-git.com/hacer-bark/crc-turbo/raw/commit/207c80cb7b3f6be9403285494dde0c1c0be6996e/README.md)

</details>
