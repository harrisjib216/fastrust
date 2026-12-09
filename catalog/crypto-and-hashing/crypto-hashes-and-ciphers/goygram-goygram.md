# GoyGram (Telegram MTProto client for Python with a Rust core, PyPI: goygram)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3; AES-NI / ARMv8 crypto)` · `AGPL-3.0-only` · 🟢 active

> A Rust-core Telegram MTProto client whose hardware-AES IGE runs about 5x faster than tgcrypto; the 100x telethon contrast is its unaccelerated default.

| | |
|---|---|
| **Beats** | tgcrypto 1.2.5 (C, used by pyrogram) and telethon's default AES path for MTProto AES-256-IGE; other libraries' import time |
| **Claimed result** | AES-256-IGE 64 KiB: 1062.5 MB/s vs tgcrypto 204.3, pyrogram 202.4, telethon 10.8; 256 B 503.7 vs 151.3; cold import 77.2 ms vs telethon 342.0, pyrogram 461.5 |
| **Workload** | MTProto AES-256-IGE encryption of 256 B to 64 KiB buffers; cold import |
| **Metric** | MB/s; ms |
| **Hardware** | AMD Ryzen 9 5950X VPS, 6 vCPU, pinned to one CPU |
| **OS** | Linux |
| **Toolchain** | Python 3.11; goygram 0.8.4, tgcrypto 1.2.5, telethon 1.44.0, pyrogram 2.0.106 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Python 3.13+ wheels for Linux, Windows, macOS, Android |
| **Install** | pip install goygram |
| **Links** | [repository](https://github.com/GoyGram/GoyGram) · [documentation](https://pypi.org/project/goygram/) · [benchmark](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/benchmarks/README.md) |

## Verdict

benchmarks/README.md gives the setup: a 6-vCPU AMD Ryzen 9 5950X VPS, Python 3.11, medians pinned to one CPU, pinned library versions. AES-256-IGE runs at 1062.5 MB/s vs tgcrypto's 204.3 at 64 KiB (about 5.2x, derived from page data) and 503.7 vs 151.3 at 256 B. The gap comes from hardware AES instructions against tgcrypto's table-based software AES, as the authors say. The telethon figure (10.8 MB/s) is its default path without the optional cryptg extension, so the roughly 100x gap to telethon is against an unaccelerated fallback. The README's 'loads' rows have no rival figures, and cold-import times compare libraries of very different scope (aiogram and python-telegram-bot are Bot API clients). The tables were run on goygram 0.8.4 and Python 3.11, while the current package is 0.8.32 and needs Python 3.13+. The authors note that network RTT dominates a real client.

**Why tier C:** First-party; public scripts, versions and CPU stated, but no raw output and the measured version is old.

## Use it when

- You run many Telegram MTProto sessions and want crypto and TL parsing in native code

## Skip it when

- Your client is network-bound (RTT dominates)
- You need a permissive licence (AGPL-3.0)

## How it is fast

Dispatches AES-256-IGE to the CPU's AES instructions at runtime and parses TL objects natively into Python dicts.

## What it costs

- AGPL-3.0 licence

## Problems with the evidence

- Measured on 0.8.4 and Python 3.11
- telethon measured without cryptg
- Codec rows have no rival figures

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | goygram (Rust, AES-NI, built-in) | 503.7 | 969.3 | 1062.5 | | tgcrypto (C, separate install) | 151.3 | 198.6 | 204.3 | | pyrogram | 144.9 | 196.2 | 202.4 | | telethon (default) | 9.0 | 10.5 | 10.8 |
>
> — [github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d…](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/benchmarks/README.md)

> A single VPS (AMD Ryzen 9 5950X, 6 vCPU). Every table below was rerun on 0.8.4; values are medians of repeated runs pinned to one CPU.
>
> — [github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d…](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/benchmarks/README.md)

> tgcrypto 1.2.5 is table-based software AES. Network RTT still dominates a real client.
>
> — [github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d…](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/benchmarks/README.md)

> | cold import (ms) | **77.2** | 342.0 | 461.5 | 3016.3 | 142.8 |
>
> — [github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d…](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/README.md)

> | Python | 3.11 |
>
> — [github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d…](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/benchmarks/README.md)

> | Library | 256 B | 4 KiB | 64 KiB |
>
> — [github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d…](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/benchmarks/README.md)

> Python 3.13 and newer
>
> — [github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d…](https://github.com/GoyGram/GoyGram/blob/2510714f85272ef354425f62b818ac5227d683cf/README.md)

</details>
