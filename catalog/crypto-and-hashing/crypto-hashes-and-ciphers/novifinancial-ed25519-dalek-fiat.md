# ed25519-dalek-fiat (ed25519-dalek on the fiat-crypto backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `BSD-3-Clause` · 🔴 abandoned

> Fork of ed25519-dalek for the formally verified fiat-crypto backend; its '2x faster' README numbers are upstream's from 2018, and the fiat backend is 8-15% slower.

| | |
|---|---|
| **Beats** | Upstream ed25519-dalek with curve25519-dalek's u64 backend; the README's numbers compare against Go's agl/ed25519 |
| **Claimed result** | README (inherited ed25519-dalek v0.7.0 transcript): signing 15.630 us and verification 45.968 us vs Go agl/ed25519 48820 ns/op and 119701 ns/op, 'a rough average of 2x faster' and 'verification 2.5-3x faster'. Companion crate: the fiat_u64 backend is 8-15% slower than u64, e.g. signature verification 51.1 vs 46.1 µs |
| **Workload** | Ed25519 key generation, signing and single and batch signature verification |
| **Metric** | Time per operation (cargo bench / Criterion; Go testing benchmarks) |
| **Hardware** | Intel Skylake i9-7900X at 3.30 GHz without Turbo Boost (README transcript); not stated for the fiat table |
| **Measured** | 2021-02 |
| **Last commit** | 2021-10-11 |
| **Platforms** | Any (u32, u64, fiat and SIMD backends) |
| **Install** | cargo add ed25519-dalek-fiat |
| **Links** | [repository](https://github.com/novifinancial/ed25519-dalek-fiat) · [documentation](https://docs.rs/ed25519-dalek-fiat) · [benchmark](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/README.md) |

## Verdict

The README's 'a rough average of 2x faster' signing and '2.5-3x faster' verification come from a 2018 transcript of upstream ed25519-dalek 0.7.0 against Go's agl/ed25519, copied unchanged into this February 2021 fork. The fiat backend the fork exists for is slower: its companion crate measures it 8-15% behind dalek's u64 backend (verification 51.1 vs 46.1 µs), and the fork's default features still select u64_backend. Upstream curve25519-dalek now offers the same verified fiat backend as an option, so the fork has no performance or verification advantage left.

**Why tier C:** First-party numbers: an inherited cargo bench transcript with the CPU stated, and a Criterion table in the companion crate without hardware.

## Skip it when

- Always for new code: use ed25519-dalek 2.x, and select the fiat backend in curve25519-dalek with curve25519_dalek_backend="fiat" if you want verified arithmetic
- You are reading its README for performance numbers: they describe a different crate version and backend

## How it is fast

It isn't faster than upstream: the speed in the README is ed25519-dalek's own (64-bit limb arithmetic and an AVX2 path) against Go. The fiat backend swaps hand-written field arithmetic for code extracted from Coq proofs, trading some speed for verified correctness.

## What it costs

- The fiat backend is 5-15% slower per operation than the u64 backend in the companion crate's table

## Problems with the evidence

- The README benchmark predates the fork and measures ed25519-dalek 0.7.0 with the default backend
- The Go comparison is against agl/ed25519 from 2018
- The companion fiat table gives no hardware

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> This is a thin fork of the [`ed25519-dalek`][ed25519-dalek] project, and its main difference is replacing the
>
> — [github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d…](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/README.md)

> On an Intel Skylake i9-7900X running at 3.30 GHz, without TurboBoost, this code achieves
>
> — [github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d…](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/README.md)

> Compiling ed25519-dalek v0.7.0 (file:///home/isis/code/rust/ed25519-dalek)
>
> — [github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d…](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/README.md)

> Ed25519 signing                     time:   [15.617 us 15.630 us 15.647 us]     Ed25519 signature verification      time:   [45.930 us 45.968 us 46.011 us]
>
> — [github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d…](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/README.md)

> BenchmarkSigning           30000             48820 ns/op     BenchmarkVerification      10000            119701 ns/op
>
> — [github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d…](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/README.md)

> Making key generation and signing a rough average of 2x faster, and verification 2.5-3x faster depending on the availability of avx2.
>
> — [github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d…](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/README.md)

> default = ["std", "rand", "u64_backend"]
>
> — [github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d…](https://github.com/novifinancial/ed25519-dalek-fiat/blob/9801d84c4bfc601c2d0cc27e96cc97120d645475/Cargo.toml)

> The new `fiat_u64` backend incurs a 8-15% slowdown compared to the original `u64` backend, depending on the EdDSA operation.
>
> — [github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f15733…](https://github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f157339ac8f0ee6af0300a65e38522d/README.md)

> | Ed25519 signature verification           | 1.11&nbsp;&nbsp;&nbsp;51.1±0.26µs | 1.00&nbsp;&nbsp;&nbsp;46.1±0.29µs |
>
> — [github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f15733…](https://github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f157339ac8f0ee6af0300a65e38522d/README.md)

> | Ed25519 signing                          | 1.05&nbsp;&nbsp;&nbsp;18.9±0.09µs | 1.00&nbsp;&nbsp;&nbsp;18.0±0.07µs |
>
> — [github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f15733…](https://github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f157339ac8f0ee6af0300a65e38522d/README.md)

> | Ed25519 batch signature verification/64  | 1.15&nbsp;&nbsp;&nbsp;1590.2±44.34µs | 1.00&nbsp;&nbsp;&nbsp;1385.2±6.80µs |
>
> — [github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f15733…](https://github.com/novifinancial/curve25519-dalek-fiat/blob/abf54e941f157339ac8f0ee6af0300a65e38522d/README.md)

> | `fiat`            | Manual    | Formally verified field arithmetic from [fiat-crypto]    | `32` and `64`     |
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/curve25519-dalek/README.md)

</details>
