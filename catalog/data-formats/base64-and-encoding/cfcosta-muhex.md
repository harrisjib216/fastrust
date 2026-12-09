# muhex (SIMD hex encoding, against the hex crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (nightly)` · `MIT OR Apache-2.0` · 🟢 active

> Nightly-only SIMD hex encoder/decoder: 100-200x faster than the hex crate on large buffers and 1.2-7.8x faster than faster-hex.

| | |
|---|---|
| **Beats** | hex 0.4.3 (and faster-hex 0.10.0 alongside), all built with target-cpu=native |
| **Claimed result** | Ryzen 7950X3D, target-cpu=native: encode 1MB 34.69 GiB/s vs hex 335.45 MiB/s (105.91x) vs faster-hex 23.69 GiB/s (1.46x); decode 1MB 38.06 GiB/s vs 191.01 MiB/s (204.05x) vs 9.09 GiB/s (4.19x); decode 1 byte 368.61 MiB/s vs hex 404.46 MiB/s (0.91x) |
| **Workload** | Encoding and decoding buffers from 1 byte to 1 MB, aligned and unaligned |
| **Metric** | throughput (Criterion mean) |
| **Hardware** | AMD Ryzen 7950X3D, 128 GB DDR5 |
| **Toolchain** | Nightly Rust; RUSTFLAGS="-C target-cpu=native -C target-feature=+avx2,+avx,+sse2" |
| **Last commit** | 2026-05-15 |
| **Platforms** | Nightly Rust only (std::simd); x86 SSE/AVX2/AVX-512 paths |
| **Install** | cargo +nightly add muhex |
| **Links** | [repository](https://github.com/cfcosta/muhex) · [documentation](https://docs.rs/muhex) · [benchmark](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/BENCHMARKS.md) |

## Verdict

With every crate compiled for the same native CPU, muhex encoded 1 MB at 34.69 GiB/s against hex's 335.45 MiB/s (105.91x) and decoded at 38.06 GiB/s against 191.01 MiB/s (204.05x); against faster-hex, the SIMD crate people switch to, it was 1.25-4.0x faster on encode and 1.5-7.8x on decode. Against hex the gain shrinks to 1.4-2.7x for inputs under 8 bytes, and decoding a single byte is slightly slower. It requires nightly Rust.

**Why tier A:** First-party, but the Criterion bench, exact RUSTFLAGS and command, the machine and the competitor versions (pinned in Cargo.toml) are all given, and the tables are generated from Criterion's estimates.

## Use it when

- Hex-encoding or decoding large buffers (hashes in bulk, binary dumps) on a nightly toolchain

## Skip it when

- Stable-only builds: it requires nightly
- Hex strings of a few bytes, where the gain is small

## How it is fast

It processes 16-64 bytes per step with explicit SIMD (std::simd on nightly, plus SSE/AVX2/AVX-512 shuffle intrinsics), turning nibbles into ASCII with byte-shuffle lookup tables instead of hex's per-byte table lookups and iterator chain.

## What it costs

- Nightly toolchain dependency

## Problems with the evidence

- All crates built with target-cpu=native on one machine
- Requires nightly Rust

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> * Command: `RUSTFLAGS="-C target-cpu=native -C target-feature=+avx2,+avx,+sse2" cargo bench --all-features` * Machine: Ryzen 7950X3D 128GB DDR5 RAM
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/README.md)

> `muhex` requires a nightly version of the Rust compiler.
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/README.md)

> | `1MB_aligned` | 335.45 MiB/s | **34.69 GiB/s** | 23.69 GiB/s | 105.91x | 1.46x | | `1KB_aligned` | 345.07 MiB/s | **18.05 GiB/s** | 14.48 GiB/s | 53.58x | 1.25x |
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/BENCHMARKS.md)

> | `63B_unaligned` | 299.89 MiB/s | **6.41 GiB/s** | 1.60 GiB/s | 21.89x | 4.00x |
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/BENCHMARKS.md)

> | `1MB_aligned` | 191.01 MiB/s | **38.06 GiB/s** | 9.09 GiB/s | 204.05x | 4.19x |
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/BENCHMARKS.md)

> | `63B_unaligned` | 815.45 MiB/s | **21.45 GiB/s** | 2.76 GiB/s | 26.93x | 7.77x |
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/BENCHMARKS.md)

> | `1B_minimal` | **404.46 MiB/s** | 368.61 MiB/s | 244.05 MiB/s | 0.91x | 1.51x |
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/BENCHMARKS.md)

> faster-hex = { version = "0.10.0", features = ["serde"] } hex = "0.4.3"
>
> — [github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864…](https://github.com/cfcosta/muhex/blob/4dc2faed45afdb33ff380bf5d486c42676864929/Cargo.toml)

</details>
