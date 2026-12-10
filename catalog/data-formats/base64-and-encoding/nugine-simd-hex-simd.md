# hex-simd

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SIMD hex encoder/decoder measured 18x-23x faster than the hex crate on 1-4 KiB inputs by its author.

| | |
|---|---|
| **Beats** | hex 0.4 (hex::encode / hex::decode) |
| **Claimed result** | encode 14.389 vs 0.793 GiB/s at 4096 bytes (18x), 3.711 vs 0.607 GiB/s at 16 bytes (6.1x); decode 15.283 vs 0.660 GiB/s at 1024 bytes (23x), 3.425 vs 0.602 GiB/s at 16 bytes (5.7x) (ratios derived from page data) |
| **Workload** | Hex encode and decode of 16-byte to 4 KiB buffers with runtime-detected SIMD vs hex's scalar code. |
| **Metric** | throughput |
| **Measured** | 2023-04-02 |
| **Adoption** | 269 stars |
| **Last commit** | 2026-08-30 |
| **Platforms** | runtime-dispatched SIMD on x86/x86_64, aarch64 and wasm; scalar fallback |
| **Install** | cargo add hex-simd |
| **Links** | [repository](https://github.com/Nugine/simd) · [documentation](https://docs.rs/hex-simd) · [benchmark](https://github.com/Nugine/simd/issues/25#issuecomment-1330770545) |

## Verdict

The dashboard shows hex-simd 18x faster at encoding (4 KiB) and 23x faster at decoding (1 KiB) than the hex crate, and about 6x faster at 16 bytes. hex 0.4.3 has not had a release since 2021, so the gap to the default still stands; const-hex's separate benchmark also shows hex an order of magnitude behind SIMD hex crates.

**Why tier B:** First-party CI dashboard with public benchmark code but no CPU or toolchain, plus an independent criterion run by the author of the competing hex-turbo crate that measures hex-simd 0.8 against hex 0.4 on a stated machine (AWS c8a.large, AMD EPYC 9R45).

## Use it when

- Encoding or decoding hex in bulk (hashes, binary dumps) where hex 0.4 is a hotspot
- You also want SIMD check-only validation

## Skip it when

- You want a crate with recent releases: last hex-simd release is 0.8.0 (2022-12-28)
- You prefer a drop-in API for hex: const-hex mirrors hex's API

## How it is fast

Processes whole SIMD registers of input per step, with kernels chosen at runtime; decoding and validation follow the vectorized hex-parsing approach in Wojciech Muła's article cited in the README.

## What it costs

- The README says the project relies heavily on unsafe code

## Problems with the evidence

- First-party numbers from 2023-04 with no hardware stated
- hex/fallback decode at 4096 bytes (0.293 GiB/s) is lower than at 1024 bytes, which suggests noise in that cell
- faster-hex in this dashboard is pre-1.0; faster-hex 1.0 (2026-09) was rewritten
- The author of the competing hex-turbo crate measured hex-simd 0.8 against hex 0.4 at 64 KiB on an AWS c8a.large (AMD EPYC 9R45, criterion, figures from hex-turbo 0.3.0, published in 2026): 54.1 against 2.2 GiB/s encoding and 35.5 against 0.3 GiB/s decoding, a wider gap than the first-party dashboard, with hex-turbo itself ahead of hex-simd

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> #### hex-encode (GiB/s)
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | | 16 | 32 | 64 | 256 | 1024 | 4096 |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | hex-simd/auto          | **3.711** | **5.933** | **9.704** | **14.595** | **14.226** | **14.389** |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | hex/fallback           | 0.607     | 0.753     | 0.773     | 0.767      | 0.787      | 0.793      |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | hex-simd/auto          | **3.425** | **5.937** | **9.097** | **12.775** | **15.283** | **15.543** |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | hex/fallback           | 0.602     | 0.617     | 0.644     | 0.656      | 0.660      | 0.293      |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> 2023-04-02 01:53:54+00:00
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> This project relies heavily on unsafe code.
>
> — [github.com/Nugine/simd](https://github.com/Nugine/simd)

> every library on the same core, writing lowercase into a preallocated buffer.
>
> — [static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html](https://static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html)

> 64 KiB, in GiB/s, on c8a.large (AMD EPYC 9R45, Zen 5)
>
> — [static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html](https://static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html)

> hex-simd Rust none published 54.1 / 35.5
>
> — [static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html](https://static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html)

> hex Rust no unsafe 2.2 / 0.3
>
> — [static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html](https://static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html)

> Measured on 0.3.0, before the kernels moved to safe code.
>
> — [static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html](https://static.crates.io/readmes/hex-turbo/hex-turbo-0.4.2.html)

> hex-simd = "0.8"
>
> — [docs.rs/crate/hex-turbo/0.4.2/source/Cargo.toml.orig](https://docs.rs/crate/hex-turbo/0.4.2/source/Cargo.toml.orig)

> hex = "0.4"
>
> — [docs.rs/crate/hex-turbo/0.4.2/source/Cargo.toml.orig](https://docs.rs/crate/hex-turbo/0.4.2/source/Cargo.toml.orig)

</details>
