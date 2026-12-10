# encodify (Base64, Base32 and quoted-printable)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Mail-stack codec library (Base64, Base32, quoted-printable, RFC 2047, UTF-7, PEM) measured 9.6-11x faster than base64's default engine and 3.9-4.8x faster than data-encoding at Base32.

| | |
|---|---|
| **Beats** | base64 0.23 through its default scalar engine (general_purpose::STANDARD); data-encoding 2.11 and the base32 0.5 crate for Base32; quoted_printable 0.5 |
| **Claimed result** | encodify README, 64 KiB, AMD EPYC Zen 2 (AVX2): base64 encode 19.17 GB/s vs base64 1.74 GB/s (11.0x), decode 14.97 vs 1.56 GB/s (9.6x); Base32 encode 7.21 GB/s vs data-encoding 1.51 GB/s (4.8x) and base32 0.36 GB/s (20.0x), decode 5.03 vs 1.29 GB/s (3.9x) and 0.46 GB/s (11.0x); MIME base64 decode 8.61 GB/s vs base64 strip-then-decode 0.39 GB/s (22.3x); quoted-printable encode 2.0 GB/s (5.8x quoted_printable), decode 2.2 GB/s (9.0x). At 32 B on Zen 2: base64 encode 1.88 vs 1.18 GB/s (1.6x), decode 1.63 vs 0.75 GB/s (2.2x); Base32 encode 1.26 vs 0.75 GB/s (1.7x), decode 0.90 vs 0.49 GB/s (1.8x) against data-encoding. Apple M5 Max (NEON), 64 KiB: base64 encode 25.73 vs 5.04 GB/s (5.1x), decode 18.12 vs 4.63 GB/s (3.9x); Base32 encode 24.2 GB/s (6.5x data-encoding), decode 10.6 GB/s (3.1x data-encoding) |
| **Workload** | Criterion throughput over pseudo-random inputs of 32 B, 1 KiB, 64 KiB and 1 MiB (4 KiB to 1 MiB of Latin and Cyrillic text for quoted-printable). Base64 and Base32 write into caller-provided buffers, except the base32 crate, which always allocates; quoted-printable returns a new buffer for both crates. Encoders are measured in input bytes per second, decoders in output bytes per second, in GB/s (10^9 bytes). |
| **Metric** | throughput |
| **Hardware** | AMD EPYC Zen 2, 4-vCPU virtual machine (model not stated); Apple M5 Max |
| **Toolchain** | criterion 0.8; rustc not stated (Rust 1.93 or later needed for the comparison benches); default bench profile, no target-cpu flags (x86 kernels picked at runtime); no lockfile |
| **Measured** | 2026-09-28 |
| **Last commit** | 2026-11-23 |
| **Platforms** | NEON on aarch64 (compile time), SSSE3 and AVX2 on x86 and x86_64 (runtime detection); portable fallbacks on 32-bit ARM, RISC-V, PowerPC, s390x, wasm32 and others; MSRV 1.89 |
| **Install** | cargo add encodify |
| **Links** | [repository](https://github.com/stalwartlabs/encodify) · [documentation](https://docs.rs/encodify) · [benchmark](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md) |

## Verdict

On a 4-vCPU AMD EPYC Zen 2 VM, encodify encoded base64 11.0x and decoded it 9.6x faster than the base64 crate's default engine at 64 KiB, and ran Base32 4.8x (encode) and 3.9x (decode) faster than data-encoding and 20.0x and 11.0x faster than the base32 crate. At 32 bytes the leads shrink to 1.6x-2.6x. base64 0.23's opt-in SIMD engine was not in that comparison; an independent December 2026 run that included it still had encodify 1.7x-2.2x faster encoding and 1.2x-2.0x faster decoding at 64 KiB on Zen 5, Sapphire Rapids and Graviton4, so the base64 lead shrinks against it but does not disappear. The Base32, MIME and quoted-printable gains have no such caveat.

**Why tier B:** The README's criterion benchmarks are first-party (public code, CPUs named only as Apple M5 Max and an AMD EPYC Zen 2 VM); an independent benchmark in a competing crate's repository (yolow64, November 2026, CPU, rustc version and method stated) measured encodify against base64's scalar engine and found a similar 7.6x-8.6x lead at 64 KiB and 1 MiB.

## Use it when

- You handle mail or MIME: line-wrapped Base64, quoted-printable bodies and RFC 2047 headers, where it measured 5.8x-22x faster than the usual crates
- Base32 in bulk, where it beat data-encoding by 3.1x-6.5x and the base32 crate by 7x-20x at 64 KiB
- You use base64 with its default engine and want SIMD speed without changing engines per call site

## Skip it when

- You already use base64 0.23's Simd engine for plain Base64: encodify did not measure against it
- Inputs are a few dozen bytes, where the measured leads are 1.6x-2.6x and base64-simd was faster at decoding 32 B
- You need constant-time decoding of secrets: the README makes no constant-time claim

## How it is fast

SIMD kernels for Base64 and Base32 (NEON on aarch64, SSSE3 and AVX2 on x86 chosen at runtime) translate and validate a full vector of characters per step. MIME and folded Base64 is decoded by line-aware kernels that step over CRLF breaks instead of copying the text to strip them first, and quoted-printable scans for bytes that need escaping with SWAR and memchr. The portable fallbacks are table-driven: two Base64 symbols per 12-bit lookup when encoding, four pre-shifted tables when decoding. Output is appended to caller-owned buffers without zero-filling them.

## What it costs

- The SIMD kernels use unsafe code (the crate denies unsafe by default and allows it per module, with a SAFETY comment required on each block)
- MSRV 1.89
- A broad API for the mail protocol stack; for plain Base64 it is a larger dependency than base64

## Problems with the evidence

- First-party benchmark; the x86 machine is a 4-vCPU cloud VM whose exact CPU model is not given
- The base64 rows use base64's scalar general_purpose::STANDARD engine; base64 0.23's opt-in Simd engine, which base64's PR measured at 3.8x encode and 7.1x decode over that engine (see the base64 Simd engine entry), is not compared in the README (an independent run that does compare it is noted below)
- The README tables date from 1.0.0 (2026-09-28); the AVX2 Base32 kernel arrived in 1.0.2, so the Zen 2 Base32 numbers come from the SSSE3 kernel and may understate the current code
- 1.0.1 fixed --cfg encodify_scalar, which in 1.0.0 did not force the portable fallbacks; the README's fallback tables were published with 1.0.0
- The base32 crate allocates on every call while the other crates write into buffers, which inflates its gap
- An independent run in the base64-turbo README (criterion, one core of AWS c8a/c7i/c8g.large, about 2026-12-01, encodify 1.x) did compare encodify with base64 0.23's Simd engine at 64 KiB: encodify encoded 2.2x, 2.0x and 1.7x faster (29.9 vs 13.5, 18.2 vs 9.2 and 9.2 vs 5.5 GiB/s on Zen 5, Sapphire Rapids and Graviton4) and decoded 1.2x, 1.5x and 2.0x faster (33.4 vs 27.6, 21.5 vs 14.1, 10.3 vs 5.2 GiB/s) (ratios derived from page data); base64-turbo itself was faster than both.
- An independent run in the benchmarks README of yolow64, a competing base64 crate (snapshot of 2026-11-27, Intel Core i7-10700 with AVX2, Rust 1.99, one pinned core, medians of three processes), timed encodify 1.0.2 against base64 0.23.1's scalar GeneralPurpose engine: at 64 KiB encodify encoded 21.3 vs 2.5 GB/s (8.5x) and decoded 18.0 vs 2.1 GB/s (8.6x), and at 1 MiB 18.9 vs 2.5 (7.6x) and 16.2 vs 2.1 (7.7x), a little below the README's 11.0x and 9.6x on Zen 2 (ratios derived from page data); base64 0.23.1's Simd engine reached 10.0 and 12.2 GB/s at 64 KiB in the same run.

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-10</summary>

> Encoders are measured in bytes of input per second and decoders in bytes of output per second, in GB/s (10^9 bytes).
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> The base64 and base32 benchmarks write into caller-provided buffers (the `base32` crate always allocates); the quoted-printable benchmarks return a new buffer for both crates.
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> A 4-vCPU virtual machine; the other SIMD crates use their AVX2 code as well.
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | **encodify** | 1.88 GB/s | 16.47 GB/s | 19.17 GB/s | 17.95 GB/s | | base64 | 1.18 GB/s (1.6x) | 1.73 GB/s (9.5x) | 1.74 GB/s (11.0x) | 1.83 GB/s (9.8x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | **encodify** | 1.63 GB/s | 11.54 GB/s | 14.97 GB/s | 14.07 GB/s | | base64 | 0.75 GB/s (2.2x) | 1.57 GB/s (7.3x) | 1.56 GB/s (9.6x) | 1.63 GB/s (8.6x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | base64 (strip + decode) | 0.32 GB/s (3.2x) | 0.39 GB/s (14.9x) | 0.39 GB/s (22.3x) | 0.39 GB/s (21.6x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | **encodify** | 1.02 GB/s | 5.82 GB/s | 8.61 GB/s | 8.37 GB/s |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | **encodify** | 1.26 GB/s | 6.49 GB/s | 7.21 GB/s | 6.70 GB/s | | base32 (allocates) | 0.18 GB/s (7.0x) | 0.35 GB/s (18.5x) | 0.36 GB/s (20.0x) | 0.36 GB/s (18.6x) | | data-encoding | 0.75 GB/s (1.7x) | 1.43 GB/s (4.5x) | 1.51 GB/s (4.8x) | 1.49 GB/s (4.5x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | **encodify** | 0.90 GB/s | 4.27 GB/s | 5.03 GB/s | 4.81 GB/s | | base32 (allocates) | 0.34 GB/s (2.6x) | 0.46 GB/s (9.2x) | 0.46 GB/s (11.0x) | 0.45 GB/s (10.8x) | | data-encoding | 0.49 GB/s (1.8x) | 1.18 GB/s (3.6x) | 1.29 GB/s (3.9x) | 1.32 GB/s (3.7x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | Quoted-printable encode, Latin text | 6.1 GB/s (5.1x quoted_printable) | 2.0 GB/s (5.8x quoted_printable) | | Quoted-printable decode, Latin text | 5.3 GB/s (7.8x quoted_printable) | 2.2 GB/s (9.0x quoted_printable) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | Base32 encode | 24.2 GB/s (6.5x data-encoding) | 7.2 GB/s (4.8x data-encoding) | | Base32 decode | 10.6 GB/s (3.1x data-encoding) | 5.0 GB/s (3.9x data-encoding) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | **encodify** | 6.58 GB/s | 25.15 GB/s | 25.73 GB/s | 25.65 GB/s | | base64 | 3.90 GB/s (1.7x) | 5.12 GB/s (4.9x) | 5.04 GB/s (5.1x) | 5.02 GB/s (5.1x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | **encodify** | 6.08 GB/s | 17.70 GB/s | 18.12 GB/s | 18.12 GB/s | | base64 | 2.65 GB/s (2.3x) | 4.65 GB/s (3.8x) | 4.63 GB/s (3.9x) | 4.65 GB/s (3.9x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> | base64-simd | 2.35 GB/s (0.7x) | 4.99 GB/s (2.3x) | 5.09 GB/s (2.9x) | 5.20 GB/s (2.7x) |
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> and, to run the benchmarks against other crates (Rust 1.93 or later, because of `base64-turbo`), with the SIMD kernels, the SSSE3 kernels and the portable fallbacks:
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/README.md)

> black_box(base64::engine::general_purpose::STANDARD.encode_slice(input, &mut out)).ok();
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/benches/codec.rs)

> base32 = "0.5" base64 = "0.23"
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/Cargo.toml)

> ## [1.0.2] - 2026-10-02  ### Added - AVX2 base32 kernel.
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/CHANGELOG.md)

> `--cfg encodify_scalar` now forces the portable fallbacks
>
> — [github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e…](https://github.com/stalwartlabs/encodify/blob/41a0f765a7e258bd7c100e045897e5b74aa488d6/CHANGELOG.md)

> the same core. Encode / decode at **64 KiB**, in GiB/s:
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> | [encodify](https://crates.io/crates/encodify) | Rust | Fuzz | 29.9 / 33.4 | 18.2 / 21.5 | 9.2 / 10.3 |
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> | [base64](https://crates.io/crates/base64) | Rust | MIRI + Fuzz | 13.5 / 27.6 | 9.2 / 14.1 | 5.5 / 5.2 |
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> `c8a.large`: AMD EPYC 9R45 (Zen 5). `c7i.large`: Intel Xeon Platinum 8488C (Sapphire Rapids). `c8g.large`: AWS Graviton4 (Neoverse V2), NEON.
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> let std_engine = Simd::standard(GeneralPurposeConfig::new());
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/encoding_bench.rs)

> | base64-scalar | [`base64`](https://crates.io/crates/base64) 0.23.1 | `GeneralPurpose` (default features disabled for this engine) |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | encodify | [`encodify`](https://crates.io/crates/encodify) 1.0.2 | `base64::STANDARD`; `base64::MIME` for CRLF |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> - Intel Core i7-10700 (Comet Lake), Linux x86-64, AVX2/BMI2, no AVX-512. - Rust 1.99.0, release profile, fat LTO, one codegen unit.
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> the full 8-library tables below remain at the v0.4.0 snapshot (2026-11-27)
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> ### Large input throughput, GB/s (higher is better)  Encode:  | Input | yolow64 | base64-scalar | base64-simd-engine | base64-simd | base64-turbo | encodify | simdutf | Turbo-Base64 (default) | |---:|---:|---:|---:|---:|---:|---:|---:|---:| | 8192 | 23.0 | 2.5 | 10.1 | 10.8 | 21.0 | 21.4 | 19.4 | **23.8** | | 65536 | 23.3 | 2.5 | 10.0 | 10.7 | 21.1 | 21.3 | 19.2 | **23.5** | | 1048576 | **22.6** |…
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> Decode:  | Input | yolow64 | base64-scalar | base64-simd-engine | base64-simd | base64-turbo | encodify | simdutf | Turbo-Base64 (full) | |---:|---:|---:|---:|---:|---:|---:|---:|---:| | 8192 | **21.7** | 2.1 | 12.4 | 8.1 | 18.9 | 19.7 | 16.1 | 19.4 | | 65536 | **21.5** | 2.1 | 12.2 | 7.9 | 17.8 | 18.0 | 14.3 | 19.5 | | 1048576 | **21.5** | 2.1 | 10.7 | 7.7 | 15.9 | 16.2 | 12.8 | 16.2 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

</details>
