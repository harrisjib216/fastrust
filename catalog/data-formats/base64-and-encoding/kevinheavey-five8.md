# five8 (base58 for 32- and 64-byte arrays)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Firedancer's base58 algorithm for 32- and 64-byte arrays: 6.5-8.8x faster decoding and 9.6-27x faster encoding than bs58 in its own benchmark.

| | |
|---|---|
| **Beats** | bs58 0.4.0 (bs58-rs) encoding into a reused String and decoding into a fixed array; bs58 0.5.1 (March 2024) is current and keeps the same byte-at-a-time base conversion |
| **Claimed result** | five8 README, AVX2 enabled (target-cpu=native), five8 vs fd_bs58 vs bs58-rs: decode_32 36 vs 88 vs 291 ns, decode_64 124 vs 203 vs 1092 ns, encode_32 55 vs 96 vs 682 ns, encode_64 102 vs 209 vs 2781 ns. Default RUSTFLAGS: decode_32 49 vs 107 vs 320 ns, decode_64 162 vs 246 vs 1176 ns, encode_32 86 vs 98 vs 824 ns, encode_64 179 vs 219 vs 3370 ns. fd_bs58 README, AMD Ryzen 7 3700X, bs58 vs fd_bs58: encode_32 999.66 vs 112.58 ns, encode_64 3842.3 vs 289.57 ns, decode_32 368.21 vs 91.168 ns, decode_64 1345.4 vs 235.62 ns. base58-turbo README, AMD EPYC 9R45: base58-turbo encodes 32 B ~10% slower than five8 and ~95% faster than bs58; decodes 32 B ~25% and 64 B ~55% faster than five8. Ratios: five8 8.1x, 8.8x, 12.4x and 27.3x faster than bs58 with AVX2, 6.5x, 7.3x, 9.6x and 18.8x without (derived from page data) |
| **Workload** | Criterion loops over one fixed input each: a 32-byte public key (44 base58 characters) and a 64-byte value with two leading zero bytes (88 characters), encoded and decoded once per iteration. bs58 encodes into a reused String with capacity and decodes into a fixed array, so neither side allocates. |
| **Metric** | time |
| **Hardware** | A laptop with AVX2 (model not stated); AMD Ryzen 7 3700X for fd_bs58's run; AWS c8a.large (AMD EPYC 9R45) for base58-turbo's |
| **Toolchain** | criterion 0.4; rustc not stated; RUSTFLAGS='-C target-cpu=native' for the AVX2 table, default flags for the other; bs58 0.4.0 |
| **Measured** | 2024-07-29 |
| **Last commit** | 2025-07-12 |
| **Platforms** | Any target; the AVX2 kernels are compiled in only when the build enables AVX2 (no runtime detection); no_std; MSRV 1.81 |
| **Install** | cargo add five8 |
| **Links** | [repository](https://github.com/kevinheavey/five8) · [documentation](https://docs.rs/five8) · [benchmark](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/crates/five8/README.md) |

## Verdict

five8's own table has it 6.5x to 8.8x faster than bs58 at decoding and 9.6x to 27x faster at encoding 32- and 64-byte keys and signatures, with or without AVX2. Two independent runs agree on the size of bs58's gap: fd_bs58, an earlier port of the same Firedancer algorithm, measured bs58 4x to 13x slower than itself, and base58-turbo's author measured five8 directly on an EPYC 9R45. five8 only handles those two sizes, and base58-turbo now decodes them faster.

**Why tier B:** Besides five8's own criterion numbers (a laptop described only as having AVX2, no rustc version or lockfile), the author of the competing base58-turbo crate committed raw criterion output measuring five8 1.0.0 directly against bs58 0.5.1 on a stated AWS EPYC 9R45 with a lockfile, and fd_bs58's author measured the same algorithm family against bs58.

## Use it when

- You encode or decode many 32-byte public keys or hashes and 64-byte signatures, as Solana tooling does
- Builds can enable AVX2 (target-cpu=native or x86-64-v3) for the larger gains; the scalar path was still 6.5x to 18.8x faster than bs58

## Skip it when

- Inputs are any other length: five8 only has encode_32, encode_64, decode_32 and decode_64
- You need another alphabet or Base58Check: five8 has the Bitcoin alphabet only, bs58 supports both
- Decoding speed is the goal: base58-turbo, in safe Rust and for any length, measured 25% to 55% faster than five8 at decoding

## How it is fast

A Rust port of Firedancer's fd_base58. Because the input length is fixed, the bytes are read as 32-bit limbs and converted to an intermediate base-58^5 form with precomputed tables, a short fixed series of multiply-adds, instead of bs58's general big-number loop that divides the whole output by 58 for every input byte. With AVX2 enabled at compile time, the intermediate-to-digit conversion, the alphabet lookup and leading-zero counting run on 256-bit vectors.

## What it costs

- Heavy unsafe code (unchecked indexing and AVX2 intrinsics), property-tested against bs58
- Fixed-size API: callers handle other lengths with a second crate

## Problems with the evidence

- First-party benchmark on an unnamed laptop with one input per size, published in July 2024; not rerun for 1.0 (July 2025)
- The comparison uses bs58 0.4.0; bs58 0.5.x changed the buffer APIs but not the conversion loop, so the gap should carry over, though it was not measured
- The 'AVX2 enabled' row needs target-cpu=native or similar, since five8 selects its AVX2 code with cfg(target_feature) at compile time
- base58-turbo's README gives only rounded percentages, but its committed raw criterion output has exact five8 and bs58 timings; it comes from a competing crate
- base58-turbo's committed raw criterion output (AWS c8a.large, AMD EPYC 9R45, five8 1.0.0 and bs58 0.5.1 from its lockfile) measures five8 directly against bs58: encode 32 B 34.738 vs 697.21 ns and 64 B 53.749 ns vs 3.0208 µs, decode 32 B 37.361 vs 300.71 ns and 64 B 70.721 ns vs 1.1685 µs, so five8 is about 20x, 56x, 8.0x and 16.5x faster (derived from page data), a wider gap than five8's own table and on its 1.0 release.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> These benchmarks were run on a laptop with AVX2 support.
>
> — [github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a…](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/crates/five8/README.md)

> ### AVX2 enabled (`RUSTFLAGS='-C target-cpu-native`)  | Benchmark | five8   | [Lou-Kamades/fd_bs58][1] | [bs58-rs][2] | | --------- | ------- | ------------------------ | ------------ | | decode_32 | 36 ns   | 88 ns                    | 291 ns       | | decode_64 | 124 ns  | 203 ns                   | 1092 ns      | | encode_32 | 55 ns   | 96 ns                    | 682 ns       | | encode_64 | 10…
>
> — [github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a…](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/crates/five8/README.md)

> ### AVX2 disabled (default `RUSTFLAGS`)  | Benchmark | five8   | [Lou-Kamades/fd_bs58][1] | [bs58-rs][2] | | --------- | ------- | ------------------------ | ------------ | | decode_32 | 49 ns   | 107 ns                   | 320 ns       | | decode_64 | 162 ns  | 246 ns                   | 1176 ns      | | encode_32 | 86 ns   | 98 ns                    | 824 ns       | | encode_64 | 179 ns  | 219 n…
>
> — [github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a…](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/crates/five8/README.md)

> `five8` provides fast base58 encoding and decoding for 32-byte and 64-byte arrays. It is a Rust port of [fd_base58](https://github.com/firedancer-io/firedancer/tree/main/src/ballet/base58).
>
> — [github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a…](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/crates/five8/README.md)

> bs58 = "0.4.0"
>
> — [github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a…](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/bench/Cargo.toml)

> group.bench_function("encode_bs58_noalloc", |b| {         let mut output = String::with_capacity(string.len());         b.iter(|| bs58::encode(black_box(&bytes)).into(&mut output));     });
>
> — [github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a…](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/bench/benches/encode.rs)

> #[cfg(target_feature = "avx2")] mod avx;
>
> — [github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a…](https://github.com/kevinheavey/five8/blob/6da4b702a83ade02076ca3e349ab4222a2c5637a/crates/five8/src/lib.rs)

> *byte = (carry % 58) as u8;             carry /= 58;
>
> — [github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83ef…](https://github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83efd6352a0/src/encode.rs)

> ## 0.5.1 - 2024-03-19   * Make it possible to decode in `const`-context (by @joncinque)
>
> — [github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83ef…](https://github.com/Nullus157/bs58-rs/blob/e4a65a9ec641f26b61fb20518b51e83efd6352a0/CHANGELOG.md)

> Performance vs. [`bs58`](https://github.com/Nullus157/bs58-rs) (run on an AMD Ryzen 7 3700X)
>
> — [github.com/Lou-Kamades/fd_bs58/blob/4c66dececf14274fdd82236223b6ec0…](https://github.com/Lou-Kamades/fd_bs58/blob/4c66dececf14274fdd82236223b6ec05157856d3/README.md)

> | `encode_32` | 999.66    | 112.58       | | `encode_64` | 3842.3    | 289.57       | | `decode_32` | 368.21    | 91.168       | | `decode_64` | 1345.4    | 235.62       |
>
> — [github.com/Lou-Kamades/fd_bs58/blob/4c66dececf14274fdd82236223b6ec0…](https://github.com/Lou-Kamades/fd_bs58/blob/4c66dececf14274fdd82236223b6ec05157856d3/README.md)

> `cargo bench` on an AWS `c8a.large` (AMD EPYC 9R45, Zen 5). Throughput is the median; the "faster" figures compare time per operation and are rounded in the competitor's favor. `five8` only does fixed 32- and 64-byte inputs.
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> | Payload | Encode | vs `bs58` | vs `five8` | Decode | vs `bs58` | vs `five8` | | :---: | ---: | ---: | ---: | ---: | ---: | ---: | | 16 B | 528 MiB/s | ~85% | — | 890 MiB/s | ~80% | — | | 32 B | 663 MiB/s | ~95% | ~10% slower | 868 MiB/s | ~85% | ~25% |
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> | 64 B | 757 MiB/s | ~95% | ~10% | 1,011 MiB/s | ~90% | ~55% |
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/a83e103aee05b1736ba0e86308dd338d0a577b96/README.md)

> Numbers come from `cargo bench` (`benches/encoding_bench.rs`) on AWS `c8a.large` (AMD EPYC 9R45), comparing `base58-turbo` against `bs58`, `base58`, `five8`, and `base58-monero` at payload sizes 16–128 bytes.
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/README.md)

> name = "five8" version = "1.0.0"
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/Cargo.lock)

> Benchmarking Base58_Performances/Encode/five8/32   time:   [34.731 ns 34.738 ns 34.748 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/five8/32   time:   [37.343 ns 37.361 ns 37.376 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/five8/64   time:   [53.699 ns 53.749 ns 53.804 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/five8/64   time:   [70.653 ns 70.721 ns 70.772 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/bs58/32   time:   [697.09 ns 697.21 ns 697.32 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/32   time:   [300.19 ns 300.71 ns 301.07 ns]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Encode/bs58/64   time:   [3.0205 µs 3.0208 µs 3.0210 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

> Benchmarking Base58_Performances/Decode/bs58/64   time:   [1.1684 µs 1.1685 µs 1.1686 µs]
>
> — [tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e…](https://tee-git.com/hacer-bark/base58-turbo/raw/commit/fb85c1967f16f7afc15e0d63e5d475eac3570c74/benches/results/c8a-large-latest.txt)

</details>
