# icu_normalizer (ICU4X Unicode normalization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Unicode-3.0` · 🟢 active

> ICU4X's NFC/NFD/NFKC/NFKD normalizer: 1.8x to 109x faster than the older Rust normalizer in its author's 2022 run, which measured unic-normal while labelling it unicode-normalization.

| | |
|---|---|
| **Beats** | unicode-normalization (the de facto Rust normalizer; std has none), collecting its nfc()/nfd()/nfkc()/nfkd() iterators into a String. The published head-to-head labels its column unicode-normalization 0.1.21, but its harness calls unic-normal 0.9.0; ICU4C 72.1 for UTF-16 input |
| **Claimed result** | ICU4X 1.0 vs the column labelled unicode-normalization 0.1.21 (unic-normal 0.9.0 per the harness), &str in and String out, criterion mean: English NFC to NFC 36.102 µs vs 3.9292 ms (1.6704 GiB/s vs 15.707 MiB/s); French NFC to NFC 81.786 µs vs 8.6466 ms; Greek NFC to NFC 132.04 µs vs 1.4064 ms; Japanese NFC to NFC 110.28 µs vs 1.0382 ms; Vietnamese NFD to NFC 1.2025 ms vs 5.0258 ms; Korean NFC to NFKD 240.30 µs vs 434.66 µs. UTF-16 against ICU4C 72.1: English NFC to NFC 33.264 µs vs 31.209 µs, Japanese NFC to NFC 71.926 µs vs 15.576 µs, Vietnamese orthographic to NFD 481.81 µs vs 780.15 µs. About 109x faster on English, 106x on French, 10.7x on Greek, 9.4x on Japanese, 4.2x on Vietnamese NFD to NFC and 1.8x on Korean NFC to NFKD, the smallest gap; against ICU4C 1.07x to 4.6x slower on UTF-16, except 1.6x faster on Vietnamese orthographic to NFD (derived from page data) |
| **Workload** | Normalizing Wikipedia articles (el, en, fr, ja, kn, ko, vi, zh) already in NFC or NFD, plus Vietnamese as typed on the standard keyboard layout, to each of NFC, NFD, NFKC and NFKD; &str to String for the Rust libraries, UTF-16 to a stack buffer for ICU4X against ICU4C. Inputs span several memory pages. |
| **Metric** | time (criterion mean) and throughput |
| **Hardware** | Intel Core i7-4770 (Haswell) 3.40 GHz, cpufreq governor performance; independent chart on an AMD Ryzen AI 9 HX PRO 370 (Zen 5) |
| **OS** | Ubuntu 22.04.1; Linux for the independent chart |
| **Toolchain** | rustc 1.66.0-nightly (9c56d9d6f 2022-09-29), LLVM 15, opt-level 3, LTO (a non-LTO run is also published); ICU4C built with clang 15 at -O3; independent chart rustc 1.95.0 with icu_normalizer 2.2.0 and unicode-normalization 0.1.25 |
| **Measured** | 2022 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; no_std with alloc; Unicode data baked in by the default compiled_data feature; MSRV 1.88 for 2.4 |
| **Install** | cargo add icu_normalizer |
| **Links** | [repository](https://github.com/unicode-org/icu4x) · [documentation](https://docs.rs/icu_normalizer) · [benchmark](https://hsivonen.fi/norm_bench/) |

## Verdict

Henri Sivonen's 2022 criterion run has ICU4X 1.0 at 1.8x to 109x the speed of the column it labels unicode-normalization, with the largest gaps on English and French NFC. The public harness's "rs" function calls unic-normal's StrNormalForm, though, and that column matches the unic column within 0.3% on every benchmark, so the numbers describe unic-normal 0.9.0. An independent April 2026 chart that does run unicode-normalization 0.1.25 points the same way, but only as an image and with a much narrower gap outside ASCII and Latin text. On UTF-16, ICU4X 1.0 was slower than ICU4C in every case but one.

**Why tier A:** The harness is public (hsivonen/norm_bench, built against stated ICU4X and ICU4C git revisions), and the results page states the CPU, OS, rustc nightly, LLVM optimization level and LTO. The run is first-party (the normalizer's author), and its Rust baseline is not the crate it is labelled as; the independent check exists only in a chart.

## Use it when

- Normalizing large amounts of text, especially Latin-script text that is already NFC, where the iterator-based crates ran at about 15 to 22 MiB/s in the 2022 run
- You need UTF-16 or potentially ill-formed UTF-8 input, or already use other ICU4X components
- no_std targets that have alloc

## Skip it when

- Short strings or occasional calls where normalization is not a measurable cost; the inputs measured span several memory pages
- You need a lazy char iterator adaptor with a small dependency footprint: unicode-normalization is lighter

## How it is fast

Normalization data lives in a code point trie, and the normalizer runs a fast track that copies runs of characters the trie marks as passing through unchanged, dropping to the full decompose, reorder and recompose algorithm only around characters that need it; hot decomposition code is inlined into the composing loop for speed. unicode-normalization and unic-normal chain per-char decomposition and recomposition iterators over every character, so already-normalized Latin-script text pays the full cost. Since 2.0, normalize returns a Cow, so input that is already normalized is not copied.

## What it costs

- Pulls in the ICU4X data and provider crates (zerovec, icu_provider, icu_collections) and baked Unicode data, a larger dependency tree and binary than unicode-normalization
- Unicode-3.0 license rather than MIT/Apache-2.0
- No lazy char-iterator adaptor as the primary API; whole strings go in and a Cow comes out

## Problems with the evidence

- The published "rs" column is labelled unicode-normalization 0.1.21, but in every commit of the public harness the "rs" benchmark calls unic_normal's StrNormalForm::nfc, the same code as the "unic" column, and the two columns agree within 0.3% (English NFC to NFC 3.9292 ms vs 3.9281 ms). unic-normal 0.9.0 dates from 2019 and shares unicode-normalization's 2012-2015 Rust-project code, but unicode-normalization itself was not timed
- The run is from 2022 on ICU4X 1.0 and a Haswell desktop. ICU4X 2.0 changed the normalizer's trie format for performance and returns Cow, so current releases should do at least as well; unicode-normalization's history since 0.1.21 shows Unicode updates rather than speed work
- The independent April 2026 chart (simd-normalizer's README, icu_normalizer 2.2.0 against unicode-normalization 0.1.25) puts ICU4X ahead or level on every form and input, by more than an order of magnitude on ASCII, Latin-1 and already-NFC input under NFC but roughly level on Arabic NFC and NFKC and on the worst-case input; its numbers exist only in the image
- Against ICU4C on UTF-16, ICU4X 1.0 was slower in all but one case, up to 4.6x on Japanese NFC to NFC, and the page links an issue about it
- First-party benchmark by the normalizer's author

## Evidence

<details>
<summary>43 quotes from the sources, checked 2026-12-08</summary>

> These are results with Rust LTO. See also results without Rust LTO. (ICU4C is built with the defaults of its build system.)
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> icu4x means ICU4X 1.0 at git rev 4cce0a72f97002782fa9091c4f5c313e91c1539f
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> icu4c means ICU4C 72.1 at git rev e72233f8b7526bbb840ae7742948a892686acfee
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> rs means unicode-normalization 0.1.21 from crates.io
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> unic means unic-normal 0.9.0 from crates.io
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> str means &str input and String output (using collect() for unicode-normalization and unic-normal).
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> utf16 means contiguous UTF-16 input with output to a known-long-enough stack-allocated buffer.
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> Note that the test input spans multiple memory pages. Performance may differ for shorter inputs.
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> The Rust code is compiled with rustc 1.66.0-nightly (9c56d9d6f 2022-09-29), LLVM 15.0.0 from rustup.
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> Both rustc and clang used LLVM optimization level 3.
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> CPU: Intel Core i7-4770 (Haswell) 3.40 GHz with cpufreq governor "performance"
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> System: Ubuntu 22.04.1
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> Issue for ICU4X being slower than ICU4C when normalizing UTF-16 (for non-English/French).
>
> — [hsivonen.fi/norm_bench/](https://hsivonen.fi/norm_bench/)

> Throughput 1.6702 GiB/s 1.6704 GiB/s 1.6706 GiB/s
>
> — [hsivonen.fi/norm_bench/en_nfc_to_nfc_str/icu4x/index.html](https://hsivonen.fi/norm_bench/en_nfc_to_nfc_str/icu4x/index.html)

> Mean 36.079 µs 36.102 µs 36.145 µs
>
> — [hsivonen.fi/norm_bench/en_nfc_to_nfc_str/icu4x/index.html](https://hsivonen.fi/norm_bench/en_nfc_to_nfc_str/icu4x/index.html)

> Throughput 15.697 MiB/s 15.707 MiB/s 15.714 MiB/s
>
> — [hsivonen.fi/norm_bench/en_nfc_to_nfc_str/rs/index.html](https://hsivonen.fi/norm_bench/en_nfc_to_nfc_str/rs/index.html)

> Mean 3.9273 ms 3.9292 ms 3.9316 ms
>
> — [hsivonen.fi/norm_bench/en_nfc_to_nfc_str/rs/index.html](https://hsivonen.fi/norm_bench/en_nfc_to_nfc_str/rs/index.html)

> Mean 3.9273 ms 3.9281 ms 3.9288 ms
>
> — [hsivonen.fi/norm_bench/en_nfc_to_nfc_str/unic/index.html](https://hsivonen.fi/norm_bench/en_nfc_to_nfc_str/unic/index.html)

> Mean 81.712 µs 81.786 µs 81.913 µs
>
> — [hsivonen.fi/norm_bench/fr_nfc_to_nfc_str/icu4x/index.html](https://hsivonen.fi/norm_bench/fr_nfc_to_nfc_str/icu4x/index.html)

> Mean 8.6448 ms 8.6466 ms 8.6484 ms
>
> — [hsivonen.fi/norm_bench/fr_nfc_to_nfc_str/rs/index.html](https://hsivonen.fi/norm_bench/fr_nfc_to_nfc_str/rs/index.html)

> Mean 131.80 µs 132.04 µs 132.34 µs
>
> — [hsivonen.fi/norm_bench/el_nfc_to_nfc_str/icu4x/index.html](https://hsivonen.fi/norm_bench/el_nfc_to_nfc_str/icu4x/index.html)

> Mean 1.4038 ms 1.4064 ms 1.4101 ms
>
> — [hsivonen.fi/norm_bench/el_nfc_to_nfc_str/rs/index.html](https://hsivonen.fi/norm_bench/el_nfc_to_nfc_str/rs/index.html)

> Mean 110.17 µs 110.28 µs 110.48 µs
>
> — [hsivonen.fi/norm_bench/ja_nfc_to_nfc_str/icu4x/index.html](https://hsivonen.fi/norm_bench/ja_nfc_to_nfc_str/icu4x/index.html)

> Mean 1.0364 ms 1.0382 ms 1.0419 ms
>
> — [hsivonen.fi/norm_bench/ja_nfc_to_nfc_str/rs/index.html](https://hsivonen.fi/norm_bench/ja_nfc_to_nfc_str/rs/index.html)

> Mean 1.2015 ms 1.2025 ms 1.2043 ms
>
> — [hsivonen.fi/norm_bench/vi_nfd_to_nfc_str/icu4x/index.html](https://hsivonen.fi/norm_bench/vi_nfd_to_nfc_str/icu4x/index.html)

> Mean 5.0251 ms 5.0258 ms 5.0267 ms
>
> — [hsivonen.fi/norm_bench/vi_nfd_to_nfc_str/rs/index.html](https://hsivonen.fi/norm_bench/vi_nfd_to_nfc_str/rs/index.html)

> Mean 239.81 µs 240.30 µs 240.97 µs
>
> — [hsivonen.fi/norm_bench/ko_nfc_to_nfkd_str/icu4x/index.html](https://hsivonen.fi/norm_bench/ko_nfc_to_nfkd_str/icu4x/index.html)

> Mean 434.29 µs 434.66 µs 435.21 µs
>
> — [hsivonen.fi/norm_bench/ko_nfc_to_nfkd_str/rs/index.html](https://hsivonen.fi/norm_bench/ko_nfc_to_nfkd_str/rs/index.html)

> Mean 33.207 µs 33.264 µs 33.359 µs
>
> — [hsivonen.fi/norm_bench/en_nfc_to_nfc_utf16/icu4x/index.html](https://hsivonen.fi/norm_bench/en_nfc_to_nfc_utf16/icu4x/index.html)

> Mean 31.143 µs 31.209 µs 31.299 µs
>
> — [hsivonen.fi/norm_bench/en_nfc_to_nfc_utf16/icu4c/index.html](https://hsivonen.fi/norm_bench/en_nfc_to_nfc_utf16/icu4c/index.html)

> Mean 71.880 µs 71.926 µs 72.006 µs
>
> — [hsivonen.fi/norm_bench/ja_nfc_to_nfc_utf16/icu4x/index.html](https://hsivonen.fi/norm_bench/ja_nfc_to_nfc_utf16/icu4x/index.html)

> Mean 15.561 µs 15.576 µs 15.600 µs
>
> — [hsivonen.fi/norm_bench/ja_nfc_to_nfc_utf16/icu4c/index.html](https://hsivonen.fi/norm_bench/ja_nfc_to_nfc_utf16/icu4c/index.html)

> Mean 480.67 µs 481.81 µs 483.24 µs
>
> — [hsivonen.fi/norm_bench/vi_orthographic_to_nfd_utf16/icu4x/index.html](https://hsivonen.fi/norm_bench/vi_orthographic_to_nfd_utf16/icu4x/index.html)

> Mean 779.37 µs 780.15 µs 781.44 µs
>
> — [hsivonen.fi/norm_bench/vi_orthographic_to_nfd_utf16/icu4c/index.html](https://hsivonen.fi/norm_bench/vi_orthographic_to_nfd_utf16/icu4c/index.html)

> This repo contains `criterion` benchmarks that compare the ICU4X normalizer with `unicode-normalization` and `unic-normal` (with `&str` source and collecting to `String`)
>
> — [github.com/hsivonen/norm_bench/blob/fd7c87874915c9f7343829aeae1e736…](https://github.com/hsivonen/norm_bench/blob/fd7c87874915c9f7343829aeae1e736e304dcf8a/README.md)

> group.bench_function("rs", |b| b.iter(|| {             let normalized = StrNormalForm::nfc(black_box(nfc_icu4x.as_str())).collect::<String>();
>
> — [github.com/hsivonen/norm_bench/blob/856c22141ddcabeff1d1fa9cf2a82d0…](https://github.com/hsivonen/norm_bench/blob/856c22141ddcabeff1d1fa9cf2a82d0a701251bd/benches/norm.rs)

> use unic_normal::StrNormalForm;
>
> — [github.com/hsivonen/norm_bench/blob/856c22141ddcabeff1d1fa9cf2a82d0…](https://github.com/hsivonen/norm_bench/blob/856c22141ddcabeff1d1fa9cf2a82d0a701251bd/benches/norm.rs)

> Copyright 2012-2015 The Rust Project Developers.
>
> — [docs.rs/crate/unic-normal/0.9.0/source/src/decompose.rs](https://docs.rs/crate/unic-normal/0.9.0/source/src/decompose.rs)

> Return `Cow` instead of `String`/`Vec` (unicode-org#5906)
>
> — [github.com/unicode-org/icu4x/blob/1d03594e5836b7264f1b0519587faba0b…](https://github.com/unicode-org/icu4x/blob/1d03594e5836b7264f1b0519587faba0b16c0ec4/CHANGELOG.md)

> Change icuexportdata trie format to improve normalizer performance (unicode-org#5813)
>
> — [github.com/unicode-org/icu4x/blob/1d03594e5836b7264f1b0519587faba0b…](https://github.com/unicode-org/icu4x/blob/1d03594e5836b7264f1b0519587faba0b16c0ec4/CHANGELOG.md)

> // crucial for performance competitiveness with ICU4C.
>
> — [github.com/unicode-org/icu4x/blob/1d03594e5836b7264f1b0519587faba0b…](https://github.com/unicode-org/icu4x/blob/1d03594e5836b7264f1b0519587faba0b16c0ec4/components/normalizer/src/lib.rs)

> Benchmarks compare throughput against `icu_normalizer` (ICU4X) and `unicode-normalization` across nine input categories (ASCII, Latin-1, CJK, Arabic, Hangul, emoji, mixed-script, already-normalized, and worst-case)
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

> Measured on an AMD Ryzen AI 9 HX PRO 370 (Zen 5, AVX2) with `rustc 1.95.0`
>
> — [github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4…](https://github.com/DevExzh/simd-normalizer/blob/3a715462cfafd748ee6161788a4f22708b79e433/README.md)

</details>
