# base58-turbo

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `0BSD OR Apache-2.0` · 🟢 active

> Safe-Rust base58 codec for any length and alphabet that takes ~80-95% less time per operation than bs58 (about 5x-20x) on 16-128 byte inputs in its own benchmark.

| | |
|---|---|
| **Beats** | bs58 0.5.1 (bs58-rs, the most-used base58 crate, last released March 2024) with its default Bitcoin alphabet, encoding and decoding into preallocated buffers |
| **Claimed result** | base58-turbo README, AWS c8a.large (AMD EPYC 9R45), time per operation saved against bs58: encode ~85% at 16 B and ~95% at 32, 64 and 128 B; decode ~80% at 16 B, ~85% at 32 B, ~90% at 64 B and ~95% at 128 B. base58-turbo throughput: encode 528, 663, 757 and 365 MiB/s and decode 890, 868, 1,011 and 958 MiB/s at 16, 32, 64 and 128 B. bs58 0.5.1 in the project's earlier c8a.large log: encode 172.95 ns, 697.21 ns, 3.0208 µs and 12.756 µs, decode 91.556 ns, 300.71 ns, 1.1685 µs and 4.9243 µs at the same sizes. Ratios: the README's percentages are about 5x to 20x less time, and its throughputs against the logged bs58 times give 6.0x, 15.1x, 37.5x and 38.1x for encoding and 5.3x, 8.6x, 19.4x and 38.6x for decoding (derived from page data) |
| **Workload** | Criterion loops over one random input per size (16, 32, 48, 64 and 128 bytes), Bitcoin alphabet. base58-turbo and bs58 both write into a buffer allocated once outside the timed loop (encode_into and bs58's onto/into); the base58 crate, which has no such API, is marked as allocating. |
| **Metric** | throughput |
| **Hardware** | AWS c8a.large (AMD EPYC 9R45, Zen 5) |
| **Toolchain** | criterion 0.8; RUSTFLAGS="-C target-cpu=native" in the README's reproduction command; rustc not stated (MSRV 1.87); Cargo.lock pins bs58 0.5.1 and five8 1.0.0 |
| **Measured** | 2026-11-26 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any target: safe scalar Rust with no SIMD intrinsics or runtime dispatch; no_std with the _into APIs; MSRV 1.87 |
| **Install** | cargo add base58-turbo |
| **Links** | [repository](https://tee-git.com/hacer-bark/base58-turbo) · [documentation](https://docs.rs/base58-turbo) · [benchmark](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md) |

## Verdict

The README says base58-turbo takes ~80% to ~95% less time per operation than bs58 from 16 to 128 bytes, roughly 5x to 20x, and says those figures are rounded in bs58's favor. The project's earlier raw log of bs58 on the same instance type bears that out: against those bs58 times the README's throughputs work out to 6x-38x for encoding and 5x-39x for decoding. Both numbers come from the author, and base58-turbo is a young 0.x crate.

**Why tier C:** First-party criterion benchmarks with public code, a lockfile and a named AWS instance; the rustc version is not stated, and the README gives rounded percentages rather than bs58's own times.

## Use it when

- You encode or decode many short base58 strings (addresses, keys, hashes, signatures) of varying length, where bs58 costs hundreds of nanoseconds to microseconds each
- You need Monero's block-chunked base58, Ripple or Flickr alphabets, or a custom alphabet at the same speed
- The crate must be #![forbid(unsafe_code)] or no_std

## Skip it when

- Your inputs are exactly 32 or 64 bytes and encoding speed is what matters: the same README measured five8 ~10% faster at encoding 32 bytes
- You need Base58Check (checksummed) encoding, which bs58 provides and base58-turbo does not
- The data is secret: the README says it is not constant-time and does not zero its stack scratch
- You want a stable 1.x API: 0.4.0 removed public modules and features

## How it is fast

Instead of bs58's loop, which for every input byte carries through the whole partial result with a divide by 58 per digit, base58-turbo converts through large radix digits: inputs under 64 bytes are read as big-endian 32-bit words and matrix-multiplied by precomputed weight tables into base 58^4 digits, 64-byte blocks go to base 58^5 digits, and each digit is written as characters through a 58-squared lookup table. Decoding reads characters through tables that fold in each position's weight, so a group of four characters is one sum that doubles as the validity check, and short payloads use a weight-matrix path specialized per length. The code is shaped so the compiler drops bounds checks and auto-vectorizes the multiply-adds, with no unsafe code.

## What it costs

- About 11 KB of lookup tables per alphabet, shared through static engines since 0.4.0
- No unsafe code, so no explicit SIMD: the speed depends on the compiler vectorizing the multiply-adds
- The no-allocation _into APIs stop at 1024 bytes of binary data (2048 characters to decode) and return InputTooBig; the allocating encode and decode fall back to heap scratch

## Problems with the evidence

- First-party benchmark with one random input per size; the README gives only rounded percentages for bs58, not its times
- The README's percentages are reductions in time per operation, so '~95% faster' means about 20x, not 1.95x; read as throughput gains they understate the gap
- The bs58 times come from an earlier results file (benches/results/c8a-large-latest.txt) that 0.4.0 deleted; the ratios pair them with the current README's base58-turbo throughputs, so they mix two runs
- The README's decode column dates from 0.4.0 (2026-09-26) and its encode column from 0.4.1 (2026-11-26); 0.4.3's changelog reports encoding 13-23% faster at 16, 32 and 48 bytes, which the table does not include
- The earlier log recorded base58-turbo decoding at 1.57 GiB/s at 16 B; 0.4.2 cut the headline claim to ~1 GiB/s to match the benchmarks, so the README now reports less than that log
- Measured with target-cpu=native on Zen 5; the README gives no numbers for a default build or another CPU

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> `cargo bench` on an AWS `c8a.large` (AMD EPYC 9R45, Zen 5). Throughput is the median; the "faster" figures compare time per operation and are rounded in the competitor's favor.
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> | Payload | Encode | vs `bs58` | vs `five8` | Decode | vs `bs58` | vs `five8` | | :---: | ---: | ---: | ---: | ---: | ---: | ---: | | 16 B | 528 MiB/s | ~85% | — | 890 MiB/s | ~80% | — | | 32 B | 663 MiB/s | ~95% | ~10% slower | 868 MiB/s | ~85% | ~25% | | 64 B | 757 MiB/s | ~95% | ~10% | 1,011 MiB/s | ~90% | ~55% | | 128 B | 365 MiB/s | ~95% | — | 958 MiB/s | ~95% | — |
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> * **Fast.** 80–95% faster than `bs58` and `base58` at every payload size, and faster than   `five8` on decode.
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> RUSTFLAGS="-C target-cpu=native" BENCH_TARGET=all cargo bench
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> **Not constant-time.** Running time depends on the data, and stack scratch isn't zeroed.
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> name = "bs58" version = "0.5.1"
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/Cargo.lock)

> // 2. bs58 (zero-allocation via `onto`, default Bitcoin alphabet)
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/benches/encoding_bench.rs)

