# libcrux (libcrux-ml-kem, formally verified ML-KEM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (portable, AVX2 and NEON code verified with hax and F*), plus HACL*-derived SHA-3` · `Apache-2.0` · 🟢 active

> Formally verified ML-KEM in Rust: 1.4-1.7x RustCrypto ml-kem's ML-KEM-768 rate in an independent run, but aws-lc-rs and graviola are faster still.

| | |
|---|---|
| **Beats** | RustCrypto ml-kem 0.3.3 on a Ryzen 9 7940HS and an Apple M2 (graviola's benchmark, with aws-lc-rs 1.18.2 and graviola 0.4.4 in the same table); PQClean, BoringSSL and CIRCL in Cryspen's own January 2024 comparison |
| **Claimed result** | Ryzen 9 7940HS, ML-KEM-768 keygen+encaps+decaps: libcrux-ml-kem 21,711 vs RustCrypto 12,676 KEM/sec (aws-lc-rs 31,845, graviola 59,081); per operation, key generation 17.254 vs 25.925 µs, encapsulation 14.439 vs 25.189 µs, decapsulation 14.699 vs 27.334 µs. Apple M2: 21,886 vs 15,609 KEM/sec (aws-lc-rs 35,843, graviola 49,328). Cryspen's January 2024 table on an M1 Pro, libcrux vs PQClean, BoringSSL and CIRCL in µs: key generation 28.336 vs 30.387, 32.051 and 39.783; encapsulation 29.222 vs 38.688, 28.131 and 44.874; decapsulation 31.635 vs 43.072, 33.777 and 50.025. Ratios: 1.71x RustCrypto on the Ryzen and 1.40x on the M2; aws-lc-rs 1.47x and graviola 2.72x libcrux on the Ryzen (derived from page data) |
| **Workload** | graviola-bench mlkem768: a full ML-KEM-768 round (key generation, encoding and decoding the encapsulation key, encapsulation, decapsulation) per iteration, plus separate key generation, encapsulation (including public-key parsing) and decapsulation groups; libcrux is given 64 and 32 bytes from getrandom per call. Cryspen's 2024 table: Kyber768/ML-KEM-768 key generation, encapsulation and decapsulation latency. |
| **Metric** | throughput |
| **Hardware** | Framework 16 laptop with AMD Ryzen 9 7940HS and MacBook Pro M2 (2022) (graviola); M1 Pro MacBook and Intel Core i5-8350U (Cryspen 2024 blog) |
| **OS** | Linux on the x86_64 laptop and macOS on the M2 (graviola); macOS and Linux (Cryspen blog) |
| **Toolchain** | graviola-bench: criterion, thin LTO in profile.bench, no rustc version or target-cpu stated; Cryspen blog: not stated |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any target (portable code); AVX2 backend compiled on x86_64 and chosen at runtime; NEON backend on aarch64 |
| **Install** | cargo add libcrux-ml-kem |
| **Links** | [repository](https://github.com/celabshq/libcrux) · [documentation](https://docs.rs/libcrux-ml-kem) · [benchmark](https://jbp.io/graviola/) |

## Verdict

Against the Rust default it holds: in graviola's independent run libcrux-ml-kem 0.0.11 completes 21,711 ML-KEM-768 keygen+encaps+decaps cycles per second against 12,676 for RustCrypto's ml-kem on a Ryzen 9 7940HS (1.7x) and 21,886 against 15,609 on an M2 (1.4x). Cryspen's 2024 claim of being as efficient as other implementations out there no longer holds against the C-backed and assembly-backed Rust options: aws-lc-rs (BoringSSL's descendant) does 31,845 on the same machine and graviola 59,081.

**Why tier B:** The comparison with RustCrypto, aws-lc-rs and graviola is a third-party criterion run (graviola's author) with public benchmark code, CPUs and a Cargo.lock, but no rustc version or run date; Cryspen's own 2024 table and the repository's PERFORMANCE.md are first-party, with CPUs but no toolchain.

## Use it when

- You need ML-KEM in pure Rust (no C toolchain) and want more speed than RustCrypto's ml-kem
- Formal verification (secret independence, panic freedom, functional correctness) of the ML-KEM code itself is a requirement
- no_std or embedded targets, where the portable implementation still applies

## Skip it when

- Raw ML-KEM throughput is what matters: aws-lc-rs did 1.47x and graviola 2.72x libcrux's rate on the Ryzen 9 7940HS
- You are already on rustls with aws-lc-rs, which ships ML-KEM hybrids in its provider
- You need a 1.0 API: every libcrux crate is still versioned below 0.1

## How it is fast

Each parameter set has a portable implementation plus AVX2 and NEON versions, chosen by runtime CPU detection; on x86_64 a 4-way AVX2 Keccak runs four SHAKE instances at once, which matters because SHAKE dominates ML-KEM's sampling. The arithmetic uses signed Barrett and Montgomery reduction with reductions postponed until just before overflow, and avoids domain conversions until serialization. The code is written in Rust and its secret independence, panic freedom and functional correctness are proved through hax and F*.

## What it costs

- Pre-release crates (versions below 0.1); the maintainers ask production users to get in touch
- Slower than the assembly-backed options (aws-lc-rs, graviola) in exchange for verified Rust source

## Problems with the evidence

- graviola's report pages are overwritten when the author reruns them and carry no run date or rustc version; the copies cited were served with Last-Modified 2026-11-06
- Graviola's author maintains graviola and rustls, and graviola tops this row; its x86_64 ML-KEM result is marked as using AVX-512
- libcrux-ml-kem 0.0.12 (2026-11-19) is newer than the 0.0.11 measured
- Cryspen's 2024 table predates FIPS 203's final text and compares against C (PQClean, BoringSSL) and Go (CIRCL) libraries rather than Rust crates; it used a 168*5-byte rejection-sampling seed, which the post says makes libcrux slightly slower
- PERFORMANCE.md in the repository (M1 MacBook Air, 2024) shows BoringSSL encapsulating faster than libcrux (28.7323 vs 36.31 µs)

## Evidence

<details>
<summary>35 quotes from the sources, checked 2026-12-08</summary>

> ML-KEM-768
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> libcrux-ml-kem 21,711 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 12,676 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 31,845 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 59,081 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> libcrux-ml-kem 21,886 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> rustcrypto 15,609 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 35,843 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> graviola 49,328 KEM/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> libcrux-ml-kem version: libcrux-ml-kem 0.0.11
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Framework 16 with AMD Ryzen 9 7940HS CPU
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Macbook Pro M2 (2022)
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> name = "ml-kem" version = "0.3.3"
>
> — [jbp.io/graviola/reports/x86_64/Cargo.lock](https://jbp.io/graviola/reports/x86_64/Cargo.lock)

> Slope 17.192 µs 17.254 µs 17.324 µs
>
> — [jbp.io/graviola/reports/x86_64/mlkem768-keygen/libcrux-ml-kem/repor…](https://jbp.io/graviola/reports/x86_64/mlkem768-keygen/libcrux-ml-kem/report/index.html)

> Slope 25.841 µs 25.925 µs 26.023 µs
>
> — [jbp.io/graviola/reports/x86_64/mlkem768-keygen/rustcrypto/report/in…](https://jbp.io/graviola/reports/x86_64/mlkem768-keygen/rustcrypto/report/index.html)

> Slope 14.410 µs 14.439 µs 14.477 µs
>
> — [jbp.io/graviola/reports/x86_64/mlkem768-encaps/libcrux-ml-kem/repor…](https://jbp.io/graviola/reports/x86_64/mlkem768-encaps/libcrux-ml-kem/report/index.html)

> Slope 25.073 µs 25.189 µs 25.310 µs
>
> — [jbp.io/graviola/reports/x86_64/mlkem768-encaps/rustcrypto/report/in…](https://jbp.io/graviola/reports/x86_64/mlkem768-encaps/rustcrypto/report/index.html)

> Slope 14.640 µs 14.699 µs 14.765 µs
>
> — [jbp.io/graviola/reports/x86_64/mlkem768-decaps/libcrux-ml-kem/repor…](https://jbp.io/graviola/reports/x86_64/mlkem768-decaps/libcrux-ml-kem/report/index.html)

> Slope 27.190 µs 27.334 µs 27.481 µs
>
> — [jbp.io/graviola/reports/x86_64/mlkem768-decaps/rustcrypto/report/in…](https://jbp.io/graviola/reports/x86_64/mlkem768-decaps/rustcrypto/report/index.html)

> // combined operation: keygen, encaps-encode, encaps-decode, encaps, decaps
>
> — [github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f052…](https://github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f05293/graviola-bench/benches/mlkem768.rs)

> black_box(mlkem768::decapsulate(&decaps, &ciphertext));
>
> — [github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f052…](https://github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f05293/graviola-bench/benches/mlkem768.rs)

> Karthikeyan Bhargavan, Franziskus Kiefer, Goutam Tamvada · 16 January 2024
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> Our implementation is among the fastest portable implementations that we know of
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> our implementation is not only formally verified, but also as efficient as other implementations out there.
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> MacOS M1 Pro libcrux PQClean BoringSSL Circl
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> Key generation 28.336 30.387 32.051 39.783
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> Encapsulation 29.222 38.688 28.131 44.874
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> Decapsulation 31.635 43.072 33.777 50.025
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> Note that we use a rejection sampling seed size of 168 * 5 .
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> we separately implemented a verified 256-bit SIMD variant of SHA-3 in HACL* that allows performing four SHAKE operations at once.
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> Using signed Barrett and Montgomery reduction.
>
> — [cryspen.com/post/ml-kem-implementation/](https://cryspen.com/post/ml-kem-implementation/)

> | BoringSSL |               33.8152 |              28.7323 |              35.2664 |
>
> — [github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c787…](https://github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c7873f1fb2/libcrux-ml-kem/src/PERFORMANCE.md)

> | libcrux   |               30.671  |              36.31   |              36.3    |
>
> — [github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c787…](https://github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c7873f1fb2/libcrux-ml-kem/src/PERFORMANCE.md)

> In addition, the above functions perform CPU feature detection at runtime to ensure the most efficient implementation for the given platform is selected.
>
> — [github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c787…](https://github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c7873f1fb2/libcrux-ml-kem/README.md)

> libcrux is in pre-release (all of its crates are versioned < `0.1`).
>
> — [github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c787…](https://github.com/celabshq/libcrux/blob/5669b5db513996f66559c02ce943b7c7873f1fb2/Readme.md)

</details>
