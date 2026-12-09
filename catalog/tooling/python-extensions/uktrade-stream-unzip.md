# stream-unzip (streaming ZIP reader for Python; ZipCrypto decryption in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Python with a Rust (PyO3) extension` · `MIT` · 🟢 active

> Streaming Python ZIP reader whose Rust ZipCrypto decrypter is said to be ~10x faster than zipfile's, with no numbers published.

| | |
|---|---|
| **Beats** | Python's standard-library zipfile module, whose legacy ZipCrypto decrypter is written in pure Python |
| **Claimed result** | Decrypting ZipCrypto approximately 10 times faster than Python's zipfile module (no measurements published) |
| **Workload** | Decrypting a legacy (ZipCrypto / Zip 2.0) password-protected ZIP member while streaming. |
| **Metric** | time |
| **Toolchain** | PyO3 0.29 extension built with maturin |
| **Measured** | 2024-10 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython 3.8+ wheels on PyPI and conda-forge |
| **Install** | pip install stream-unzip |
| **Links** | [repository](https://github.com/uktrade/stream-unzip) · [documentation](https://stream-unzip.docs.trade.gov.uk/) · [benchmark](https://github.com/uktrade/stream-unzip/blob/eafe657c961f488e6f4728e9a482ea063152f6da/README.md) |

## Verdict

Since October 2024 stream-unzip decrypts legacy ZipCrypto archives with a small PyO3 extension, and its README says this is approximately 10 times faster than Python's zipfile. That is plausible, since zipfile updates the three ZipCrypto keys byte by byte in Python, but the project publishes no measurement, file size, Python version or machine behind the figure. The Rust part covers only this one legacy cipher; Deflate, Deflate64, AES and BZip2 handling go through other Python dependencies.

**Why tier D:** Directional: a single first-party sentence with no published benchmark, data or environment.

## Use it when

- Streaming legacy password-protected ZIPs, or ZIPs zipfile cannot read (Deflate64, AES), without loading them into memory

## Skip it when

- Unencrypted ZIPs, where the Rust code is not involved
- New archives: ZipCrypto is cryptographically broken, so prefer AES encryption

## How it is fast

The ZipCrypto key schedule and per-byte XOR keystream run in a compiled PyO3 function over whole chunks, instead of zipfile's per-byte loop in Python.

## Problems with the evidence

- No benchmark published for the 10x
- Only the ZipCrypto decrypter is in Rust

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> - Legacy-encrypted / password-protected ZIP files. This is also known as ZipCrypto/Zip 2.0. Decrypting ZipCrypto with stream-unzip is approximately 10 times faster than Python's zipfile module.
>
> — [github.com/uktrade/stream-unzip/blob/eafe657c961f488e6f4728e9a482ea…](https://github.com/uktrade/stream-unzip/blob/eafe657c961f488e6f4728e9a482ea063152f6da/README.md)

> // ZipCrypto key initialization vector and constants
>
> — [github.com/uktrade/stream-unzip/blob/eafe657c961f488e6f4728e9a482ea…](https://github.com/uktrade/stream-unzip/blob/eafe657c961f488e6f4728e9a482ea063152f6da/src/lib.rs)

</details>
