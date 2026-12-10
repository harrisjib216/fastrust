# Password hashing and tokens

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** RustCrypto argon2 for password hashing, jsonwebtoken for JWTs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@node-rs/argon2 (Argon2 for Node.js, against node-argon2 and node:crypto)**](napi-rs-node-rs-argon2.md) | Node.js binding of the SIMD argon2-rust crate that hashed Argon2id 1.5x-2.0x faster than node-argon2 and Node.js's built-in crypto.argon2 at identical parameters. | A | ✅ Holds up |
| [**bcrypt-rust (SIMD batch bcrypt, against the bcrypt crate)**](brooooooklyn-bcrypt-rust.md) | API-compatible bcrypt crate whose SIMD backends hash batches in parallel lanes: 4.3x the bcrypt crate's batch throughput on an M5 Max, 1.9x on Zen 4, about equal for one hash. | A | ✅ Holds up |
| [**branca-rs (Branca tokens for JavaScript on a Rust core compiled to WebAssembly)**](gomah-branca-rs.md) | Branca tokens for JS from a Rust/wasm core: 5-100x faster than branca-js, mostly because base62 runs in Rust. | A | ✅ Holds up |
| [**@node-rs/jsonwebtoken (JWT signing and verification for Node.js, against jsonwebtoken)**](napi-rs-node-rs-jsonwebtoken.md) | Node.js binding of the Rust jsonwebtoken crate; its HS256 benchmark signs and verifies 4.7x-5.1x faster than auth0's jsonwebtoken when both are called synchronously. | C | ✅ Holds up |
| [**@ruc-cheese/node-srp-rs**](huancheng65-node-srp-rs.md) | SRP-6a for Node.js in Rust (GMP on Linux): a full login 16x faster than jsbn-based secure-remote-password and 3.8x faster than a BigInt port. | C | ✅ Holds up |
| [**argon2-rust (pure-Rust Argon2 port with runtime-dispatched SIMD)**](brooooooklyn-argon2-rust.md) | Pure-Rust Argon2id that hashes a single lane 2.4x faster than RustCrypto's argon2 on a Sapphire Rapids core and beats the C reference's own AVX-512 build. | C | ✅ Holds up |
| [**scrypt-opt (SIMD scrypt, against John the Ripper)**](eternal-flame-ad-scrypt-opt.md) | AVX2/AVX-512 scrypt with pipelined BlockMix: 9-11% more throughput than John the Ripper on a Ryzen 7950X and 53-61% more on a 64-thread EPYC. | C | ✅ Holds up |
| [**@carbonteq/jwt (Node.js JWT via the Rust jsonwebtoken crate)**](carbonteq-jwt.md) | Node.js JWT sign/verify backed by Rust's jsonwebtoken crate; about 2-4x the fastest JS libraries for HS256 verify, while its 100x+ lead over jsonwebtoken rests on an outlier baseline. | C | 🟡 Holds up in part |
| [**@node-rs/bcrypt (bcrypt for Node.js, against bcrypt and bcryptjs)**](napi-rs-node-rs-bcrypt.md) | Rust bcrypt for Node.js with prebuilt binaries; its own benchmark shows it tied with the C++ bcrypt addon and about 1.2x faster than pure-JavaScript bcryptjs, not the fastest by any margin. | C | 🟡 Holds up in part |
| [**bcrypt-rsjs (Neon binding of the Rust bcrypt crate, against bcryptjs and node.bcrypt.js)**](a-poor-bcrypt-rsjs.md) | A Rust bcrypt for Node that matches, but does not beat, the C++ bcrypt addon and is 1.3x (sync) to 4.7x (async) faster than bcryptjs. | C | 🟡 Holds up in part |
| [**lesspass.rs (LessPass password generator)**](71-lesspass-rs.md) | Unofficial Rust LessPass client, 213 ms vs 61 ms per password against the Python CLI, mostly interpreter start-up. | C | 🟡 Holds up in part |
| [**OxyJWT (JWT/JWS library for Python with a Rust core)**](queryahub-oxyjwt.md) | A Rust-backed JWT library for Python, several times faster than PyJWT on HMAC tokens, though less than its README table suggests. | C | 🟡 Holds up in part |
| [**jwtiny (JWT validation on aws-lc-rs)**](sbstjn-jwtiny.md) | A validation-only JWT crate on aws-lc-rs that reports 18-31% faster RSA and over 3x faster ES384 checks than jsonwebtoken 9, from charts only. | D | 🟡 Holds up in part |
| [**argon2rs**](bryant-argon2rs.md) | Early pure-Rust Argon2 that matched the C reference single-threaded in 2016 but trailed it threaded; unmaintained since 2017. | C | ❌ Doesn't hold up |
