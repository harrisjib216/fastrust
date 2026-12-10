# simd-brotli

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause AND MIT` · 🟢 active

> SIMD fork of the Rust brotli crate whose q10/q11 encoder beats Google's C Brotli by about 1.8x on one file, while C stays faster at q0-q9.

| | |
|---|---|
| **Beats** | Google Brotli 1.2.0 (the C reference, Homebrew CLI), same input, quality and window, single-threaded |
| **Claimed result** | q10: 57.3 ms vs 99.5 ms for Google C (-42.4%); q11: 127.4 ms vs 231.1 ms (-44.9%), about 1.74x and 1.81x the C encoder's throughput. Slower at q5-q9: q8 11.7 ms vs 8.4 ms (+40.2%), q9 12.7 ms vs 10.5 ms (+21.7%) |
| **Workload** | Brotli-compress testdata/random_then_unicode (272,666 bytes) at qualities 0-11 with lgwin=22 through each implementation's CLI |
| **Metric** | mean end-to-end CLI wall time (hyperfine, 3 warmups, 20 runs) |
| **Hardware** | Apple M5 Pro, arm64, 18 cores, 24 GiB RAM |
| **OS** | macOS 26.6.1 |
| **Toolchain** | rustc/cargo 1.97.1, release profile with LTO |
| **Measured** | 2026-08-18 |
| **Last commit** | 2026-08-19 |
| **Platforms** | Any Rust target; runtime-dispatched SIMD on AVX2 and NEON; no_std with default features off |
| **Install** | cargo add simd-brotli (imported as simd_brotli) |
| **Links** | [repository](https://github.com/Mnwa/rust-brotli) · [documentation](https://docs.rs/simd-brotli) · [benchmark](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md) |

## Verdict

The author's own comparison finds the Rust encoder faster than Google's C only at the two slowest qualities (42-45% less wall time at q10 and q11); C is faster at q0-q9, by 40% at q8 where both emit byte-identical output. The measurement is one 272 KB file timed through the CLIs, so startup and I/O are included and q0-q4 are noise-level.

**Why tier A:** First-party, but the document gives the hardware, OS, rustc version, build profile, input file in the repository and the exact hyperfine commands.

## Use it when

- You compress at quality 10 or 11 (static assets, precompressed web content) and want a pure-Rust encoder
- You already use the brotli crate and want its API with a faster high-quality encoder

## Skip it when

- You compress at q5-q9, where Google's C encoder was 8-40% faster in this test
- You rely on q1 output size: the Rust stream was 6.32% larger than C's on this input
- You need byte-identical output to the C encoder at every quality

## How it is fast

At q10/q11 it screens up to 32 recent match candidates at once with SIMD, does wide common-prefix scans and vectorized Zopfli node updates, so the optimal parser visits fewer expensive candidates than the reference C's scalar H10 path.

## What it costs

- Larger statically linked CLI (1.6 MiB stripped) than the C CLI plus its shared libraries
- q1 compression density noticeably worse than C on this corpus

## Problems with the evidence

- One 272 KB input; the author notes that a multi-corpus, in-process harness is still needed
- Timings include process startup and file I/O; results under 5 ms (q0-q4) are directional only
- q10/q11 streams differ from C's, so those timings are not algorithm-identical comparisons
- Single Apple Silicon machine; x86 AVX2 results are not published

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Hardware            | Apple M5 Pro, arm64, 18 cores, 24 GiB RAM      | | Operating system    | macOS 26.6.1                                   | | Rust toolchain      | rustc/cargo 1.97.1                             | | Input               | `testdata/random_then_unicode`, 272,666 bytes  |
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md)

> |       8 |   11.7 ms |   8.4 ms |         +40.2% |    132,305 | 132,305 |          0 |    **Yes**     | |       9 |   12.7 ms |  10.5 ms |         +21.7% |    132,102 | 132,107 |         -5 |       No       | |      10 |   57.3 ms |  99.5 ms |     **-42.4%** |    129,867 | 129,837 |        +30 |       No       | |      11 |  127.4 ms | 231.1 ms |     **-44.9%** |    124,674 | 124,710 |        -36…
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md)

> It used 42% less wall time at q10 and 45% less   at q11, corresponding to approximately 1.74x and 1.81x the C encoder's throughput.
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md)

> Google C is faster from q0 through q9 on this small corpus, except for a statistically weak q4   result.
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md)

> Results below 5 ms carry significant startup and scheduler noise; q0-q4 should therefore be treated as directional only.
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md)

> Rust q1 was 9,861 bytes (6.32%) larger on this input.
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md)

> | Rust implementation | `simd-brotli` 10.0.0, release profile with LTO | | C implementation    | Homebrew Google Brotli 1.2.0                   |
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/C_BROTLI_COMPARISON.md)

> It is a fork of [`brotli`](https://crates.io/crates/brotli), produces byte-identical compressed output
>
> — [github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a…](https://github.com/Mnwa/rust-brotli/blob/76fea392876916b9f4d29f5ceaf99e930a7e2440/README.md)

</details>
