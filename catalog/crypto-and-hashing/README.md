# Crypto and hashing

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Cryptographic hashes and ciphers](crypto-hashes-and-ciphers/README.md)

**The default:** The RustCrypto crates (sha2, aes-gcm and friends).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@kokuin/crypto-napi**](crypto-hashes-and-ciphers/tairuframework-kokuin-crypto-napi.md) | Strict Ed25519 and blake3 for Node.js through a Rust addon: about 25x faster verification and 100x faster 64 KiB blake3 than strict noble, with ES256 left to OpenSSL. | A | ✅ Holds up |
| [**dryoc (pure-Rust libsodium-compatible crypto with SIMD and asm! kernels)**](crypto-hashes-and-ciphers/brndnmtthws-dryoc.md) | Pure-Rust libsodium replacement: 2.7x libsodium's secretbox and 4.3x its Poly1305 throughput on a Xeon 6975P-C, measured in the same binary. | A | ✅ Holds up |
| [**rscrypto (pure-Rust cryptography, hashes and checksums)**](crypto-hashes-and-ciphers/loadingalias-rscrypto.md) | One pure-Rust crate for hashes, checksums, AEADs, signatures and post-quantum KEMs; beats the fastest rival crate at 65% of 8,253 points, 1.37x geomean on Intel Linux. | A | ✅ Holds up |
| [**shircrypt (MTProto AES-IGE/CTR/CBC crypto for Python in Rust, TgCrypto replacement)**](crypto-hashes-and-ciphers/vicious-cycle-shircrypt.md) | MTProto crypto for Python Telegram clients using hardware AES, 2.5-12x faster than TgCrypto's software AES on large buffers. | A | ✅ Holds up |
| [**aws-lc-rs (AWS-LC with a ring-compatible API)**](crypto-hashes-and-ciphers/aws-aws-lc-rs.md) | Rust bindings to AWS-LC with ring's API: 3.5x RustCrypto's AES-GCM throughput and 11x its RSA-2048 signing rate on a Ryzen 9 7940HS. | B | ✅ Holds up |
| [**ring (BoringSSL-derived crypto primitives)**](crypto-hashes-and-ciphers/briansmith-ring.md) | Rust API over BoringSSL's assembly: about 3x RustCrypto's AES-GCM throughput and 8x its ECDSA P-256 signing rate on a Ryzen 9 7940HS. | B | ✅ Holds up |
| [**ring (ChaCha20-Poly1305 AEAD)**](crypto-hashes-and-ciphers/briansmith-ring-chacha20-poly1305.md) | ring's ChaCha20-Poly1305 seals 16 KB messages about twice as fast as RustCrypto's chacha20poly1305 on both x86_64 and Apple M2, and 8.7x as fast at 32 bytes on x86_64. | B | ✅ Holds up |
| [**fastfpe (FF1 and FF3-1 format-preserving encryption for Python, in Rust)**](crypto-hashes-and-ciphers/pjwerneck-fastfpe.md) | FF1/FF3-1 format-preserving encryption for Python backed by the rust-fpe crate, 13-17x faster than the pure-Python ff3 reference package. | C | ✅ Holds up |
| [**GoyGram (Telegram MTProto client for Python with a Rust core, PyPI: goygram)**](crypto-hashes-and-ciphers/goygram-goygram.md) | A Rust-core Telegram MTProto client whose hardware-AES IGE runs about 5x faster than tgcrypto; the 100x telethon contrast is its unaccelerated default. | C | ✅ Holds up |
| [**graviola (pure-Rust-build crypto with formally verified assembly)**](crypto-hashes-and-ciphers/ctz-graviola.md) | Crypto library built by rustc alone, on formally verified s2n-bignum assembly: 3.1x RustCrypto's AES-GCM and 9.9x its P-256 signing on a Ryzen 9 7940HS. | C | ✅ Holds up |
| [**hpke-ng (RFC 9180 HPKE)**](crypto-hashes-and-ciphers/symbolicsoft-hpke-ng.md) | An RFC 9180 HPKE crate that beat hpke-rs and rust-hpke in 103 of 126 benchmarks, mostly in KEM decap, setup and export; large-payload AEAD costs are the same. | C | ✅ Holds up |
| [**p256-cm4 (P-256 ECDSA for Cortex-M4 in Rust with naked assembly)**](crypto-hashes-and-ciphers/newam-p256-cm4.md) | Rust port of Emill's P256-Cortex-M4 assembly; on an STM32WLE5 signs in ~443k cycles vs 7.9M for RustCrypto's p256 (about 18x) using a fifth of the flash. | C | ✅ Holds up |
| [**sha1dc**](crypto-hashes-and-ciphers/srijs-sha1dc.md) | Collision-detecting SHA-1 that runs 3.2x to 4.0x faster than RustCrypto's sha1-checked by pairing SHA hardware instructions with a SIMD disturbance-vector filter. | C | ✅ Holds up |
| [**STHash**](crypto-hashes-and-ciphers/jedisct1-rust-sthash.md) | Keyed hash for large data built from NH, Poly1305 and KMAC that hashes 1 MB 2.4-5.8x faster than keyed BLAKE3. | C | ✅ Holds up |
| [**xoflib (streaming SHAKE, TurboSHAKE, Ascon and BLAKE3 XOFs for Python)**](crypto-hashes-and-ciphers/giacomopope-xoflib.md) | Streaming XOF reader for Python (SHAKE, TurboSHAKE, Ascon, BLAKE3); as fast as hashlib for SHAKE, not faster, but without hashlib's up-front buffer. | C | ✅ Holds up |
| [**blake2b_simd and blake2s_simd (SIMD BLAKE2)**](crypto-hashes-and-ciphers/oconnor663-blake2-simd.md) | SIMD BLAKE2b/BLAKE2s: 2.81 cycles/byte against 5.11 for OpenSSL SHA-512 on a CPU without SHA-NI, but slower than the sha2 crate in an independent 2026 run. | A | 🟡 Holds up in part |
| [**blake3 (BLAKE3 hash)**](crypto-hashes-and-ciphers/blake3-team-blake3.md) | BLAKE3 hash: 14x SHA-256 on a 2019 AVX-512 server without SHA-NI, but slower than hardware SHA-256 on short inputs. | A | 🟡 Holds up in part |
| [**libaes (AES-CBC/CFB in safe Rust)**](crypto-hashes-and-ciphers/keepsimple1-libaes.md) | Dependency-free AES-CBC/CFB port of OpenSSL's portable C core; 3.5x faster than RustCrypto aes 0.6 + block-modes in 2021, a comparison that predates aes's runtime AES-NI detection. | A | 🟡 Holds up in part |
| [**purecrypto (pure-Rust cryptography toolkit)**](crypto-hashes-and-ciphers/karpeleslab-purecrypto.md) | Pure-Rust crypto toolkit with no C or assembly; on Zen 5 it beats OpenSSL 1.3x to 3.6x on AES modes and Poly1305 but trails on P-256 verify and ECDH. | A | 🟡 Holds up in part |
| [**curve25519-dalek and ed25519-dalek (AVX2 and AVX-512 IFMA backends)**](crypto-hashes-and-ciphers/dalek-cryptography-curve25519-dalek.md) | Pure-Rust Ed25519 and X25519: the AVX2 backend verifies 35% faster than the serial one and beats ring on x86_64, but aws-lc-rs signs 2.2x faster and dalek's X25519 trails ring. | B | 🟡 Holds up in part |
| [**libcrux (libcrux-ml-kem, formally verified ML-KEM)**](crypto-hashes-and-ciphers/celabshq-libcrux.md) | Formally verified ML-KEM in Rust: 1.4-1.7x RustCrypto ml-kem's ML-KEM-768 rate in an independent run, but aws-lc-rs and graviola are faster still. | B | 🟡 Holds up in part |
| [**blake3 and blake3-wasm 2.x (BLAKE3 for Node.js via Rust WebAssembly and neon, against node:crypto)**](crypto-hashes-and-ciphers/connor4312-blake3.md) | BLAKE3 for JavaScript from Rust via wasm-bindgen and neon; the native build hashes large buffers about 7x faster than node:crypto sha256, the WebAssembly build that most installs use does not. | C | 🟡 Holds up in part |
| [**ChaCha20-BLAKE3**](crypto-hashes-and-ciphers/skerkour-chacha20-blake3.md) | Committing AEAD built from ChaCha20 and BLAKE3; about twice RustCrypto's AEAD throughput on large messages, slower on small ones. | C | 🟡 Holds up in part |
| [**classic-mceliece-rust (Classic McEliece KEM port)**](crypto-hashes-and-ciphers/colfenor-classic-mceliece-rust.md) | Pure-Rust port of the Classic McEliece post-quantum KEM; decapsulation beats the C reference, but key generation and encapsulation are mostly slower. | C | 🟡 Holds up in part |
| [**efficient-sm2 (SM2 signatures)**](crypto-hashes-and-ciphers/pencil-yao-efficient-sm2.md) | SM2 sign/verify 2x and 4.8x faster than libsm; not compared with RustCrypto's sm2. | C | 🟡 Holds up in part |
| [**flightdeck (FlightDeck deck cipher and Deck-BO AEAD on TurboSHAKE)**](crypto-hashes-and-ciphers/jedisct1-rust-flightdeck.md) | TurboSHAKE-based deck cipher and AEAD that out-runs single-threaded BLAKE3 on Apple silicon but not on AVX-512 x86. | C | 🟡 Holds up in part |
| [**morus (MORUS-1280-128 AEAD, against RustCrypto aes-gcm and chacha20poly1305)**](crypto-hashes-and-ciphers/jedisct1-rust-morus.md) | Pure-Rust MORUS-1280-128 AEAD: about 2x RustCrypto AES-GCM natively and 5x ChaCha20-Poly1305 under WebAssembly, using 2021 crate versions. | C | 🟡 Holds up in part |
| [**node-fast-sha (napi-rs binding of the RustCrypto sha2 crate, against node:crypto)**](crypto-hashes-and-ciphers/formidablelabs-node-fast-sha.md) | A demo Rust SHA-256 for Node that beats node:crypto only on strings under about 500 characters and is 1.9x slower at 10,000. | C | 🟡 Holds up in part |
| [**salty (Ed25519 for Cortex-M4/M33, Haase assembly field arithmetic)**](crypto-hashes-and-ciphers/ycrypto-salty.md) | Ed25519 for microcontrollers; its UMAAL-assembly backend signs in 8.5M cycles vs 52.6M for its TweetNaCl transcription on a Cortex-M33, but nothing is compared with dalek or C. | C | 🟡 Holds up in part |
| [**stdx/crypto (rust-stdx)**](crypto-hashes-and-ciphers/rust-stdx-stdx-crypto.md) | Pure-Rust crypto in the stdx extended standard library; AES-GCM beats RustCrypto on aarch64 only, and is far behind aws-lc-rs in the one same-run table. | C | 🟡 Holds up in part |
| [**gxhash (Python bindings for the gxhash non-cryptographic hash, PyPI: gxhash)**](crypto-hashes-and-ciphers/winstxnhdw-gxhash.md) | Python bindings for the gxhash hash, whose 100x-over-MD5 and 3x-over-xxHash headlines compare against a crypto hash and against single-threaded xxHash. | D | 🟡 Holds up in part |
| [**rust-secp256k1 (the secp256k1 crate, bindings to bitcoin-core/libsecp256k1)**](crypto-hashes-and-ciphers/rust-bitcoin-rust-secp256k1.md) | Bindings to Bitcoin Core's libsecp256k1: k256's maintainer measured k256 1.8x slower at signing and 2.4x at verification, but in 2020. | D | 🟡 Holds up in part |
| [**ed25519-dalek-fiat (ed25519-dalek on the fiat-crypto backend)**](crypto-hashes-and-ciphers/novifinancial-ed25519-dalek-fiat.md) | Fork of ed25519-dalek for the formally verified fiat-crypto backend; its '2x faster' README numbers are upstream's from 2018, and the fiat backend is 8-15% slower. | C | ❌ Doesn't hold up |
| [**rigel (HMAC-SHA512)**](crypto-hashes-and-ciphers/brycx-rigel.md) | Minimal HMAC-SHA512 whose 2018 key-setup trick beat RustCrypto by about 23%, until the same trick was upstreamed into the hmac crate and the gap shrank to about 4%. | C | ❌ Doesn't hold up |
| [**tiny-keccak (SHA-3, Keccak and KangarooTwelve)**](crypto-hashes-and-ciphers/debris-tiny-keccak.md) | Unrolled portable Keccak whose README lead over RustCrypto's sha3 shrank from 2.3x (against the old rust-crypto crate) to within the error bars by 2017, and which has not been updated since 2020. | C | ❌ Doesn't hold up |
| [**RustCrypto asm-hashes (the sha2 'asm' feature)**](crypto-hashes-and-ciphers/rustcrypto-asm-hashes.md) | Assembly SHA-1/SHA-2/MD5 compression functions for RustCrypto; archived and dropped from sha2 0.11 with no published speedup. | D | ❌ Doesn't hold up |

