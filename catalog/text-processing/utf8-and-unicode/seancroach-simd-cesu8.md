# simd_cesu8 (SIMD CESU-8 and Modified UTF-8 encoding and decoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> CESU-8/MUTF-8 codec: 25x faster than cesu8 encoding text that needs no rewriting, but slower decoding the surrogate pairs that set CESU-8 apart from UTF-8.

| | |
|---|---|
| **Beats** | The cesu8 crate 1.1.0 (to_cesu8, to_java_cesu8, from_cesu8, from_java_cesu8), the most used CESU-8/MUTF-8 crate |
| **Claimed result** | README: "Up to 25 times faster than known alternatives when encoding" and "Up to 14 times faster than known alternatives when decoding"; encoding "around %2,500 faster" than cesu8 in optimal conditions and "around %50 faster" in suboptimal ones; decoding "around %1,400 faster", but slower on surrogate pairs. Medians per 16,380-byte input from the committed baselines, rounded (derived from page data): encode ASCII 4519 ns for cesu8 vs 184 ns, decode surrogate pairs 8561 ns vs 14374 ns. Ratios over all 34 rows (derived from page data): encode_cesu8 24.6x to 26.1x on ASCII, NUL and 2- or 3-byte text, 1.5x to 1.6x on 4-byte and mixed text; encode_mutf8 18.6x to 20.3x on ASCII and 2- or 3-byte text, 1.5x to 1.8x once NULs or 4-byte characters appear; decode 13.6x to 15.6x on 3-byte, 4-byte and mixed UTF-8, 8.0x on 2-byte, 1.5x on ASCII, 1.0x on MUTF-8 NULs, and 0.57x to 0.83x (slower) on surrogate pairs and mixed CESU-8/MUTF-8. |
| **Workload** | Criterion, one call per iteration on inputs of exactly 16,380 bytes drawn in turn from 1,000 pre-generated random strings per dataset (ASCII, ASCII with NULs, only NULs, 2-, 3- and 4-byte UTF-8, a mixed pattern, CESU-8 surrogate pairs, mixed CESU-8 and MUTF-8); encode takes &str, decode takes bytes; output passed to black_box. |
| **Metric** | time (criterion median per call) |
| **Hardware** | AMD Ryzen 9 7950X3D |
| **OS** | Windows (WSL2) |
| **Toolchain** | Rust 1.81.0-nightly, criterion 0.5, LTO off |
| **Measured** | 2024-07 |
| **Last commit** | 2026-12-07 |
| **Platforms** | x86/x86_64 (AVX2, SSE4.2), aarch64, wasm32 SIMD, partial PowerPC; word-at-a-time fallback elsewhere; no_std; fastest paths need the nightly feature |
| **Install** | cargo add simd_cesu8 |
| **Links** | [repository](https://github.com/seancroach/simd_cesu8) · [documentation](https://docs.rs/simd_cesu8) · [benchmark](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md) |

## Verdict

The committed criterion data backs the headline only for input that is already valid CESU-8: encoding ASCII or 2- and 3-byte text is 18.6x to 26.1x faster than cesu8 and decoding plain UTF-8 8x to 15.6x. Where CESU-8 differs from UTF-8, characters outside the BMP stored as 6-byte surrogate pairs, encoding gains 1.5x to 1.8x and decoding is slower than cesu8 (0.57x to 0.83x), which the README admits. Most of the decode gain is simdutf8 validation against core::str::from_utf8, since both crates borrow input that is valid UTF-8.

**Why tier A:** First-party, but the raw criterion estimates for both crates are committed, the bench source is in the repository and the CPU, OS and nightly rustc are stated. The cesu8 side was produced by swapping the function names by hand, an edit that is described but not committed.

## Use it when

- You convert JNI or Java class-file strings (Modified UTF-8) or CESU-8 data that is mostly ASCII or BMP text, where both directions are usually a scan and a borrow
- You already depend on cesu8 and want a drop-in with lossy and strict decoding modes

## Skip it when

- Your data is full of characters outside the BMP (emoji, historic scripts): decoding their surrogate pairs measured 0.57x to 0.83x of cesu8
- You cannot use nightly and need the published numbers, which were taken with a nightly toolchain

## How it is fast

UTF-8 without 4-byte characters (and, for MUTF-8, without NUL) is already valid CESU-8, so encode scans for the lead byte of a 4-byte character with SIMD (portable_simd on nightly, intrinsics otherwise) and returns the input borrowed when none is found; cesu8 checks the same condition one byte at a time. decode first validates with simdutf8 and borrows valid UTF-8, where cesu8 calls core::str::from_utf8. Only input that needs rewriting reaches the conversion loop, and there simd_cesu8 is no faster.

## What it costs

- More unsafe and platform-specific code than cesu8, which is a small safe crate
- Best speed needs the nightly feature (portable_simd)

## Problems with the evidence

- Numbers are from the initial commit in July 2024 (version 0.1); the crate is now 1.2 and the baselines were not re-run
- The headline ratios come from inputs that need no conversion: both crates return them borrowed after a scan, so the speedup is SIMD scanning against a byte loop or core::str::from_utf8
- The decode paragraphs name cesu8::to_cesu8 where cesu8::from_cesu8 is meant
- The author reports simd_cesu8 is faster on every row with LTO but measured without it; no LTO numbers are published
- First-party; no independent benchmark found

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> - Up to 25 times faster than known alternatives when encoding. - Up to 14 times faster than known alternatives when decoding.
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md)

