# tiny-keccak (SHA-3, Keccak and KangarooTwelve)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `CC0-1.0` · 🔴 abandoned

> Unrolled portable Keccak whose README lead over RustCrypto's sha3 shrank from 2.3x (against the old rust-crypto crate) to within the error bars by 2017, and which has not been updated since 2020.

| | |
|---|---|
| **Beats** | RustCrypto sha3 (0.5.x when the README's current numbers were taken in 2017; the comparison crate was later bumped to 0.8.2 without new numbers); the 2016 numbers were against the SHA-3 in the old DaGenix rust-crypto crate |
| **Claimed result** | MacBook Pro (Mid 2015), 2,5 GHz Core i7, SHA3-256: 32 bytes 569 ns (+/- 204) vs 677 ns (+/- 113) for RustCrypto sha3; 4096 bytes 17,185 ns (+/- 4,575) vs 17,619 ns (+/- 4,174), 238 vs 232 MB/s. Same machine, earlier README, against rust-crypto: 698 vs 1,538 ns at 32 bytes and 20,772 vs 47,135 ns at 4096 bytes. Ratios: 1.19x and 1.03x against sha3, 2.2x and 2.3x against rust-crypto (derived from page data) |
| **Workload** | SHA3-256 of a 32-byte and a 4,096-byte buffer (bytes 0xFE), new hasher per iteration, Rust's built-in #[bench] harness |
| **Metric** | time |
| **Hardware** | MacBook Pro (Retina, 15-inch, Mid 2015), 2.5 GHz Intel Core i7, 16 GB DDR3 |
| **Toolchain** | Nightly Rust (#![feature(test)]); version and flags not stated |
| **Measured** | 2017-06 |
| **Last commit** | 2020-06-11 |
| **Platforms** | Any target (portable Rust, no_std); no SIMD or hardware SHA3 paths |
| **Install** | cargo add tiny-keccak --features sha3 (or keccak, k12, kmac and others) |
| **Links** | [repository](https://github.com/debris/tiny-keccak) · [documentation](https://docs.rs/tiny-keccak) · [benchmark](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md) |

## Verdict

The README's only numbers against RustCrypto's sha3 show SHA3-256 of 32 bytes in 569 vs 677 ns and of 4 KiB in 17,185 vs 17,619 ns, gaps smaller than the run's own error bars (±204 and ±4,575 ns). The 2.3x lead in the README's original 2016 table was against the long-abandoned rust-crypto crate. tiny-keccak has not changed since 2020, while sha3 now has runtime-detected ARMv8 SHA3 and SIMD backends, and alloy-primitives switched its default keccak256 from tiny-keccak to sha3 in January 2026.

**Why tier C:** First-party numbers with the machine stated and the benchmark code in the repository (nightly #[bench] tests), but no rustc version, a single run, and nothing newer than 2017.

## Use it when

- An existing dependency already pulls it in and you need KangarooTwelve, KMAC, cSHAKE, TupleHash or ParallelHash in one small no_std crate

## Skip it when

- Choosing a SHA-3 or keccak256 implementation for speed: no published number shows it beating current sha3, and sha3 has hardware SHA3 support on aarch64
- Ethereum keccak256 through alloy-primitives, which now defaults to sha3 and offers keccak-asm for assembly

## How it is fast

Keccak-f[1600] is written with the crunchy crate's unroll! macro, so all rounds and lane loops are unrolled with constant indices and no bounds checks. That was a large win over the 2016 rust-crypto code; RustCrypto's keccak crate has since done the same and added an ARMv8 SHA3-instruction backend (auto-detected on aarch64) and optional SIMD backends.

## What it costs

- Unmaintained: no commits since 2020
- Portable code only: no ARMv8 SHA3 instructions or SIMD backends
- Own Hasher trait, not the RustCrypto digest traits

## Problems with the evidence

- The README numbers were last changed on 2017-06-01, when the comparison crate depended on sha3 ^0.5.3; the later bump to sha3 0.8.2 did not come with new numbers
- Error bars on both sides overlap at both input sizes
- The 2016 baseline was the DaGenix rust-crypto crate, not RustCrypto's sha3
- No independent or recent comparison between tiny-keccak and sha3 was found

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked with [rust-crypto](https://github.com/RustCrypto) sha3 on:
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md)

> MacBook Pro (Retina, 15-inch, Mid 2015) 2,5 GHz Intel Core i7
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md)

> test rust_crypto_sha3_256_input_32_bytes   ... bench:         677 ns/iter (+/- 113) = 47 MB/s
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md)

> test rust_crypto_sha3_256_input_4096_bytes ... bench:      17,619 ns/iter (+/- 4,174) = 232 MB/s
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md)

> test tiny_keccak_sha3_256_input_32_bytes   ... bench:         569 ns/iter (+/- 204) = 56 MB/s
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md)

