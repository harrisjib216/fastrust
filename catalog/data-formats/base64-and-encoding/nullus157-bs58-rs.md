# bs58 (Base58 codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> The most-used Rust Base58 codec: about 2.4x faster than the base58 crate at decoding and 10-40x faster than rust-base58, by its 2016 README; newer crates now beat it.

| | |
|---|---|
| **Beats** | The base58 crate (0.1) and rust-base58 (0.0.4) |
| **Claimed result** | Against base58: "about 2.4x as fast when decoding 32 bytes", encoding "about 3% slower when encoding 32 bytes". Against rust-base58: "over ten times as fast when decoding 32 bytes, almost 40 times as fast when encoding 32 bytes". |
| **Workload** | Encoding and decoding a 32-byte value (the README figures; the bench suite also covers other sizes). |
| **Metric** | time |
| **Measured** | 2016-11 |
| **Last commit** | 2024-03-19 |
| **Platforms** | Any target; no_std with optional alloc; Bitcoin, Monero, Ripple, Flickr and custom alphabets; optional Base58Check |
| **Install** | cargo add bs58 |
| **Links** | [repository](https://github.com/Nullus157/bs58-rs) · [documentation](https://docs.rs/bs58) · [benchmark](https://github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83efd6352a0/README.md) |

## Verdict

The claim holds against the two crates it names: about 2.4x faster decoding than base58 with encoding about 3% slower, and 10x to 40x faster than rust-base58, from the bench suite in the repository. But the numbers date from 2016 and are given only as rounded ratios, and bs58 is no longer the fast option: five8 and base58-turbo, which have their own entries, measure bs58 several times slower than themselves.

**Why tier B:** Besides the 2016 first-party ratios, the author of the competing base58-turbo published raw criterion logs timing bs58 0.5.1 against base58 0.2.0 at the README's 32-byte size and others, with the machine stated and the bench code public; rust-base58 has not been measured independently.

## Use it when

- You need a maintained, general-purpose Base58 or Base58Check codec with configurable alphabets and no_std support

## Skip it when

- Base58 throughput matters, for example encoding or decoding many 32- and 64-byte keys: five8 and base58-turbo measure several times faster

## How it is fast

A straightforward big-number base conversion over a byte buffer (repeated multiply-and-carry by 58 or 256) with a precomputed decode table, writing into caller-provided buffers, rather than going through a general bignum type as rust-base58 did.

## What it costs

- The conversion is quadratic in input length, as Base58 inherently is without fixed-size specialisation

## Problems with the evidence

- The ratios come from 2016 against crates (base58 0.1, rust-base58 0.0.4) that are themselves long unmaintained
- No raw numbers, hardware or toolchain are published
- An independent criterion run published by the author of the competing base58-turbo (a 2026 results log deleted in base58-turbo 0.4.0 in September; AWS c8a.large, AMD EPYC 9R45) puts bs58 0.5.1 ahead of base58 0.2.0 at 32 bytes, 300.71 vs 549.80 ns decoding (1.8x) and 697.21 vs 767.96 ns encoding, but behind it at 128 bytes (4.9243 vs 2.0742 µs decoding); bs58 was timed through its zero-allocation API while base58 has to allocate, and five8 encoded 32 bytes in 34.738 ns (ratios derived from page data).

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> Compared to [`base58`][] this is significantly faster at decoding (about 2.4x as fast when decoding 32 bytes), almost the same speed for encoding (about 3% slower when encoding 32 bytes), doesn't have the 128 byte limitation and supports a configurable alphabet.
>
> — [github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83ef…](https://github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83efd6352a0/README.md)

> Compared to [`rust-base58`][] this is massively faster (over ten times as fast when decoding 32 bytes, almost 40 times as fast when encoding 32 bytes), has no external dependencies and supports a configurable alphabet.
>
> — [github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83ef…](https://github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83efd6352a0/README.md)

> base58 = "0.1.0" rust-base58 = "0.0.4"
>
> — [github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83ef…](https://github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83efd6352a0/Cargo.toml)

> Benchmarking Base58_Performances/Encode/base58/32   time:   [767.79 ns 767.96 ns 768.10 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/bs58/32   time:   [697.09 ns 697.21 ns 697.32 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/32   time:   [300.19 ns 300.71 ns 301.07 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/base58/32   time:   [549.73 ns 549.80 ns 549.86 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/128   time:   [4.9240 µs 4.9243 µs 4.9248 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/base58/128   time:   [2.0737 µs 2.0742 µs 2.0747 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/five8/32   time:   [34.731 ns 34.738 ns 34.748 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> name = "base58" version = "0.2.0"
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/Cargo.lock)

> // 3. base58 -- allocating only, no zero-copy API exists
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/encoding_bench.rs)

</details>
