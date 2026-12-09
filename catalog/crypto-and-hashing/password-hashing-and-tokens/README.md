# Password hashing and tokens

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** RustCrypto argon2 for password hashing, jsonwebtoken for JWTs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**argon2-rust (pure-Rust Argon2 port with runtime-dispatched SIMD)**](brooooooklyn-argon2-rust.md) | Pure-Rust Argon2id that hashes a single lane 2.4x faster than RustCrypto's argon2 on a Sapphire Rapids core and beats the C reference's own AVX-512 build. | C | ✅ Holds up |
| [**jwtiny (JWT validation on aws-lc-rs)**](sbstjn-jwtiny.md) | A validation-only JWT crate on aws-lc-rs that reports 18-31% faster RSA and over 3x faster ES384 checks than jsonwebtoken 9, from charts only. | D | 🟡 Holds up in part |
| [**argon2rs**](bryant-argon2rs.md) | Early pure-Rust Argon2 that matched the C reference single-threaded in 2016 but trailed it threaded; unmaintained since 2017. | C | ❌ Doesn't hold up |