## [Similarity (fuzzy) hashes (TLSH, ssdeep)](similarity-hashes/README.md)

**The default:** The tlsh crate (tlsh-rs, a Rust port of Trend Micro's reference TLSH), or ssdeep.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**tlsh2 (TLSH similarity hash)**](similarity-hashes/vthib-tlsh.md) | TLSH fuzzy hashing, 1.8-2.5x faster than the tlsh-rs port at building digests in a third-party benchmark, though fast-tlsh is faster still. | B | ✅ Holds up |
| [**Rensa (MinHash and LSH deduplication, Python package)**](similarity-hashes/beowolx-rensa.md) | Rust MinHash/LSH for Python; its sampling rho pipeline is 608x faster than Datasketch on average, a comparison against full-set MinHash rather than like for like. | C | 🟡 Holds up in part |

## [Password hashing and tokens](password-hashing-and-tokens/README.md)

**The default:** RustCrypto argon2 for password hashing, jsonwebtoken for JWTs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@node-rs/argon2 (Argon2 for Node.js, against node-argon2 and node:crypto)**](password-hashing-and-tokens/napi-rs-node-rs-argon2.md) | Node.js binding of the SIMD argon2-rust crate that hashed Argon2id 1.5x-2.0x faster than node-argon2 and Node.js's built-in crypto.argon2 at identical parameters. | A | ✅ Holds up |
| [**bcrypt-rust (SIMD batch bcrypt, against the bcrypt crate)**](password-hashing-and-tokens/brooooooklyn-bcrypt-rust.md) | API-compatible bcrypt crate whose SIMD backends hash batches in parallel lanes: 4.3x the bcrypt crate's batch throughput on an M5 Max, 1.9x on Zen 4, about equal for one hash. | A | ✅ Holds up |
| [**branca-rs (Branca tokens for JavaScript on a Rust core compiled to WebAssembly)**](password-hashing-and-tokens/gomah-branca-rs.md) | Branca tokens for JS from a Rust/wasm core: 5-100x faster than branca-js, mostly because base62 runs in Rust. | A | ✅ Holds up |
| [**@node-rs/jsonwebtoken (JWT signing and verification for Node.js, against jsonwebtoken)**](password-hashing-and-tokens/napi-rs-node-rs-jsonwebtoken.md) | Node.js binding of the Rust jsonwebtoken crate; its HS256 benchmark signs and verifies 4.7x-5.1x faster than auth0's jsonwebtoken when both are called synchronously. | C | ✅ Holds up |
| [**@ruc-cheese/node-srp-rs**](password-hashing-and-tokens/huancheng65-node-srp-rs.md) | SRP-6a for Node.js in Rust (GMP on Linux): a full login 16x faster than jsbn-based secure-remote-password and 3.8x faster than a BigInt port. | C | ✅ Holds up |
| [**argon2-rust (pure-Rust Argon2 port with runtime-dispatched SIMD)**](password-hashing-and-tokens/brooooooklyn-argon2-rust.md) | Pure-Rust Argon2id that hashes a single lane 2.4x faster than RustCrypto's argon2 on a Sapphire Rapids core and beats the C reference's own AVX-512 build. | C | ✅ Holds up |
| [**scrypt-opt (SIMD scrypt, against John the Ripper)**](password-hashing-and-tokens/eternal-flame-ad-scrypt-opt.md) | AVX2/AVX-512 scrypt with pipelined BlockMix: 9-11% more throughput than John the Ripper on a Ryzen 7950X and 53-61% more on a 64-thread EPYC. | C | ✅ Holds up |
| [**@node-rs/bcrypt (bcrypt for Node.js, against bcrypt and bcryptjs)**](password-hashing-and-tokens/napi-rs-node-rs-bcrypt.md) | Rust bcrypt for Node.js with prebuilt binaries; its own benchmark shows it tied with the C++ bcrypt addon and about 1.2x faster than pure-JavaScript bcryptjs, not the fastest by any margin. | C | 🟡 Holds up in part |
| [**bcrypt-rsjs (Neon binding of the Rust bcrypt crate, against bcryptjs and node.bcrypt.js)**](password-hashing-and-tokens/a-poor-bcrypt-rsjs.md) | A Rust bcrypt for Node that matches, but does not beat, the C++ bcrypt addon and is 1.3x (sync) to 4.7x (async) faster than bcryptjs. | C | 🟡 Holds up in part |
| [**lesspass.rs (LessPass password generator)**](password-hashing-and-tokens/71-lesspass-rs.md) | Unofficial Rust LessPass client, 213 ms vs 61 ms per password against the Python CLI, mostly interpreter start-up. | C | 🟡 Holds up in part |
| [**OxyJWT (JWT/JWS library for Python with a Rust core)**](password-hashing-and-tokens/queryahub-oxyjwt.md) | A Rust-backed JWT library for Python, several times faster than PyJWT on HMAC tokens, though less than its README table suggests. | C | 🟡 Holds up in part |
| [**jwtiny (JWT validation on aws-lc-rs)**](password-hashing-and-tokens/sbstjn-jwtiny.md) | A validation-only JWT crate on aws-lc-rs that reports 18-31% faster RSA and over 3x faster ES384 checks than jsonwebtoken 9, from charts only. | D | 🟡 Holds up in part |
| [**argon2rs**](password-hashing-and-tokens/bryant-argon2rs.md) | Early pure-Rust Argon2 that matched the C reference single-threaded in 2016 but trailed it threaded; unmaintained since 2017. | C | ❌ Doesn't hold up |

