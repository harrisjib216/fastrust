# highwayhash (bindings to Google's C++ HighwayHash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust bindings to C++` · `Apache-2.0` · 🔴 abandoned

> Early-stage nightly-only bindings to Google's C++ SipHash, SipHash-1-3 and HighwayHash; the speed claims are upstream's, unmeasured here.

| | |
|---|---|
| **Beats** | SipHash (the SUPERCOP reference implementation; std's DefaultHasher uses SipHash-1-3) |
| **Claimed result** | README: siphash 'about 2 times faster than the reference implementation'; highwayhash64 'about 5 times faster than siphash' (upstream claims, not measured by the crate) |
| **Workload** | Not stated |
| **Metric** | Hashing speed (not specified) |
| **Last commit** | 2017-09-24 |
| **Platforms** | Unix (tested on Linux only); needs nightly Rust, make and a C++ compiler |
| **Install** | cargo add highwayhash |
| **Links** | [repository](https://github.com/vks/highwayhash-rs) · [documentation](https://docs.rs/highwayhash) · [benchmark](https://github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c624238724dc6088/README.md) |

## Verdict

The README repeats Google's own figures, a SipHash 'about 2 times faster' than the reference and highwayhash64 'about 5 times faster' than that, with no measurement, machine or data from this crate. The bindings wrap a 2017 snapshot of the C++ library, need nightly Rust, make and a C++ compiler, and were last touched in 2017; the catalog's highway-rs entry covers a maintained pure-Rust HighwayHash with current measurements.

**Why tier D:** Directional claims restated from the upstream project, with no benchmark, data or hardware in the crate.

## Use it when

- Reproducing results against the 2017 C++ HighwayHash on Linux

## Skip it when

- New code: the highway crate is a maintained pure-Rust HighwayHash
- Stable Rust or non-Unix targets
- Builds without a C++ toolchain

## How it is fast

HighwayHash mixes four 64-bit lanes per round with AVX2 (or SSE4.1) multiplies and permutations, processing 32 bytes per update instead of SipHash's 8.

## What it costs

- C++ build dependency through make
- Needs -C target-cpu flags to use the AVX2 or SSE4.1 paths

## Problems with the evidence

- No numbers from the crate itself
- Cargo.toml says Apache-2.0 while the README says Apache-2.0 or MIT
- Bindings described as early-state by the author

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Rust Bindings to AVX2-optimized SIP-like hash functions. This crate offers bindings to three hash functions implemented in C++
>
> — [github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c6242387…](https://github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c624238724dc6088/README.md)

> `siphash`: A portable implementation of the SIP hash function, that is about 2 times faster than the [reference
>
> — [github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c6242387…](https://github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c624238724dc6088/README.md)

> `highwayhash64`: A new hash that mixes the inputs using AVX2 instructions. It is about 5 times faster than `siphash`.
>
> — [github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c6242387…](https://github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c624238724dc6088/README.md)

> The bindings are in an early state. They currently should work on Unix, but are only tested on Linux.
>
> — [github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c6242387…](https://github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c624238724dc6088/README.md)

> A nightly Rust compiler is required.
>
> — [github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c6242387…](https://github.com/vks/highwayhash-rs/blob/b0c85eb0553db0dd0f6374a3c624238724dc6088/README.md)

</details>