> test tiny_keccak_sha3_256_input_4096_bytes ... bench:      17,185 ns/iter (+/- 4,575) = 238 MB/s
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md)

> The `Keccak-f[1600]` permutation is fully unrolled; it's nearly as fast as the Keccak team's optimized permutation.
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/README.md)

> sha3 = "^0.5.3"
>
> — [github.com/debris/tiny-keccak/blob/e4848bba6432d1f2be56d5dd16691cff…](https://github.com/debris/tiny-keccak/blob/e4848bba6432d1f2be56d5dd16691cffaa964390/comparison/Cargo.toml)

> sha3 = "0.8.2"
>
> — [github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843f…](https://github.com/debris/tiny-keccak/blob/f0fa14629021cdffe1041eee7261843fb05bb373/comparison/Cargo.toml)

> Benchmarked with [rust-crypto](https://github.com/DaGenix/rust-crypto) sha3 on:
>
> — [github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f472…](https://github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f4725d517271/README.md)

> test rust_crypto_sha3_256_input_32_bytes   ... bench:       1,538 ns/iter (+/- 180) = 20 MB/s
>
> — [github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f472…](https://github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f4725d517271/README.md)

> test rust_crypto_sha3_256_input_4096_bytes ... bench:      47,135 ns/iter (+/- 8,707) = 86 MB/s
>
> — [github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f472…](https://github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f4725d517271/README.md)

> test tiny_keccak_sha3_256_input_32_bytes   ... bench:         698 ns/iter (+/- 113) = 45 MB/s
>
> — [github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f472…](https://github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f4725d517271/README.md)

> test tiny_keccak_sha3_256_input_4096_bytes ... bench:      20,772 ns/iter (+/- 2,692) = 197 MB/s
>
> — [github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f472…](https://github.com/debris/tiny-keccak/blob/0a6aa997a589caff8339d4c20c74f4725d517271/README.md)

> AArch64 ASM backend is re-implemented using intrinsics (note that it's still   enabled by default on AArch64 targets behind target feature auto-detection)
>
> — [github.com/RustCrypto/sponges/blob/ae480398120a0e753048dcf03dfeb2f6…](https://github.com/RustCrypto/sponges/blob/ae480398120a0e753048dcf03dfeb2f6882c15aa/keccak/CHANGELOG.md)

> `keccak_backend` configuration parameter with `aarch64_sha3`, `simd128`,   `simd256`, `simd512`, and `soft` values
>
> — [github.com/RustCrypto/sponges/blob/ae480398120a0e753048dcf03dfeb2f6…](https://github.com/RustCrypto/sponges/blob/ae480398120a0e753048dcf03dfeb2f6882c15aa/keccak/CHANGELOG.md)

> [primitives] Switch default keccak to sha3
>
> — [github.com/alloy-rs/core/blob/9915ff24e26ec2d72c9fcf06cce446dc09fce…](https://github.com/alloy-rs/core/blob/9915ff24e26ec2d72c9fcf06cce446dc09fce62e/CHANGELOG.md)

> ## [1.5.3](https://github.com/alloy-rs/core/releases/tag/v1.5.3) - 2026-01-27
>
> — [github.com/alloy-rs/core/blob/9915ff24e26ec2d72c9fcf06cce446dc09fce…](https://github.com/alloy-rs/core/blob/9915ff24e26ec2d72c9fcf06cce446dc09fce62e/CHANGELOG.md)

</details>
