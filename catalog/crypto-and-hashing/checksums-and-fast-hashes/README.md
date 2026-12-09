# Checksums and fast hashes

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** crc32 and std's DefaultHasher.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@node-rs/xxhash (xxHash for Node.js, against xxhashjs)**](napi-rs-node-rs-xxhash.md) | Node.js binding of xxhash-rust (XXH32, XXH64, XXH3); 7.5x-528x faster than pure-JavaScript xxhashjs in its own benchmark, and only 5-16% ahead of an older C++ addon. | C | ✅ Holds up |
| [**adler32furious (SIMD Adler-32 checksum)**](srijs-adler32furious.md) | Runtime-dispatched SIMD Adler-32 at 51 to 101 GiB/s on 1 MiB inputs, 5x to 10x adler2 and 1.1x to 2.5x simd-adler32. | C | ✅ Holds up |
| [**blake3-wasm-rs**](unebaguette-blake3-wasm.md) | The blake3 crate compiled to WebAssembly with SIMD: about 20x-35x the throughput of @noble/hashes on large inputs, level with awasm-noble single-threaded. | C | ✅ Holds up |
| [**cksfv.rs (Rust reimplementation of the cksfv SFV checker)**](althonos-cksfv-rs.md) | Drop-in Rust cksfv that hashes a 1.6 GiB file 12.59x faster than the C original by using crc32fast's carry-less-multiply CRC32. | C | ✅ Holds up |
| [**crc-turbo-rs (every CRC up to 64 bits, SIMD-folded, safe Rust)**](tee-git-com-hacer-bark-crc-turbo.md) | Any CRC up to 64 bits at about 66 GiB/s: 10x to 18x the crc crate, level with crc32fast on CRC-32. | C | ✅ Holds up |
| [**cyclic-poly-23 (cyclic polynomial rolling hash, against the adler32 crate)**](code-alienscience-org-alienscience-cyclic-poly-23.md) | Cohen's cyclic-polynomial (buzhash-style) rolling hash: 7x faster than adler32's rolling mode, slower than Adler32 on whole blocks. | C | ✅ Holds up |
| [**TentHash (160-bit non-cryptographic fingerprint hash)**](cessen-tenthash.md) | Simple, conservatively designed 160-bit non-cryptographic hash for data fingerprints; 9.0 GB/s vs 1.9 GB/s for SHA2-256, but far slower than xxHash3. | C | ✅ Holds up |
| [**simd-adler32 (SIMD Adler-32 checksum)**](mcountryman-simd-adler32.md) | SIMD Adler-32 checksum, about 6x faster than adler2 on an Apple M3 Pro; the README's 36x to 85x figures are 2021 runs against adler 1.0.2. | A | 🟡 Holds up in part |
| [**t1ha (Fast Positive Hash, Rust port)**](flier-rust-t1ha.md) | Rust port of the t1ha hash: 106.59 GB/s against 6.27 GB/s for std's SipHash in an independent run, but only with target-cpu=native enabling its AES path. | B | 🟡 Holds up in part |
| [**@node-rs/crc32 (CRC-32 and CRC-32C for Node.js)**](napi-rs-node-rs-crc32.md) | Rust CRC-32/CRC-32C for Node.js whose published 2020 lead over a C++ addon and JavaScript code predates Node.js's own native zlib.crc32() and zlib.crc32c(), against which no numbers are published. | C | 🟡 Holds up in part |
| [**crc-fast (SIMD CRC-16/32/64 for all catalogued variants)**](awesomized-crc-fast-rust.md) | SIMD CRC for every CRC-16/32/64 variant, reaching ~111 GiB/s on AVX-512 servers; the '>220X' headline compares against crc's slowest default. | C | 🟡 Holds up in part |
| [**crc32fast (SIMD CRC-32/IEEE)**](srijs-rust-crc32fast.md) | CRC-32/IEEE with runtime-selected PCLMULQDQ or ARMv8 CRC instructions; 7.3 GB/s in its own table, far ahead of table-driven CRC. | C | 🟡 Holds up in part |
| [**crc64fast (SIMD CRC-64/XZ)**](tikv-crc64fast.md) | TiKV's SIMD CRC-64/XZ, about 56x the crc crate's default table in a 2019 measurement, closer to 10x against crc's slice-by-16 mode. | C | 🟡 Holds up in part |
| [**crc64fast-nvme (SIMD CRC-64/NVME)**](awesomized-crc64fast-nvme.md) | SIMD CRC-64/NVME (the AWS S3 checksum) forked from TiKV's crc64fast, with an inherited table showing about 56x over the crc crate; now deprecated in favour of crc-fast-rust. | C | 🟡 Holds up in part |
| [**fastmurmur3 (MurmurHash3 x64 128-bit)**](kurtbuilds-fastmurmur3.md) | MurmurHash3 x64-128 in Rust; 8.4x faster than the murmur3 crate on one 43-byte constant, but its "fastest hash" claim is untested beyond that input. | C | 🟡 Holds up in part |
| [**highway (HighwayHash)**](nickbabcock-highway-rs.md) | Keyed HighwayHash with AVX2, SSE4.1 and NEON: 19.5 GB/s on 64 KiB, 3.1x std's SipHash, but 3.9x slower than SipHash on 1-byte inputs. | C | 🟡 Holds up in part |
| [**twox-hash (xxHash64, XXH3)**](shepmaster-twox-hash.md) | Pure-Rust xxHash (XXH32, XXH64, XXH3) that matches the C library; its only published win over a std hasher is a 2017 table against SipHash-2-4. | C | 🟡 Holds up in part |
| [**fast-md5-web (browser file MD5 via the RustCrypto md-5 crate in WebAssembly, with a Web Worker pool)**](xuehua-s-rust-wasm-calculate-file-md5.md) | WebAssembly MD5 for browser uploads that claims ~8x over spark-md5 on one thread and ~16x with a worker pool, shown only in a screenshot. | D | 🟡 Holds up in part |
| [**highwayhash (bindings to Google's C++ HighwayHash)**](vks-highwayhash-rs.md) | Early-stage nightly-only bindings to Google's C++ SipHash, SipHash-1-3 and HighwayHash; the speed claims are upstream's, unmeasured here. | D | 🟡 Holds up in part |
| [**seahash (SeaHash)**](gitlab-redox-os-org-redox-os-seahash.md) | Portable 64-bit hash claimed at 13x SipHash and ahead of xxHash; measured in 2026 at 1.4x std's SipHash on long inputs, slower on short strings, and far behind XXH3. | A | ❌ Doesn't hold up |
