# rapid_crypto (drop-in native hashing for Dart's package:crypto)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Dart and Flutter packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Dart FFI through native assets)` · `MIT` · 🟢 active

> A drop-in for Dart's package:crypto that hashes in Rust with the CPU's SHA instructions; 12-15x faster SHA-1/SHA-256/HMAC on an iPhone 16 Pro.

| | |
|---|---|
| **Beats** | package:crypto, the Dart team's pure-Dart MD5/SHA/HMAC package |
| **Claimed result** | iPhone 16 Pro, Flutter release build, package:crypto vs rapid_crypto: SHA-256 64 B 0.76 vs 0.05 µs (15x), 1 MB 4.90 vs 0.41 ms (12x), 100 MB streamed file 498 vs 42 ms (12x); SHA-1 1 MB 4.49 vs 0.37 ms (12x); SHA-512 1 MB 3.34 vs 0.60 ms (5.6x); MD5 1 MB 2.22 vs 1.28 ms (1.7x); HMAC-SHA256 64 B 1.95 vs 0.13 µs (15x) |
| **Workload** | Hash 64-byte and 1 MB buffers and stream a 100 MB file through each algorithm, and HMAC a 64-byte message, in a Flutter release build. |
| **Metric** | time per operation |
| **Hardware** | iPhone 16 Pro |
| **OS** | iOS |
| **Toolchain** | Flutter release build (version not stated); ARMv8 SHA instructions, SHA-NI on x86 |
| **Measured** | 2026 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Dart and Flutter native targets; software fallback where the CPU lacks SHA instructions |
| **Install** | dart pub add rapid_crypto, then import package:rapid_crypto/rapid_crypto.dart instead of package:crypto/crypto.dart |
| **Links** | [repository](https://github.com/vishaaalls/rapid_crypto) · [documentation](https://pub.dev/packages/rapid_crypto) · [benchmark](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md) |

## Verdict

On an iPhone 16 Pro, SHA-256, SHA-1 and HMAC-SHA256 are 12-15x faster than package:crypto from 64-byte messages to a 100 MB streamed file, SHA-512 5.6x and MD5 1.7x. The large gains come from the CPU's SHA instructions; MD5, which has none, shows the plain native-vs-Dart difference.

**Why tier C:** First-party; the benchmark program is in the repository, but there is no raw output, Flutter version or run count, and the Mac numbers are only described as about the same.

## Use it when

- Flutter apps hashing files or many messages (checksums, content addressing, HMAC signing)
- Code already on package:crypto that wants a faster drop-in with the same Digest and Hash types

## Skip it when

- MD5-heavy work, where the gain is only 1.7x
- Dart web targets, which the FFI build does not cover

## How it is fast

package:crypto implements the compression functions in Dart with 32-bit integer arithmetic. rapid_crypto hands buffers to Rust over FFI, where SHA-1 and SHA-256 use ARMv8 or SHA-NI instructions and SHA-512 uses ARMv8.2 SHA-512 instructions when present, with a runtime check and software fallback; HMAC runs entirely in one native call.

## What it costs

- Native libraries per platform instead of pure Dart
- Only the hashes and HMAC; other package:crypto users keep the Dart implementation

## Problems with the evidence

- Only phone numbers are published; Android and x86 gains depend on the CPU's SHA extensions
- First-party, no run counts or raw output

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> **package:crypto, faster.** A drop-in replacement that computes MD5, SHA-1,
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> iPhone 16 Pro, Flutter release build:
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> | SHA-256, 64 B | 0.76 µs | 0.05 µs | **15x** |
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> | SHA-256, 1 MB | 4.90 ms | 0.41 ms | **12x** |
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> | SHA-256, 100 MB file (streamed) | 498 ms | 42 ms | **12x** |
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> | SHA-1, 1 MB | 4.49 ms | 0.37 ms | **12x** |
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> | SHA-512, 1 MB | 3.34 ms | 0.60 ms | **5.6x** |
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> | MD5, 1 MB | 2.22 ms | 1.28 ms | 1.7x |
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> | HMAC-SHA256, 64 B | 1.95 µs | 0.13 µs | **15x** |
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> The Apple M4 Mac numbers are about the same (`bench/bin/bench.dart`).
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

> **MD5** has no CPU instructions, so its gain is just native code vs Dart.
>
> — [github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53da…](https://github.com/vishaaalls/rapid_crypto/blob/dbca73ef6e604e6d773c12f53dab226820e6d1d6/README.md)

</details>