## [Certificates, ASN.1 and OpenPGP](certificates-and-pgp/README.md)

**The default:** OpenSSL for X.509 and ASN.1 parsing, GnuPG for OpenPGP.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**synta (X.509 and ASN.1 parser from the FreeIPA project)**](certificates-and-pgp/forge-fedoraproject-org-freeipa-synta.md) | Lazy X.509/ASN.1 parser that decodes certificates about 32x faster than OpenSSL's d2i_X509 and 4x faster than x509-parser, in its author's benchmarks. | A | ✅ Holds up |
| [**cryptography-x509 (pyca/cryptography's Rust X.509 layer)**](certificates-and-pgp/pyca-cryptography.md) | pyca/cryptography's Rust X.509 parser: about 10x faster than OpenSSL 3's, by the maintainers' account and in an independent Rust benchmark. | B | ✅ Holds up |
| [**x509-parser**](certificates-and-pgp/rusticata-x509-parser.md) | nom-based pure-Rust X.509 parser that decodes certificates about 7.7x faster than OpenSSL's d2i_X509 in an independent benchmark, though lazier Rust parsers are faster still. | B | ✅ Holds up |
| [**Sequoia Chameleon (gpg-sq, a gpg replacement built on Sequoia PGP)**](certificates-and-pgp/gitlab-com-sequoia-pgp-sequoia-chameleon-gnupg.md) | Drop-in gpg replacement on Sequoia that skips GnuPG's slow trust-database rebuilds, but lists large keyrings 5-8x slower than gpg 2.4 in an independent run. | B | 🟡 Holds up in part |

## [Blockchain clients, EVMs and Ethereum tooling](blockchain/README.md)

**The default:** geth and its EVM (evmone as the C++ reference), solc, Hardhat, ethers-rs, RISC Zero for zkVM proving.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ark-ff-optimized (Goldilocks prime field for arkworks)**](blockchain/andrewmilson-optimized-fields.md) | Drop-in arkworks field for the Goldilocks prime 2^64 - 2^32 + 1, about 1.5x faster multiplication and 2x faster inversion than arkworks' generic Montgomery field. | C | ✅ Holds up |
| [**asmcrypto (8-lane AVX-512 secp256k1 ecrecover and Keccak-256)**](blockchain/atomicincrement-asmcrypto.md) | AVX-512 IFMA batch ecrecover for Ethereum nodes: about 1.4x libsecp256k1's per-signature throughput on one Zen 5 core when eight signatures are processed together. | C | ✅ Holds up |
| [**bitcoin_slices (zero-allocation Bitcoin block and transaction parsing)**](blockchain/rcasatta-bitcoin-slices.md) | Read-only Bitcoin block and transaction parser over borrowed byte slices that parses a mainnet block about 11x faster than rust-bitcoin deserialization. | C | ✅ Holds up |
| [**btc-vanity (vanity address search, CPU and Metal)**](blockchain/emivvvvv-btc-vanity.md) | Bitcoin/Ethereum/Solana vanity-address searcher whose single CPU worker tests 15.5% more Bitcoin candidates per second than vgen. | C | ✅ Holds up |
| [**circom-witness-rs (Circom witness generator)**](blockchain/philsippl-circom-witness-rs.md) | A drop-in Circom witness generator that runs a precompiled circuit graph: about 25x faster than Circom's WASM generator and 10x faster than its C++ one on Semaphore depth 30. | C | ✅ Holds up |
| [**solana-invoke (cross-program invocation for Solana programs)**](blockchain/solana-foundation-solana-invoke.md) | Drop-in for solana_program's invoke that skips copies and allocations; a two-account CPI cost 392 or 197 compute units instead of 536. | C | ✅ Holds up |
| [**Reth (Ethereum and OP Stack execution client)**](blockchain/paradigmxyz-reth.md) | Rust Ethereum client: Base measured 1.4x faster median and 3.3x faster p99 block building than Geth archive nodes on 6x less disk; independent mainnet replays are mixed. | B | 🟡 Holds up in part |
| [**revm (Rust Ethereum Virtual Machine)**](blockchain/bluealloy-revm.md) | Rust EVM used by Reth, Foundry and Hardhat; an independent 2022 benchmark had it 2.8x faster than geth's EVM but 1.3x slower than evmone. | B | 🟡 Holds up in part |
| [**SP1 (RISC-V zkVM prover)**](blockchain/succinctlabs-sp1.md) | RISC-V zkVM: a third-party CPU run proved large programs 5-9x faster than RISC Zero, but RISC Zero was faster on small ones and gave 6x smaller proofs. | B | 🟡 Holds up in part |
| [**Alloy core (alloy-primitives U256 and alloy-sol-types ABI encoding)**](blockchain/alloy-rs-core.md) | Alloy's primitives and sol! types: 12x faster static ABI encoding and 2.4-3x faster U256 math than ethers-rs in its own benchmarks; dynamic encoding only 1.17x. | C | 🟡 Holds up in part |
| [**ark-msm (multi-scalar multiplication for arkworks)**](blockchain/snarkify-arkmsm.md) | Pippenger MSM with batch-affine bucket accumulation, signed bucket indexes and GLV, about 2x faster than arkworks 0.3's MSM. | C | 🟡 Holds up in part |
| [**bulletproofs (Ristretto range proofs; zkcrypto fork of dalek-cryptography/bulletproofs)**](blockchain/zkcrypto-bulletproofs.md) | Pure-Rust Bulletproofs over Ristretto255 whose 2018 benchmark verified 64-bit range proofs about 2x faster than libsecp256k1's implementation and 4.6x faster than Monero's. | C | 🟡 Holds up in part |
| [**Foundry (forge build and test)**](blockchain/foundry-rs-foundry.md) | Rust Solidity toolkit on revm: faster than Hardhat 2 by several times, but Hardhat 3 runs on revm too and forge's lead is now 1-3x in legacy builds and about 1.1x on large via-IR ones. | C | 🟡 Holds up in part |
| [**Slang Solidity compiler (slang-solx LLVM backend, formerly Matter Labs' solx)**](blockchain/nomicfoundation-solx.md) | Rust and LLVM Solidity compiler from Hardhat's maker: 8.7x faster than solc's legacy pipeline in its own tests (40x vs via-IR), but alpha and not for deployments. | C | 🟡 Holds up in part |
| [**SonicDB S6 / Carmen (Rust Verkle-trie state database for the Sonic blockchain)**](blockchain/0xsoniclabs-carmen.md) | Sonic's Rust Verkle-trie state database; 3.2x faster block replay than an authors-extended Geth Verkle (2.85x elsewhere in the paper), BSL-licensed. | C | 🟡 Holds up in part |
| [**Spartan (libspartan zkSNARK)**](blockchain/microsoft-spartan.md) | Transparent zkSNARK library whose CRYPTO 2020 paper reported provers 36-152x faster than other transparent SNARKs of the time. | C | 🟡 Holds up in part |
| [**ajsonrpc (WebSocket JSON-RPC router for Ethereum nodes)**](blockchain/tennisbowling-ajsonrpc.md) | Multiplexed WebSocket JSON-RPC router for Ethereum nodes, about 2x the web3 crate on a million concurrent requests. | D | 🟡 Holds up in part |
| [**cita-vm**](blockchain/cryptape-cita-vm.md) | EVM implementation for the CITA chain that claimed in 2018 to run up to 5x faster than Parity's EVM. | D | 🟡 Holds up in part |
| [**revmc (EVM bytecode to native code compiler for revm)**](blockchain/paradigmxyz-revmc.md) | Ahead-of-time and JIT compiler from EVM bytecode to native code for revm: 1.85x-19x faster than the interpreter in microbenchmarks, 1-10% on real L1 sync. | D | 🟡 Holds up in part |
| [**tari_bulletproofs_plus (Bulletproofs+ range proofs)**](blockchain/tari-project-bulletproofs-plus.md) | Audited Bulletproofs+ range proofs that are 96 bytes smaller and roughly 10 to 15% faster than dalek Bulletproofs for single proofs, but slower to verify aggregated ones. | D | 🟡 Holds up in part |

## [Checksums and fast hashes](checksums-and-fast-hashes/README.md)

**The default:** crc32 and std's DefaultHasher.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@node-rs/xxhash (xxHash for Node.js, against xxhashjs)**](checksums-and-fast-hashes/napi-rs-node-rs-xxhash.md) | Node.js binding of xxhash-rust (XXH32, XXH64, XXH3); 7.5x-528x faster than pure-JavaScript xxhashjs in its own benchmark, and only 5-16% ahead of an older C++ addon. | C | ✅ Holds up |
| [**adler32furious (SIMD Adler-32 checksum)**](checksums-and-fast-hashes/srijs-adler32furious.md) | Runtime-dispatched SIMD Adler-32 at 51 to 101 GiB/s on 1 MiB inputs, 5x to 10x adler2 and 1.1x to 2.5x simd-adler32. | C | ✅ Holds up |
| [**blake3-wasm-rs**](checksums-and-fast-hashes/unebaguette-blake3-wasm.md) | The blake3 crate compiled to WebAssembly with SIMD: about 20x-35x the throughput of @noble/hashes on large inputs, level with awasm-noble single-threaded. | C | ✅ Holds up |
| [**cksfv.rs (Rust reimplementation of the cksfv SFV checker)**](checksums-and-fast-hashes/althonos-cksfv-rs.md) | Drop-in Rust cksfv that hashes a 1.6 GiB file 12.59x faster than the C original by using crc32fast's carry-less-multiply CRC32. | C | ✅ Holds up |
| [**crc-turbo-rs (every CRC up to 64 bits, SIMD-folded, safe Rust)**](checksums-and-fast-hashes/tee-git-com-hacer-bark-crc-turbo.md) | Any CRC up to 64 bits at about 66 GiB/s: 10x to 18x the crc crate, level with crc32fast on CRC-32. | C | ✅ Holds up |
| [**cyclic-poly-23 (cyclic polynomial rolling hash, against the adler32 crate)**](checksums-and-fast-hashes/code-alienscience-org-alienscience-cyclic-poly-23.md) | Cohen's cyclic-polynomial (buzhash-style) rolling hash: 7x faster than adler32's rolling mode, slower than Adler32 on whole blocks. | C | ✅ Holds up |
| [**TentHash (160-bit non-cryptographic fingerprint hash)**](checksums-and-fast-hashes/cessen-tenthash.md) | Simple, conservatively designed 160-bit non-cryptographic hash for data fingerprints; 9.0 GB/s vs 1.9 GB/s for SHA2-256, but far slower than xxHash3. | C | ✅ Holds up |
| [**simd-adler32 (SIMD Adler-32 checksum)**](checksums-and-fast-hashes/mcountryman-simd-adler32.md) | SIMD Adler-32 checksum, about 6x faster than adler2 on an Apple M3 Pro; the README's 36x to 85x figures are 2021 runs against adler 1.0.2. | A | 🟡 Holds up in part |
| [**t1ha (Fast Positive Hash, Rust port)**](checksums-and-fast-hashes/flier-rust-t1ha.md) | Rust port of the t1ha hash: 106.59 GB/s against 6.27 GB/s for std's SipHash in an independent run, but only with target-cpu=native enabling its AES path. | B | 🟡 Holds up in part |
| [**@node-rs/crc32 (CRC-32 and CRC-32C for Node.js)**](checksums-and-fast-hashes/napi-rs-node-rs-crc32.md) | Rust CRC-32/CRC-32C for Node.js whose published 2020 lead over a C++ addon and JavaScript code predates Node.js's own native zlib.crc32() and zlib.crc32c(), against which no numbers are published. | C | 🟡 Holds up in part |
| [**crc-fast (SIMD CRC-16/32/64 for all catalogued variants)**](checksums-and-fast-hashes/awesomized-crc-fast-rust.md) | SIMD CRC for every CRC-16/32/64 variant, reaching ~111 GiB/s on AVX-512 servers; the '>220X' headline compares against crc's slowest default. | C | 🟡 Holds up in part |
| [**crc32fast (SIMD CRC-32/IEEE)**](checksums-and-fast-hashes/srijs-rust-crc32fast.md) | CRC-32/IEEE with runtime-selected PCLMULQDQ or ARMv8 CRC instructions; 7.3 GB/s in its own table, far ahead of table-driven CRC. | C | 🟡 Holds up in part |
| [**crc64fast (SIMD CRC-64/XZ)**](checksums-and-fast-hashes/tikv-crc64fast.md) | TiKV's SIMD CRC-64/XZ, about 56x the crc crate's default table in a 2019 measurement, closer to 10x against crc's slice-by-16 mode. | C | 🟡 Holds up in part |
| [**crc64fast-nvme (SIMD CRC-64/NVME)**](checksums-and-fast-hashes/awesomized-crc64fast-nvme.md) | SIMD CRC-64/NVME (the AWS S3 checksum) forked from TiKV's crc64fast, with an inherited table showing about 56x over the crc crate; now deprecated in favour of crc-fast-rust. | C | 🟡 Holds up in part |
| [**fastmurmur3 (MurmurHash3 x64 128-bit)**](checksums-and-fast-hashes/kurtbuilds-fastmurmur3.md) | MurmurHash3 x64-128 in Rust; 8.4x faster than the murmur3 crate on one 43-byte constant, but its "fastest hash" claim is untested beyond that input. | C | 🟡 Holds up in part |
| [**highway (HighwayHash)**](checksums-and-fast-hashes/nickbabcock-highway-rs.md) | Keyed HighwayHash with AVX2, SSE4.1 and NEON: 19.5 GB/s on 64 KiB, 3.1x std's SipHash, but 3.9x slower than SipHash on 1-byte inputs. | C | 🟡 Holds up in part |
| [**twox-hash (xxHash64, XXH3)**](checksums-and-fast-hashes/shepmaster-twox-hash.md) | Pure-Rust xxHash (XXH32, XXH64, XXH3) that matches the C library; its only published win over a std hasher is a 2017 table against SipHash-2-4. | C | 🟡 Holds up in part |
| [**fast-md5-web (browser file MD5 via the RustCrypto md-5 crate in WebAssembly, with a Web Worker pool)**](checksums-and-fast-hashes/xuehua-s-rust-wasm-calculate-file-md5.md) | WebAssembly MD5 for browser uploads that claims ~8x over spark-md5 on one thread and ~16x with a worker pool, shown only in a screenshot. | D | 🟡 Holds up in part |
| [**highwayhash (bindings to Google's C++ HighwayHash)**](checksums-and-fast-hashes/vks-highwayhash-rs.md) | Early-stage nightly-only bindings to Google's C++ SipHash, SipHash-1-3 and HighwayHash; the speed claims are upstream's, unmeasured here. | D | 🟡 Holds up in part |
| [**seahash (SeaHash)**](checksums-and-fast-hashes/gitlab-redox-os-org-redox-os-seahash.md) | Portable 64-bit hash claimed at 13x SipHash and ahead of xxHash; measured in 2026 at 1.4x std's SipHash on long inputs, slower on short strings, and far behind XXH3. | A | ❌ Doesn't hold up |

## [Random numbers](random-numbers/README.md)

**The default:** rand's thread_rng and StdRng.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rip_shuffle (in-place sequential and parallel shuffling)**](random-numbers/manpen-rip-shuffle.md) | In-place shuffles; sequential 1.5-4x faster than rand's shuffle on large slices, parallel up to 142x Fisher-Yates on 64 cores in its 2023 paper. | A | ✅ Holds up |
| [**fastrand (wyrand PRNG)**](random-numbers/smol-rs-fastrand.md) | Small wyrand-based RNG: 0.51 ns per u64 against 4.11 ns for rand's StdRng and 1.13 ns for SmallRng on an M1 Max. | B | ✅ Holds up |
| [**rand SmallRng (Xoshiro256++ on 64-bit)**](random-numbers/rust-random-rand-smallrng.md) | rand's non-cryptographic SmallRng: about 2.7x to 3.6x faster than the ChaCha12 generator behind StdRng and rand::rng(). | B | ✅ Holds up |
| [**rand_pcg (Pcg32, Pcg64, Pcg64Mcg)**](random-numbers/rust-random-rngs-rand-pcg.md) | Portable PCG generators for rand: about 2x-2.5x faster than the default ChaCha12 StdRng, but slower than rand's own SmallRng. | B | ✅ Holds up |
| [**rand_xoshiro (Xoshiro256++, Xoshiro256+, SplitMix64)**](random-numbers/rust-random-rngs-rand-xoshiro.md) | The xoshiro/xoroshiro PRNG family for rand: about 2.7x-3.6x faster than the default ChaCha12 StdRng, with portable, reproducible output (the same Xoshiro256++ backs rand's SmallRng). | B | ✅ Holds up |
| [**dandelion-random (non-cryptographic RNG, against rand SmallRng and thread_rng)**](random-numbers/apribadi-dandelion.md) | 128-bit-state RNG that beats rand's SmallRng by 1.1-2.1x per number on an Apple M5, with its own range and shuffle code. | C | ✅ Holds up |
| [**sqlite-fastrand (SQLite random-number extension)**](random-numbers/asg017-sqlite-fastrand.md) | SQLite extension with fastrand-backed random functions, about 2.6x faster than SQLite's random() and 1.6x faster than randomblob(). | C | ✅ Holds up |
| [**urandom (rand alternative)**](random-numbers/casualx-urandom.md) | Single-crate rand alternative; against rand 0.10.2 it is tied on raw u64 and bytes and 1.06x to 1.31x faster on xoshiro u32/f64 and uniform integer sampling. | C | ✅ Holds up |
| [**nanorand (WyRand PRNG)**](random-numbers/absolucy-nanorand-rs.md) | Zero-dependency wyrand RNG: 0.51 ns per u64 vs 4.11 ns for rand's StdRng, but its byte fill is half the speed of rand's SmallRng. | B | 🟡 Holds up in part |
| [**turborand (wyrand PRNG)**](random-numbers/bluefinger-turborand.md) | wyrand PRNG with its own trait API: 3.3x faster than rand's StdRng per u64 and 10x on byte fills, but no faster than SmallRng per u64 on an M1 Max. | B | 🟡 Holds up in part |
| [**alea (thread-local wyrand)**](random-numbers/al-jshen-alea.md) | Zero-dependency thread-local wyrand generator; faster than rand's thread_rng for 64-bit values, but its lead over fastrand comes from benchmarking fastrand with range draws, and rand_pcg beats it. | C | 🟡 Holds up in part |
| [**biski64**](random-numbers/danielcota-biski64.md) | Small non-cryptographic PRNG with rand_core traits; about 1.5x faster per call than xoshiro256++ (rand's SmallRng), level with wyrand in C. | C | 🟡 Holds up in part |
| [**fast-uuid-v7 (UUID v7 generation)**](random-numbers/marcomq-fast-uuid-v7.md) | UUID v7 from a thread-local SmallRng: 180x faster than uuid's default OS-RNG now_v7, 8x with uuid's fast-rng, and without its ordering guarantee. | C | 🟡 Holds up in part |
| [**frand (non-cryptographic PRNG)**](random-numbers/engusmaze-frand.md) | Tiny non-cryptographic PRNG (a 64-bit counter plus a multiply-xorshift mix); its 6x-7x claim is against ThreadRng, while vs SmallRng it is 1.5x-3.4x faster. | C | 🟡 Holds up in part |
| [**polya-gamma (Polya-Gamma random variate sampler)**](random-numbers/danlyng-polya-gamma.md) | A Rust Polya-Gamma sampler that beats R's BayesLogit in all 16 measured settings, from 1.13x at b = 1 to 69x at b = 5, with an optional Rayon path for bulk draws. | C | 🟡 Holds up in part |
| [**tinyrand (no_std PRNGs: Wyrand, SplitMix, Xorshift)**](random-numbers/obsidiandynamics-tinyrand.md) | Small no_std PRNG crate whose Wyrand generator the README puts at 14.6 GB/s against 7.5 for fastrand and 2.4 for rand's ChaCha12 thread_rng. | C | 🟡 Holds up in part |
| [**zipf-fixed (precomputed Zipf sampling, against rand_distr::Zipf)**](random-numbers/crates-io-crates-zipf-fixed.md) | Table-based Zipf sampler about 5.9x faster per sample than rand_distr::Zipf for small N, not the 10x its README states. | C | 🟡 Holds up in part |
| [**hyperid (counter-based id generator)**](random-numbers/allevo-hyperid-rs.md) | Port of the JavaScript hyperid: a random UUID base plus a u8 counter; its 180x win over Uuid::new_v4 comes from calling the RNG once per 256 ids. | C | ❌ Doesn't hold up |
| [**zipf (Zipf-distributed random numbers)**](random-numbers/jonhoo-rust-zipf.md) | Deprecated bounded Zipf sampler (rejection-inversion); its 2018 bench beat a NumPy RandomKit binding, but its author now recommends rand_distr::Zipf. | C | ❌ Doesn't hold up |