> These benchmarks were run with an AMD Ryzen 9 7950X3D on WSL2 with Rust 1.81.0-nightly. Each of the operations were measured with an input exactly equal to 16,380 bytes.
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md)

> Any call to `simd_cesu8` was replaced with the `cesu8` equivalent when collecting the data for the `cesu8` benchmarks.
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md)

> `simd_cesu8::encode` is around %2,500 faster than `cesu8::to_cesu8` in optimal conditions. In suboptimal conditions, `simd_cesu8::encode` is around %50 faster than `cesu8::to_cesu8`.
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md)

> In optimal conditions, `simd_cesu8::decode` can be around %1,400 faster than `cesu8::to_cesu8`. However, `simd_cesu8::decode` is slower than `cesu8::to_cesu8` when decoding surrogate pairs.
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md)

> However, I didn't run the benchmarks with LTO enabled because it seems disingenuous to do so as LTO shouldn't be a requirement for a library to be fast.
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md)

> The other catch is that we're slightly slower than `cesu8` when decoding null bytes.
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/README.md)

> "fullname": "cesu8/encode_cesu8/ascii_non_null_strings"
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/benches/baselines/cesu8.json)

> "point_estimate": 4519.440872396197
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/benches/baselines/cesu8.json)

> "point_estimate": 8560.518606825619
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/benches/baselines/cesu8.json)

> "fullname": "simd_cesu8/decode_cesu8/surrogate_pairs_bytes"
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/benches/baselines/simd_cesu8.json)

> "point_estimate": 183.9267531061747
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/benches/baselines/simd_cesu8.json)

> "point_estimate": 14373.883809742032
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/benches/baselines/simd_cesu8.json)

> if let Ok(string) = from_utf8(bytes) {         Ok(Cow::Borrowed(string))
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/lib.rs)

> use simdutf8::basic::from_utf8;
>
> — [github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9…](https://github.com/seancroach/simd_cesu8/blob/5ada2bf19614c036e887a678b1dc9b31848a31e1/src/lib.rs)

> if utf8_char_width(b) > 3 { return false; }
>
> — [github.com/emk/cesu8-rs/blob/2d17a5c847760b3ea8ea732a2dfc9b330ac0f2…](https://github.com/emk/cesu8-rs/blob/2d17a5c847760b3ea8ea732a2dfc9b330ac0f2bd/src/lib.rs)

> match from_utf8(bytes) {         Ok(str) => Ok(Cow::Borrowed(str)),
>
> — [github.com/emk/cesu8-rs/blob/2d17a5c847760b3ea8ea732a2dfc9b330ac0f2…](https://github.com/emk/cesu8-rs/blob/2d17a5c847760b3ea8ea732a2dfc9b330ac0f2bd/src/lib.rs)

</details>
