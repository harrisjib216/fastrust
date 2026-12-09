# shircrypt (MTProto AES-IGE/CTR/CBC crypto for Python in Rust, TgCrypto replacement)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `MIT` · 🟢 active

> MTProto crypto for Python Telegram clients using hardware AES, 2.5-12x faster than TgCrypto's software AES on large buffers.

| | |
|---|---|
| **Beats** | TgCrypto (C extension used by Pyrogram/Telethon-style MTProto clients), with hashlib for the KDF |
| **Claimed result** | 64 KiB buffers: CTR-256 827 vs 70 MB/s (11.84x), CBC-256 decrypt 603 vs 82 MB/s (7.36x), CBC-256 encrypt 322 vs 80 MB/s (4.02x), IGE-256 encrypt 314 vs 81 MB/s (3.89x), IGE-256 decrypt 196 vs 78 MB/s (2.49x); 1 KiB MTProto 2.0 message (KDF + IGE) 22.08 vs 31.56 us (1.44x); geometric mean of 30 cases 4.67x |
| **Workload** | AES-256 IGE/CBC/CTR encryption and decryption of 64 KiB buffers and end-to-end MTProto 2.0 message encryption from Python |
| **Metric** | throughput (MB/s) and per-message latency, single core |
| **Hardware** | Intel Xeon E5-2620 v4, pinned to one core |
| **OS** | Linux x86_64 |
| **Toolchain** | Python 3.11.18 |
| **Last commit** | 2026-12-07 |
| **Platforms** | abi3 wheels for CPython 3.11+ |
| **Install** | pip install shircrypt |
| **Links** | [repository](https://github.com/vicious-cycle/shircrypt) · [documentation](https://pypi.org/project/shircrypt/) · [benchmark](https://github.com/vicious-cycle/shircrypt/blob/7be9c5541defa242c610c4a661c923d9153df314/README.md#benchmarks) |

## Verdict

TgCrypto runs AES in portable C at about 70-80 MB/s here, so a Rust core using AES-NI being 2.5x-11.8x faster on 64 KiB buffers is expected; the parallelizable modes (CTR, CBC decrypt) gain most and the serial ones (IGE, CBC encrypt) least. A full 1 KiB MTProto message is only 1.44x faster because the KDF and call overhead dominate. Both were pinned to one core, so the gain is not from threads.

**Why tier A:** First-party; the benchmark script is public, and the README states the CPU (Xeon E5-2620 v4), single-core pinning, Python 3.11.18, Linux and 7 interleaved rounds.

## Use it when

- Telegram MTProto clients (Pyrogram-style) moving large files or many messages

## Skip it when

- Small messages dominate: end-to-end gain is about 1.4x
- You already use cryptography/OpenSSL with AES-NI for the cipher work

## How it is fast

AES rounds use AES-NI or ARMv8 Crypto instructions instead of TgCrypto's portable C implementation; IGE chaining, the MTProto KDF and buffer handling run in Rust, and the GIL is released on buffers of 4 KiB and up.

## What it costs

- Falls back to the cryptography package when the native module is unavailable

## Problems with the evidence

- Baseline is a software AES; libraries using AES-NI (OpenSSL, cryptography) would be much closer
- Old Broadwell-era Xeon test machine

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> **shircrypt** is **4.67x faster** than `TgCrypto` overall (geometric mean across 30 cases: **5.11x** on buffers >= 64 KiB, **3.93x** on buffers <= 1 KiB).
>
> — [github.com/vicious-cycle/shircrypt/blob/7be9c5541defa242c610c4a661c…](https://github.com/vicious-cycle/shircrypt/blob/7be9c5541defa242c610c4a661c923d9153df314/README.md)

> | **CTR-256** (64 KiB) | **827 MB/s** | 70 MB/s | **11.84x** | | **CBC-256 decrypt** (64 KiB) | **603 MB/s** | 82 MB/s | **7.36x** | | **CBC-256 encrypt** (64 KiB) | **322 MB/s** | 80 MB/s | **4.02x** | | **IGE-256 encrypt** (64 KiB) | **314 MB/s** | 81 MB/s | **3.89x** | | **IGE-256 decrypt** (64 KiB) | **196 MB/s** | 78 MB/s | **2.49x** | | **E2E 1 KiB MTProto 2.0 msg** (KDF + IGE) | **22.08 us*…
>
> — [github.com/vicious-cycle/shircrypt/blob/7be9c5541defa242c610c4a661c…](https://github.com/vicious-cycle/shircrypt/blob/7be9c5541defa242c610c4a661c923d9153df314/README.md)

> Benchmarks pinned to a single core on Intel Xeon E5-2620 v4 (Python 3.11.18, Linux x86_64, 7 interleaved rounds).
>
> — [github.com/vicious-cycle/shircrypt/blob/7be9c5541defa242c610c4a661c…](https://github.com/vicious-cycle/shircrypt/blob/7be9c5541defa242c610c4a661c923d9153df314/README.md)

</details>
