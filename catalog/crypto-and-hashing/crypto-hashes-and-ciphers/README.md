# Cryptographic hashes and ciphers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** The RustCrypto crates (sha2, aes-gcm and friends).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**dryoc (pure-Rust libsodium-compatible crypto with SIMD and asm! kernels)**](brndnmtthws-dryoc.md) | Pure-Rust libsodium replacement: 2.7x libsodium's secretbox and 4.3x its Poly1305 throughput on a Xeon 6975P-C, measured in the same binary. | A | ✅ Holds up |
| [**rscrypto (pure-Rust cryptography, hashes and checksums)**](loadingalias-rscrypto.md) | One pure-Rust crate for hashes, checksums, AEADs, signatures and post-quantum KEMs; beats the fastest rival crate at 65% of 8,253 points, 1.37x geomean on Intel Linux. | A | ✅ Holds up |
| [**aws-lc-rs (AWS-LC with a ring-compatible API)**](aws-aws-lc-rs.md) | Rust bindings to AWS-LC with ring's API: 3.5x RustCrypto's AES-GCM throughput and 11x its RSA-2048 signing rate on a Ryzen 9 7940HS. | B | ✅ Holds up |
| [**ring (BoringSSL-derived crypto primitives)**](briansmith-ring.md) | Rust API over BoringSSL's assembly: about 3x RustCrypto's AES-GCM throughput and 8x its ECDSA P-256 signing rate on a Ryzen 9 7940HS. | B | ✅ Holds up |
| [**ring (ChaCha20-Poly1305 AEAD)**](briansmith-ring-chacha20-poly1305.md) | ring's ChaCha20-Poly1305 seals 16 KB messages about twice as fast as RustCrypto's chacha20poly1305 on both x86_64 and Apple M2, and 8.7x as fast at 32 bytes on x86_64. | B | ✅ Holds up |
| [**graviola (pure-Rust-build crypto with formally verified assembly)**](ctz-graviola.md) | Crypto library built by rustc alone, on formally verified s2n-bignum assembly: 3.1x RustCrypto's AES-GCM and 9.9x its P-256 signing on a Ryzen 9 7940HS. | C | ✅ Holds up |
| [**hpke-ng (RFC 9180 HPKE)**](symbolicsoft-hpke-ng.md) | An RFC 9180 HPKE crate that beat hpke-rs and rust-hpke in 103 of 126 benchmarks, mostly in KEM decap, setup and export; large-payload AEAD costs are the same. | C | ✅ Holds up |
| [**p256-cm4 (P-256 ECDSA for Cortex-M4 in Rust with naked assembly)**](newam-p256-cm4.md) | Rust port of Emill's P256-Cortex-M4 assembly; on an STM32WLE5 signs in ~443k cycles vs 7.9M for RustCrypto's p256 (about 18x) using a fifth of the flash. | C | ✅ Holds up |
| [**sha1dc**](srijs-sha1dc.md) | Collision-detecting SHA-1 that runs 3.2x to 4.0x faster than RustCrypto's sha1-checked by pairing SHA hardware instructions with a SIMD disturbance-vector filter. | C | ✅ Holds up |
| [**blake2b_simd and blake2s_simd (SIMD BLAKE2)**](oconnor663-blake2-simd.md) | SIMD BLAKE2b/BLAKE2s: 2.81 cycles/byte against 5.11 for OpenSSL SHA-512 on a CPU without SHA-NI, but slower than the sha2 crate in an independent 2026 run. | A | 🟡 Holds up in part |
| [**blake3 (BLAKE3 hash)**](blake3-team-blake3.md) | BLAKE3 hash: 14x SHA-256 on a 2019 AVX-512 server without SHA-NI, but slower than hardware SHA-256 on short inputs. | A | 🟡 Holds up in part |
| [**libaes (AES-CBC/CFB in safe Rust)**](keepsimple1-libaes.md) | Dependency-free AES-CBC/CFB port of OpenSSL's portable C core; 3.5x faster than RustCrypto aes 0.6 + block-modes in 2021, a comparison that predates aes's runtime AES-NI detection. | A | 🟡 Holds up in part |
| [**purecrypto (pure-Rust cryptography toolkit)**](karpeleslab-purecrypto.md) | Pure-Rust crypto toolkit with no C or assembly; on Zen 5 it beats OpenSSL 1.3x to 3.6x on AES modes and Poly1305 but trails on P-256 verify and ECDH. | A | 🟡 Holds up in part |
| [**curve25519-dalek and ed25519-dalek (AVX2 and AVX-512 IFMA backends)**](dalek-cryptography-curve25519-dalek.md) | Pure-Rust Ed25519 and X25519: the AVX2 backend verifies 35% faster than the serial one and beats ring on x86_64, but aws-lc-rs signs 2.2x faster and dalek's X25519 trails ring. | B | 🟡 Holds up in part |
| [**libcrux (libcrux-ml-kem, formally verified ML-KEM)**](celabshq-libcrux.md) | Formally verified ML-KEM in Rust: 1.4-1.7x RustCrypto ml-kem's ML-KEM-768 rate in an independent run, but aws-lc-rs and graviola are faster still. | B | 🟡 Holds up in part |
| [**ChaCha20-BLAKE3**](skerkour-chacha20-blake3.md) | Committing AEAD built from ChaCha20 and BLAKE3; about twice RustCrypto's AEAD throughput on large messages, slower on small ones. | C | 🟡 Holds up in part |
| [**flightdeck (FlightDeck deck cipher and Deck-BO AEAD on TurboSHAKE)**](jedisct1-rust-flightdeck.md) | TurboSHAKE-based deck cipher and AEAD that out-runs single-threaded BLAKE3 on Apple silicon but not on AVX-512 x86. | C | 🟡 Holds up in part |
| [**salty (Ed25519 for Cortex-M4/M33, Haase assembly field arithmetic)**](ycrypto-salty.md) | Ed25519 for microcontrollers; its UMAAL-assembly backend signs in 8.5M cycles vs 52.6M for its TweetNaCl transcription on a Cortex-M33, but nothing is compared with dalek or C. | C | 🟡 Holds up in part |
| [**stdx/crypto (rust-stdx)**](rust-stdx-stdx-crypto.md) | Pure-Rust crypto in the stdx extended standard library; AES-GCM beats RustCrypto on aarch64 only, and is far behind aws-lc-rs in the one same-run table. | C | 🟡 Holds up in part |
| [**rust-secp256k1 (the secp256k1 crate, bindings to bitcoin-core/libsecp256k1)**](rust-bitcoin-rust-secp256k1.md) | Bindings to Bitcoin Core's libsecp256k1: k256's maintainer measured k256 1.8x slower at signing and 2.4x at verification, but in 2020. | D | 🟡 Holds up in part |
| [**tiny-keccak (SHA-3, Keccak and KangarooTwelve)**](debris-tiny-keccak.md) | Unrolled portable Keccak whose README lead over RustCrypto's sha3 shrank from 2.3x (against the old rust-crypto crate) to within the error bars by 2017, and which has not been updated since 2020. | C | ❌ Doesn't hold up |
| [**RustCrypto asm-hashes (the sha2 'asm' feature)**](rustcrypto-asm-hashes.md) | Assembly SHA-1/SHA-2/MD5 compression functions for RustCrypto; archived and dropped from sha2 0.11 with no published speedup. | D | ❌ Doesn't hold up |