> Benchmarking Base58_Performances/Encode/bs58/16   time:   [172.92 ns 172.95 ns 172.98 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/bs58/32   time:   [697.09 ns 697.21 ns 697.32 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/bs58/64   time:   [3.0205 µs 3.0208 µs 3.0210 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/bs58/128   time:   [12.755 µs 12.756 µs 12.757 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/16   time:   [91.405 ns 91.556 ns 91.757 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/32   time:   [300.19 ns 300.71 ns 301.07 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/64   time:   [1.1684 µs 1.1685 µs 1.1686 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/128   time:   [4.9240 µs 4.9243 µs 4.9248 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/Turbo/16   time:   [13.023 ns 13.070 ns 13.107 ns]   thrpt:  [1.5632 GiB/s 1.5677 GiB/s 1.5733 GiB/s]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Measured 13–23% faster at 16, 32 and 48 bytes; 64 bytes and up are unchanged.
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/CHANGELOG.md)

> - The headline speed claim now matches the benchmarks: ~1 GiB/s decode, with   only the `xmr` module past 1.4 GiB/s.
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/CHANGELOG.md)

> //! Characters are read through `Config::lut_58_pow`, which folds the positional //! weight into the lookup: a group of four characters is a plain sum of four //! entries, and that sum doubles as the validity check (see `BAD_DIGIT`).
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/src/decode.rs)

</details>
