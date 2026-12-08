# thhp (Totemo-Hayai HTTP/1 parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A 2018 HTTP/1 head parser whose README shows it level with httparse in a default build and ahead only when SSE4.2 is forced at compile time.

| | |
|---|---|
| **Beats** | httparse 1.3 (1.3.3 when the numbers were posted in December 2018) |
| **Claimed result** | Default build, 703-byte request: thhp 198 ns/iter, httparse 208 ns/iter, picohttpparser 153 ns/iter (1.05x faster than httparse, 1.29x slower than picohttpparser) (derived from page data); short request 37 against 41 ns/iter. With RUSTFLAGS="-C target-feature=+sse4.2": thhp 159, httparse 279, picohttpparser 160 ns/iter (1.75x) (derived from page data); short request 35 against 41 ns/iter. |
| **Workload** | Parse one request head with each parser in a #[bench] loop: a 703-byte browser GET with 9 headers (picohttpparser's benchmark request) and a 3-line HTTP/1.0 GET. |
| **Metric** | time per parse (ns/iter) and throughput |
| **Toolchain** | Nightly Rust (cargo +nightly bench, libtest) as of December 2018; [profile.bench] lto = true, codegen-units = 1, opt-level = 3; httparse "1.3", picohttpparser-sys 1.0 with the sse4 feature |
| **Measured** | 2018-12-22 |
| **Last commit** | 2018-12-22 |
| **Platforms** | Any target; SSE4.2 scanning on x86 and x86_64 with std, detected at runtime; no_std without the std feature |
| **Install** | cargo add thhp |
| **Links** | [repository](https://github.com/kei10in/thhp) · [documentation](https://docs.rs/thhp) · [benchmark](https://github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95db/README.md) |

## Verdict

In thhp's own default build it parsed the long request in 198 ns against 208 ns for httparse, a 5% gap inside the reported spread of +/- 26 and +/- 33 ns, and picohttpparser beat both at 153 ns. thhp only pulls clearly ahead (159 against 279 ns) when built with target-feature=+sse4.2, a setting that switched httparse 1.3 off its AVX2 path and made it slower than its own default build. The crate has been untouched since 2018.

**Why tier C:** First-party libtest benchmark. The code and the bench profile (LTO, one codegen unit) are in the repository, but the README states neither the CPU nor the nightly compiler version.

## Use it when

- Studying how a small SSE4.2 HTTP parser is put together; for production parsing use httparse, which hyper uses and which is still maintained

## Skip it when

- Almost always: unmaintained since 2018, with a gain over httparse that is within noise in a default build
- You need the speed in the numbers: picohttpparser (through picohttpparser-sys) was faster than both on the long request in the same run

## How it is fast

Like httparse and picohttpparser, it scans the request target and header values 16 bytes at a time with SSE4.2 string instructions (PCMPESTRI-style range matching) and falls back to a byte loop elsewhere. A build script enables the SSE4.2 code on x86 when std is on, and the parser checks for the CPU feature at runtime.

## What it costs

- A different API from httparse, so hyper and other httparse users cannot switch to it
- No maintenance or security fixes since 2018

## Problems with the evidence

- The numbers are from 2018 against httparse 1.3.3. httparse has had many releases since (1.10.1 in March 2025), with SIMD paths for SSE4.2, AVX2 and NEON, so the comparison says nothing about today's httparse
- With target-feature=+sse4.2, httparse 1.3's build script compiled only its SSE4.2 path and dropped runtime AVX2 detection, which is why it went from 208 to 279 ns/iter; the forced-SSE4.2 result compares thhp against a handicapped httparse
- One machine, unnamed, with spreads of up to +/- 37 ns on numbers around 150 to 280 ns
- Only request-head parsing is measured; there is no response benchmark

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> # Very Fast HTTP Paser - Totemo-Hayai (とても速い) HTTP Parser
>
> — [github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95…](https://github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95db/README.md)

> $ RUSTFLAGS="-C target-feature=+sse4.2" cargo +nightly bench ... test bench_httparse             ... bench:         279 ns/iter (+/- 18) = 2519 MB/s test bench_httparse_short       ... bench:          41 ns/iter (+/- 9) = 1365 MB/s test bench_picohttpparser       ... bench:         160 ns/iter (+/- 37) = 4393 MB/s test bench_picohttpparser_short ... bench:          45 ns/iter (+/- 5) = 1244 MB/s t…
>
> — [github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95…](https://github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95db/README.md)

> $ cargo +nightly bench ... test bench_httparse             ... bench:         208 ns/iter (+/- 26) = 3379 MB/s test bench_httparse_short       ... bench:          41 ns/iter (+/- 4) = 1365 MB/s test bench_picohttpparser       ... bench:         153 ns/iter (+/- 24) = 4594 MB/s test bench_picohttpparser_short ... bench:          42 ns/iter (+/- 7) = 1333 MB/s test bench_thhp                 ... ben…
>
> — [github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95…](https://github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95db/README.md)

> [dev-dependencies] httparse = "1.3"
>
> — [github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95…](https://github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95db/Cargo.toml)

> [profile.bench] lto = true codegen-units = 1 opt-level = 3
>
> — [github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95…](https://github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95db/Cargo.toml)

> if is_x86_feature_detected!("sse4.2") {
>
> — [github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95…](https://github.com/kei10in/thhp/blob/4242a0d793c7b90376ed1094f65b5a8ee5ba95db/src/lib.rs)

> Runtime detection of simd features. Used when the build script
>
> — [docs.rs/crate/httparse/1.3.3/source/src/simd/mod.rs](https://docs.rs/crate/httparse/1.3.3/source/src/simd/mod.rs)

> httparse_simd_target_feature_avx2,         not(httparse_simd_target_feature_sse42),
>
> — [docs.rs/crate/httparse/1.3.3/source/src/simd/mod.rs](https://docs.rs/crate/httparse/1.3.3/source/src/simd/mod.rs)

> version = "1.10.1"
>
> — [github.com/seanmonstar/httparse/blob/226f30c2f26b63a294a969298f1b6d…](https://github.com/seanmonstar/httparse/blob/226f30c2f26b63a294a969298f1b6de7fef80411/Cargo.toml)

> mod neon;
>
> — [github.com/seanmonstar/httparse/blob/226f30c2f26b63a294a969298f1b6d…](https://github.com/seanmonstar/httparse/blob/226f30c2f26b63a294a969298f1b6de7fef80411/src/simd/mod.rs)

</details>
