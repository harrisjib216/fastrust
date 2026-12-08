# simd-adler32 (SIMD Adler-32 checksum)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> SIMD Adler-32 checksum, about 6x faster than adler2 on an Apple M3 Pro; the README's 36x to 85x figures are 2021 runs against adler 1.0.2.

| | |
|---|---|
| **Beats** | adler2 2.0.1, the maintained fork of adler that miniz_oxide and flate2 use; the 2021 tables compare against adler 1.0.2 |
| **Claimed result** | Apple M3 Pro vs adler2 2.0.1: 10k bytes 251.10 ns vs 1.5198 µs (37.090 vs 6.1280 GiB/s, 6.1x), 100k bytes 2.5154 µs vs 15.705 µs (37.024 vs 5.9300 GiB/s, 6.2x); older Intel i5-8300H tables vs adler 1.0.2: 10k 212.61 ns vs 17.979 us (43.805 GiB/s vs 530.43 MiB/s, 85x), 100k 2.7951 us vs 178.36 us (64x) (ratios derived from page data) |
| **Workload** | Adler-32 of 10 KB and 100 KB buffers of random bytes, one call per iteration; criterion. |
| **Metric** | throughput |
| **Hardware** | Apple M3 Pro @ 4.05GHz (MacBook Pro 14"); 2021 tables: Intel i5-8300H and Intel i9-9880H |
| **OS** | Not stated for the M3 run; Windows 10 Pro for the i5-8300H run |
| **Toolchain** | cargo bench with the crate's release profile (opt-level = 2, debug = true); rustc version not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-07-14 |
| **Platforms** | x86/x86_64 with SSE2, SSSE3 and AVX2 detected at runtime (AVX-512 needs the nightly feature); aarch64 NEON; wasm32 simd128; scalar fallback elsewhere; no_std |
| **Install** | cargo add simd-adler32 |
| **Links** | [repository](https://github.com/mcountryman/simd-adler32) · [documentation](https://docs.rs/simd-adler32) · [benchmark](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md) |

## Verdict

The README's headline tables show 36x to 85x over adler, but they are 2021 runs against adler 1.0.2 with an adler figure slower than the adler32 crate. The only run against the current adler2 (Apple M3 Pro, May 2026) shows about 6x: still a large win, but an order of magnitude smaller, and not measured on x86.

**Why tier A:** Public criterion benchmark in the repository (bench/alts.rs) with the CPU named for each table and the build flags set in Cargo.toml (release profile, opt-level 2); no rustc version.

## Use it when

- Adler-32 shows up in profiles: zlib streams, PNG decoding, rsync-style checksums
- You use miniz_oxide (directly or under flate2): its simd feature swaps adler2 for simd-adler32

## Skip it when

- Inputs are a few bytes long; the published tables cover only 10 KB and 100 KB
- You are on 32-bit ARM or wasm64 without nightly, where it falls back to the scalar path

## How it is fast

It processes 32-byte blocks (64 with AVX-512), summing bytes with sad_epu8 and the position-weighted sum with maddubs_epi16 against a descending weight vector (pairwise widening adds on NEON), and defers the modulo until 5552-byte (NMAX) chunks so the 32-bit sums cannot overflow. On x86 the implementation is picked once at runtime by CPU feature detection.

## What it costs

- A significant amount of unsafe code for the SIMD intrinsics, fuzzed with afl before releases per the README
- AVX-512 and 32-bit ARM NEON paths need the nightly feature

## Problems with the evidence

- The only comparison with adler2 is on aarch64 (NEON); the x86 numbers are 2021 runs against adler 1.0.2
- In the 2021 tables adler (530.43 MiB/s) is slower than the adler32 crate, while on the M3 adler2 is 1.8x faster than adler32, so the old baseline looks anomalous
- The i9-9880H table lists 534.69 MiB/s for 100k/adler at 83.776 us, which is the i5 figure: the time implies about 1.1 GiB/s, so that row's throughput is a copy error
- Contributor-run tables with one input type (random bytes) and no rustc version

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-05</summary>

> MacBook Pro 14" - Apple M3 Pro CPU @ 4.05GHz
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | **10k/simd-adler32**    | **251.10 ns**   | **37.090 GiB/s**   |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | 10k/adler2              | 1.5198 µs       | 6.1280 GiB/s       |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | **100k/simd-adler32**   | **2.5154 µs**   | **37.024 GiB/s**   |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | 100k/adler2             | 15.705 µs       | 5.9300 GiB/s       |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | 10k/adler32             | 2.7478 µs       | 3.3894 GiB/s       |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> Windows 10 Pro - Intel i5-8300H @ 2.30GHz
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | **10k/simd-adler32**    | **212.61 ns**   | **43.805 GiB/s**   |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | 10k/adler32             | 4.8084 us       | 1.9369 GiB/s       |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | 10k/adler               | 17.979 us       | 530.43 MiB/s       |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | **100k/simd-adler32**   | **2.7951 us**   | **33.320 GiB/s**   |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | 100k/adler              | 178.36 us       | 534.69 MiB/s       |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> MacBookPro16,1 - Intel i9-9880H CPU @ 2.30GHz
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> | 100k/adler              | 83.776 us       | 534.69 MiB/s       |
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/README.md)

> [profile.release] debug = true opt-level = 2
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/Cargo.toml)

> adler2 = "2.0.1"
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/Cargo.toml)

> g.throughput(Throughput::Bytes(10_000)).bench_with_input(
>
> — [github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1be…](https://github.com/mcountryman/simd-adler32/blob/d93164f98d7fe2daf883f2e1bec82778dd26199a/bench/alts.rs)

> simd = ['simd-adler32']
>
> — [github.com/Frommi/miniz_oxide/blob/b28c237471f63efebe152bddd962dc57…](https://github.com/Frommi/miniz_oxide/blob/b28c237471f63efebe152bddd962dc57bbb531eb/miniz_oxide/Cargo.toml)

</details>
