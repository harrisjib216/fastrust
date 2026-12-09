# simd-utf16-len (UTF-16 length of a UTF-8 string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Counts the UTF-16 length of a UTF-8 string without encoding it; 15.8x to 24.0x faster than encode_utf16().count() on non-ASCII text in its CI runs.

| | |
|---|---|
| **Beats** | std: s.is_ascii() then s.len(), else s.encode_utf16().count() |
| **Claimed result** | ns per call, SIMD vs std guard. Linux (AMD EPYC 9V74): ascii 169 B 3.0 vs 13.3 (4.4x), cjk 194 B 6.0 vs 110.5 (18.5x), emoji 170 B 5.7 vs 91.6 (16.1x), mixed 144 B 5.1 vs 81.3 (15.8x). macOS (Apple M1, virtual): ascii 3.1 vs 5.1 (1.6x), cjk 5.7 vs 137.5 (24.0x), emoji 6.2 vs 121.1 (19.6x), mixed 4.7 vs 101.2 (21.4x). Windows (AMD EPYC 9V74): ascii 4.8 vs 15.3 (3.2x), cjk 7.0 vs 140.3 (19.9x), emoji 6.8 vs 111.1 (16.4x), mixed 6.0 vs 94.4 (15.8x). |
| **Workload** | One utf16_len call on a short fixed string (169-byte ASCII, 194-byte CJK, 170-byte emoji, 144-byte mixed), 1,000 warmup iterations then 10 samples of 10,000 iterations, reporting the middle sample |
| **Metric** | latency (ns per call) |
| **Hardware** | GitHub-hosted runners: AMD EPYC 9V74 (Linux and Windows), Apple M1 virtual machine (macOS) |
| **OS** | Linux, macOS and Windows (GitHub Actions) |
| **Toolchain** | Rust 1.99.1, --release, default features (simd-utf16-len 0.3.0, commit ae1e4ff) |
| **Measured** | 2026-10-21 |
| **Last commit** | 2026-11-02 |
| **Platforms** | x86_64 (SSE2/AVX2 with runtime dispatch, optional AVX-512BW), aarch64 (NEON), wasm32 with simd128; scalar fallback elsewhere |
| **Install** | cargo add simd-utf16-len |
| **Links** | [repository](https://github.com/SyMind/simd-utf16-len) · [documentation](https://docs.rs/simd-utf16-len) · [benchmark](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md) |

## Verdict

In the README's CI run on Rust 1.99.1, counting the UTF-16 length of 144- to 194-byte CJK, emoji and mixed strings took 4.7 to 7.0 ns against 81.3 to 140.3 ns for std's encode_utf16().count(), 15.8x to 24.0x faster on Linux, macOS and Windows runners. On a 169-byte ASCII string, where the std baseline already short-circuits through is_ascii, the gain was 1.6x to 4.4x.

**Why tier A:** First-party, but the harness is in the repository and ran in a linked GitHub Actions run at a stated commit, with the Rust version (1.99.1), the CPU model of each runner, the iteration counts and the statistic (middle of 10 samples) all on the page.

## Use it when

- Converting offsets or lengths for JavaScript, Java, Windows or LSP APIs that count UTF-16 code units, on text that is not pure ASCII

## Skip it when

- You already know the string is ASCII: s.len() is O(1), as the README itself says
- Strings are a few bytes long, where the call overhead dominates (only 144- to 194-byte inputs were published)

## How it is fast

The UTF-16 length is the byte length minus continuation bytes plus four-byte leaders, so no decoding is needed. After an ASCII-prefix scan modelled on std's is_ascii, the remaining bytes are classified 16 at a time with SSE2/AVX2, NEON or simd128 vectors and the two counts are accumulated.

## What it costs

- utf16_len_bytes skips UTF-8 validation, so its result is unspecified (though safe) on invalid input

## Problems with the evidence

- Only four short inputs (144 to 194 bytes) appear in the published table; long-text results are only on the CodSpeed dashboard, in simulated cost units
- Measured on shared CI runners; the README warns that macOS runs of the first inputs have taken up to 3x longer in other runs of the same code
- The published run is of release 0.3.0; the current release is 0.4.0

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> fn std_guard_len(s: &str) -> usize {     if s.is_ascii() {         s.len()     } else {         s.encode_utf16().count()     } }
>
> — [github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d…](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md)

> on **2026-10-21**, at commit [`ae1e4ff`](https://github.com/SyMind/simd-utf16-len/commit/ae1e4ffdc0a49e439440f32987d07a430d41f07d), the 0.3.0 release, using Rust **1.99.1** and default features. Each measurement uses 1,000 warmup iterations followed by 10 samples of 10,000 iterations; the example reports the middle sorted sample as nanoseconds per iteration.
>
> — [github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d…](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md)

> For this run, the 169-byte ASCII input was **1.6–4.4x faster** than the ASCII guard, and the non-ASCII inputs were **15.8–24.0x faster** than the same baseline. Results depend on input length, character distribution, CPU, and compiler; these ratios do not establish a speedup for every string or platform. Hosted runners also vary from run to run: the Linux and Windows jobs land on different AMD EPY…
>
> — [github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d…](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md)

> CPU: AMD EPYC 9V74 80-Core Processor. [Job output](https://github.com/SyMind/simd-utf16-len/actions/runs/39534553692/job/119008064449).  | Input | Bytes | SIMD (ns/iter) | std guard (ns/iter) | Speedup | |-------|------:|---------------:|--------------------:|--------:| | ascii |   169 |            3.0 |                13.3 |    4.4x | | cjk   |   194 |            6.0 |               110.5 |   18.…
>
> — [github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d…](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md)

> CPU: Apple M1 (Virtual). [Job output](https://github.com/SyMind/simd-utf16-len/actions/runs/39534553692/job/119008064417).  | Input | Bytes | SIMD (ns/iter) | std guard (ns/iter) | Speedup | |-------|------:|---------------:|--------------------:|--------:| | ascii |   169 |            3.1 |                 5.1 |    1.6x | | cjk   |   194 |            5.7 |               137.5 |   24.0x | | emoji …
>
> — [github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d…](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md)

> CPU: AMD EPYC 9V74 80-Core Processor. [Job output](https://github.com/SyMind/simd-utf16-len/actions/runs/39534553692/job/119008064256).  | Input | Bytes | SIMD (ns/iter) | std guard (ns/iter) | Speedup | |-------|------:|---------------:|--------------------:|--------:| | ascii |   169 |            4.8 |                15.3 |    3.2x | | cjk   |   194 |            7.0 |               140.3 |   19.…
>
> — [github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d…](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md)

> Call `utf16_len(s)` directly when the ASCII status is unknown. If the caller already guarantees or caches that a string is ASCII, `s.len()` remains an O(1) operation and avoids scanning altogether.
>
> — [github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d…](https://github.com/SyMind/simd-utf16-len/blob/b1f6ca073bbf0ba75d293cf743b2d5b2c497efe4/README.md)

</details>
