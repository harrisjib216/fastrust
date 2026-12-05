# Checksums and fast hashes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** crc32 and std's DefaultHasher.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**simd-adler32 (SIMD Adler-32 checksum)**](mcountryman-simd-adler32.md) | SIMD Adler-32 checksum, about 6x faster than adler2 on an Apple M3 Pro; the README's 36x to 85x figures are 2021 runs against adler 1.0.2. | A | 🟡 Holds up in part |
| [**crc-fast (SIMD CRC-16/32/64 for all catalogued variants)**](awesomized-crc-fast-rust.md) | SIMD CRC for every CRC-16/32/64 variant, reaching ~111 GiB/s on AVX-512 servers; the '>220X' headline compares against crc's slowest default. | C | 🟡 Holds up in part |
| [**crc32fast (SIMD CRC-32/IEEE)**](srijs-rust-crc32fast.md) | CRC-32/IEEE with runtime-selected PCLMULQDQ or ARMv8 CRC instructions; 7.3 GB/s in its own table, far ahead of table-driven CRC. | C | 🟡 Holds up in part |
| [**twox-hash (xxHash64, XXH3)**](shepmaster-twox-hash.md) | Pure-Rust xxHash (XXH32, XXH64, XXH3) that matches the C library; its only published win over a std hasher is a 2017 table against SipHash-2-4. | C | 🟡 Holds up in part |
