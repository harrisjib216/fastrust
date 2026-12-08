# simd-normalizer (SIMD Unicode normalization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> SIMD-scanning NFC/NFD/NFKC/NFKD normalizer: far ahead of unicode-normalization and ICU4X on ASCII and already-normalized text, about level with ICU4X elsewhere, in a chart-only benchmark.

| | |
|---|---|
| **Beats** | unicode-normalization 0.1.25 (iterators collected into a String) and icu_normalizer 2.2.0 (ICU4X) |
| **Claimed result** | No numbers in text. The README says it 'pulls ahead dramatically on ASCII / Latin-1 / already-NFC inputs', while on dense combining-mark or CJK inputs throughput 'lands in the same order of magnitude as ICU4X'. Read off the log-scale chart (derived from page data): NFC on ASCII about 50 GB/s against about 0.1 GB/s for unicode-normalization and about 5 GB/s for ICU4X, NFC on CJK, Hangul and emoji roughly level with ICU4X and about 4x to 10x ahead of unicode-normalization (about 3x to 4x under NFD), and behind ICU4X on Latin-1 and already-NFC input under NFKC and on the worst-case input under NFC and NFKC (derived from page data) |
| **Workload** | Normalizing synthetic inputs of about 10 KB each (ASCII, Latin-1, CJK, Arabic, Hangul, emoji, mixed script, already-normalized, and a worst case of stacked combining marks) to NFC, NFD, NFKC and NFKD. |
| **Metric** | throughput (MB/s) |
| **Hardware** | AMD Ryzen AI 9 HX PRO 370 (Zen 5, AVX2) |
| **OS** | Linux x86_64 |
| **Toolchain** | rustc 1.95.0; Cargo.lock at the chart's commit pins icu_normalizer 2.2.0 and unicode-normalization 0.1.25 |
| **Measured** | 2026-04-24 |
| **Last commit** | 2026-11-12 |
| **Platforms** | x86_64 (SSE4.2, AVX2, AVX-512 with runtime detection under std), aarch64 NEON, wasm32 simd128, scalar fallback elsewhere; no_std with alloc; MSRV 1.91 |
| **Install** | cargo add simd-normalizer |
| **Links** | [repository](https://github.com/DevExzh/simd-normalizer) · [documentation](https://docs.rs/simd-normalizer) · [benchmark](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md) |

## Verdict

The README chart shows it far ahead on ASCII, Latin-1 and already-NFC input, where it returns the input borrowed after a SIMD scan while unicode-normalization rebuilds a String. Elsewhere it is ahead of or level with unicode-normalization but, as the README says, in the same order of magnitude as ICU4X, and it trails ICU4X on several NFKC inputs and on the worst-case input. The numbers exist only in the chart.

**Why tier D:** First-party; the criterion suite is public and the README states the CPU and rustc version, but the results exist only as a log-scale bar chart with no numbers in text.

## Use it when

- Normalizing mostly ASCII, Latin-1 or already-NFC text, where the chart shows the largest margins
- You also want case folding or UTS #39 confusable skeletons from the same crate

## Skip it when

- Your text is dense in combining marks, Hangul, CJK or emoji: ICU4X is about as fast and far more widely used
- NFKC of Latin-1 or already-normalized text, where the chart shows ICU4X ahead
- You need a mature, widely reviewed implementation: this is a single-author 0.1 crate

## How it is fast

A single pass scans the input 64 bytes at a time with SIMD to skip runs of ASCII and other characters that pass through unchanged, and returns the input borrowed (Cow::Borrowed) when nothing needs to change. Only bytes that need work go through scalar decode, decomposition, canonical reordering and recomposition, so on dense combining marks or CJK it runs at scalar speed.

## What it costs

- Uses unsafe SIMD intrinsics with per-architecture code paths
- Young crate with a single author; correctness rests on its differential fuzzing against unicode-normalization and ICU4X
- Apache-2.0 only, not the usual MIT OR Apache-2.0

## Problems with the evidence

- No numbers in text; every figure here is read off a log-scale chart
- The inputs are synthetic and about 10 KB each, small enough to stay in cache
- On ASCII and already-normalized input simd-normalizer and ICU4X return the input borrowed while the unicode-normalization benchmark collects its iterator into a new String, so those bars compare a scan with a full rebuild
- First-party benchmark on one Zen 5 machine; the chart predates the November 2026 dependency update (icu_normalizer 2.4, unicode-normalization 0.1.26)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> Provides NFC, NFD, NFKC, and NFKD normalization with a single-pass, SIMD-guided architecture that scans 64-byte chunks to skip ASCII and passthrough regions in bulk.
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> **Zero-copy when possible** -- returns `Cow::Borrowed` when input is already normalized
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> Benchmarks compare throughput against `icu_normalizer` (ICU4X) and `unicode-normalization` across nine input categories (ASCII, Latin-1, CJK, Arabic, Hangul, emoji, mixed-script, already-normalized, and worst-case)
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> !Throughput by form and input type
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> Measured on an AMD Ryzen AI 9 HX PRO 370 (Zen 5, AVX2) with `rustc 1.95.0` on Linux x86_64, using the Criterion bench suite in `benches/bench.rs`.
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> The SIMD scanner copies all-ASCII and passthrough chunks in bulk, so `simd-normalizer` pulls ahead dramatically on ASCII / Latin-1 / already-NFC inputs; on dense combining-mark or CJK inputs the per-codepoint scalar path dominates and throughput lands in the same order of magnitude as ICU4X.
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> **Differential fuzzing** -- proptest against `unicode-normalization` and `icu_normalizer` (ICU4X) with thousands of generated inputs per form
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> diverse Unicode input categories (~10 KB each).
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/benches/bench.rs)

> unicode_normalization::UnicodeNormalization::nfc(data).collect::<String>()
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/benches/bench.rs)

> name = "icu_normalizer" version = "2.2.0"
>
> — [github.com/DevExzh/simd-normalizer/blob/d4ca726794ec2a160f8867f712f…](https://github.com/DevExzh/simd-normalizer/blob/d4ca726794ec2a160f8867f712f876c35bd5f83c/Cargo.lock)

> name = "unicode-normalization" version = "0.1.25"
>
> — [github.com/DevExzh/simd-normalizer/blob/d4ca726794ec2a160f8867f712f…](https://github.com/DevExzh/simd-normalizer/blob/d4ca726794ec2a160f8867f712f876c35bd5f83c/Cargo.lock)

</details>
