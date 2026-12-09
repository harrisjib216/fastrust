# adler32furious (SIMD Adler-32 checksum)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Runtime-dispatched SIMD Adler-32 at 51 to 101 GiB/s on 1 MiB inputs, 5x to 10x adler2 and 1.1x to 2.5x simd-adler32.

| | |
|---|---|
| **Beats** | adler2 (the portable Adler-32 used by miniz_oxide and flate2's default backend), with simd-adler32 alongside |
| **Claimed result** | GiB/s on 1 MiB, adler32furious / simd-adler32 / adler2: Intel Sapphire Rapids 100.9 / 41.0 / 9.6; AMD Zen 4 83.8 / 50.0 / 10.8; Intel Ice Lake 64.9 / 29.6 / 8.7; Apple M4 66.7 / 42.0 / 7.2; AMD Zen 3 51.0 / 45.7 / 10.0. Apple M4 by size (16 B, 64 B, 1 KiB, 16 KiB): adler32furious 6.2, 18.6, 60.5, 66.4; simd-adler32 2.4, 19.8, 42.1, 42.1; adler2 3.3, 6.5, 7.5, 7.2. Portable fallback 7–15 GiB/s. |
| **Workload** | Adler-32 over a buffer of pseudo-random bytes (xorshift) at 16 B, 64 B, 1 KiB, 16 KiB and 1 MiB; criterion throughput |
| **Metric** | throughput (GiB/s) |
| **Hardware** | AWS c7i (Sapphire Rapids), c7a (Zen 4), c6i (Ice Lake), c6a (Zen 3) instances; Apple M4 |
| **Toolchain** | criterion via cargo bench -p adler32furious-bench; rustc not stated (MSRV 1.89) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-23 |
| **Platforms** | x86/x86_64 (AVX-512 VNNI, AVX-VNNI, AVX2, SSE2) and little-endian AArch64 (NEON with or without dot product), runtime-dispatched; portable word-at-a-time code elsewhere; no_std supported |
| **Install** | cargo add adler32furious |
| **Links** | [repository](https://github.com/srijs/adler32furious) · [documentation](https://docs.rs/adler32furious) · [benchmark](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/README.md) |

## Verdict

On 1 MiB inputs the README reports 51.0 to 100.9 GiB/s across five CPUs against 7.2 to 10.8 GiB/s for adler2 (5x to 10x) and 41.0 to 50.0 GiB/s for simd-adler32 (1.1x to 2.5x). By input size on an Apple M4 it leads from 1 KiB up, but simd-adler32 is slightly faster at 64 bytes (19.8 vs 18.6 GiB/s).

**Why tier C:** First-party. The criterion harness is in the repository and the CPUs (AWS c7i, c7a, c6i, c6a instances and an Apple M4) are named, but no rustc version or OS is given, and the harness also measures libdeflate, whose results are not published.

## Use it when

- Checksumming zlib streams or other Adler-32 data at high throughput, for example in a custom inflate/deflate path
- Inputs are 1 KiB or larger, where it leads every compared crate on the M4

## Skip it when

- Your checksum runs inside flate2 or miniz_oxide, which use adler2 internally and don't let you swap it
- You are on AVX2-only x86 (Zen 3 class), where the lead over simd-adler32 shrinks to 1.1x

## How it is fast

It uses dot-product instructions (AVX-512 VNNI, AVX-VNNI, NEON SDOT) to compute the weighted byte sums that Adler-32's second accumulator needs, many bytes per instruction, and loads the final partial vector so that it ends at the end of the input with already-counted bytes masked off, so odd lengths don't fall back to a scalar tail.

## What it costs

- Several SIMD code paths and runtime CPU detection, versus adler2's small portable loop
- Without std, the implementation is fixed at compile time and defaults to the SSE2 or NEON baseline unless you raise target features

## Problems with the evidence

- First-party numbers; the harness also benchmarks libdeflate's Adler-32, but the README omits those results
- Size breakdown is published only for the Apple M4; the x86 table is for 1 MiB only
- Cloud instances, no OS or rustc version stated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> | Intel Sapphire Rapids | AVX-512 VNNI, 512-bit | **100.9** | 41.0 | 9.6 | | AMD Zen 4 | AVX-512 VNNI, 512-bit | **83.8** | 50.0 | 10.8 | | Intel Ice Lake | AVX-512 VNNI, 256-bit | **64.9** | 29.6 | 8.7 | | Apple M4 | NEON with dot product | **66.7** | 42.0 | 7.2 | | AMD Zen 3 | AVX2 | **51.0** | 45.7 | 10.0 |
>
> — [github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1…](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/README.md)

> On these CPUs that is 1.1× (Zen 3, where both crates use AVX2) to 2.5× (Sapphire Rapids) the speed of simd-adler32, and 5–10× the speed of adler2.
>
> — [github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1…](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/README.md)

> | **adler32furious** | **6.2** | 18.6 | **60.5** | **66.4** | **66.7** | | [simd-adler32] | 2.4 | **19.8** | 42.1 | 42.1 | 42.0 | | [adler2] | 3.3 | 6.5 | 7.5 | 7.2 | 7.2 |
>
> — [github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1…](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/README.md)

> | Crate | 16 B | 64 B | 1 KiB | 16 KiB | 1 MiB |
>
> — [github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1…](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/README.md)

> The portable version is used on CPUs without a SIMD version. It processes a machine word at a time, treating it as several 16-bit lanes, and runs at 7–15 GiB/s on these machines.
>
> — [github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1…](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/README.md)

> The x86 numbers are from AWS `c7i`, `c7a`, `c6i` and `c6a` instances. To reproduce, run `cargo bench -p adler32furious-bench`.
>
> — [github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1…](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/README.md)

> group.bench_with_input(BenchmarkId::new("libdeflate", len), d, |b, d| {
>
> — [github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1…](https://github.com/srijs/adler32furious/blob/4b5bcf241421a3b9401d1f6e87b0d1c866bcbedf/bench/benches/adler32.rs)

</details>
