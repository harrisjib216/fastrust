# fast-paseto (PASETO tokens, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core (PyO3) with a Python API` · `MIT` · 🟢 active

> Rust PASETO for Python; v4.local tokens 4.4-5.3x faster than pyseto but 2.1-3.1x vs libsodium-based libraries, and signing is no faster.

| | |
|---|---|
| **Beats** | pyseto (pure Python on pyca/cryptography); also python-paseto and pypaseto (libsodium via pysodium), and PyJWT for reference |
| **Claimed result** | Times slower than fast-paseto (pyseto / python-paseto / pypaseto): v4.local encode 4.4x / 2.1x / 3.0x; v4.local decode 5.3x / 2.4x / 3.1x; v4.public verify 2.9x / 2.5x / 2.5x; v4.public sign 1.1x / 0.9x / 0.9x. Absolute: v4.local encode 4.33 µs vs 19.0 µs (pyseto); verify 34.9 µs vs 99.9 µs |
| **Workload** | Per-operation timings for PASETO v4 tokens with the same claims dict, JSON serialization included: key generation, v4.local encrypt/decrypt and v4.public sign/verify. |
| **Metric** | latency |
| **Hardware** | Intel Core i7-13xxH laptop CPU |
| **OS** | Windows 11 |
| **Toolchain** | Python 3.11, release build |
| **Last commit** | 2026-12-03 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install fast-paseto |
| **Links** | [repository](https://github.com/CodingCogs-OSS/Fast-Paseto) · [documentation](https://pypi.org/project/fast-paseto/) · [benchmark](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md) |

## Verdict

The table supports a Rust speedup on symmetric v4.local tokens, but the summary overstates it. Encode/decode is 4.4x and 5.3x faster than pyseto, yet only 2.1-3.1x faster than python-paseto and pypaseto, not '4-5x faster than the other PASETO libraries'. Ed25519 verification is 2.5-2.9x faster. Signing is a wash, with the libsodium libraries about 10% ahead.

**Why tier C:** First-party; the benchmark script is in the repository and Python version and OS are stated, but the CPU is given only as 'i7-13xxH' and library versions are not listed.

## Use it when

- You issue or validate many v4.local (symmetric) PASETO tokens per request
- You verify v4.public tokens at high rates

## Skip it when

- Your cost is v4.public signing, which was no faster than the libsodium-based libraries
- Token handling is a negligible share of request time

## How it is fast

Claims are serialized and the token is encrypted, MACed, encoded and parsed in one Rust call; pyseto builds the token in Python around separate pyca/cryptography calls. For Ed25519 signing all libraries spend most of the time in the same primitive, so there is nothing to gain.

## What it costs

- A compiled dependency, but no libsodium system library needed
- Version 1.0.0 of a young project

## Problems with the evidence

- First-party numbers on one Windows laptop
- The README's '4-5x faster than the other PASETO libraries' holds only against pyseto

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Measured on Python 3.11 / Windows 11 (i7-13xxH) with a release build.
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | v4.local encode | **4.33 µs** | 19.0 µs | 8.98 µs | 13.1 µs | 9.28 µs |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | v4.local decode | **4.02 µs** | 21.5 µs | 9.68 µs | 12.6 µs | 11.4 µs |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | v4.public decode (verify) | **34.9 µs** | 99.9 µs | 86.4 µs | 87.6 µs | 94.1 µs |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | Operation | pyseto | python-paseto | pypaseto | PyJWT |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | v4.local encode | 4.4x | 2.1x | 3.0x | 2.1x |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | v4.local decode | 5.3x | 2.4x | 3.1x | 2.8x |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | v4.public encode (sign) | 1.1x | 0.9x | 0.9x | 1.0x |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> | v4.public decode (verify) | 2.9x | 2.5x | 2.5x | 2.7x |
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> Symmetric paths are where the Rust core pays off most: 4-5x faster than the other PASETO   libraries on encode/decode
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

> Ed25519 **signing** is a wash. The libsodium-backed libraries edge ahead by roughly 10%,
>
> — [github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51…](https://github.com/CodingCogs-OSS/Fast-Paseto/blob/e5a7d0ed881d55d1ecd76b51c8730a86fb5013ea/README.md)

</details>
