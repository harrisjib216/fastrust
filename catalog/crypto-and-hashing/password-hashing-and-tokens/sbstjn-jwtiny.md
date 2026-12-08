# jwtiny (JWT validation on aws-lc-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A validation-only JWT crate on aws-lc-rs that reports 18-31% faster RSA and over 3x faster ES384 checks than jsonwebtoken 9, from charts only.

| | |
|---|---|
| **Beats** | jsonwebtoken 9.3 (its dev-dependency), whose signature checks ran on ring 0.17 |
| **Claimed result** | Token validation against jsonwebtoken: ES384 'over 3x faster' and ES256 'a solid 8% improvement'; RSA 'roughly 18–20%' faster with 2048-bit keys, '26–27%' with 3072-bit keys and 'around 30–31%' with 4096-bit keys. At +1000% token size the RS256 advantage 'narrows to ~5%' while ES384 keeps 'its ~3x advantage' |
| **Workload** | Validating signed JWTs (RSA 2048/3072/4096 with SHA-256/384/512, ECDSA ES256/ES384) with a reusable validator, at the default token size (550 bytes) and with payloads grown up to +1000% (7,830 bytes). |
| **Metric** | throughput |
| **Measured** | 2025-12 |
| **Last commit** | 2025-12-21 |
| **Platforms** | Wherever aws-lc-rs builds (it needs a C toolchain, and CMake on some targets) |
| **Install** | cargo add jwtiny |
| **Links** | [repository](https://github.com/sbstjn/jwtiny) · [documentation](https://docs.rs/jwtiny) · [benchmark](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/README.md) |

## Verdict

The figures exist only as a chart and percentages in the README: the repository's benchmarks time jwtiny alone and use jsonwebtoken only to mint test tokens. The largest gain, over 3x for ES384, lines up with the switch from ring to aws-lc-rs, and jsonwebtoken 10.0 (September 2025) lets you pick aws-lc-rs as its own backend, so that gap is not shown against current jsonwebtoken. The 18-31% RSA gains are modest and unreproducible from the repository.

**Why tier D:** First-party; the comparison numbers are in PNG charts and rounded percentages, no hardware, OS or rustc version is stated, and no benchmark in the repository times jsonwebtoken.

## Use it when

- You only validate tokens (no signing) and want a small dependency surface with JWKS fetching and caching built in
- You are stuck on jsonwebtoken 9 with ES384 tokens and cannot move to jsonwebtoken 10+ with the aws_lc_rs backend

## Skip it when

- You can upgrade jsonwebtoken: 10.0 and later let you choose aws-lc-rs as the backend, the same crypto jwtiny uses
- You need to issue tokens, or need a widely reviewed JWT library (782 crates.io downloads when checked)

## How it is fast

Signature checks go through aws-lc-rs instead of jsonwebtoken 9's ring, which accounts for the ES384 gap; claims are parsed with miniserde rather than serde_json, and a validator configured once at startup is reused across tokens so keys and settings are not rebuilt per call.

## What it costs

- Validation only; signing still needs another crate
- aws-lc-rs brings a C/assembly build dependency that a pure-Rust backend avoids

## Problems with the evidence

- No benchmark in the repository times jsonwebtoken; it is only used to encode the test tokens
- The comparison was against jsonwebtoken 9.3, which used ring 0.17 for signatures; jsonwebtoken switched to selectable aws-lc-rs or RustCrypto backends in 10.0.0
- No hardware, OS or compiler details are given, and the per-algorithm numbers are only in images

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> For **ECDSA** algorithms, `jwtiny` is particularly efficient — **ES384** performance is over 3x faster than `jsonwebtoken`, while **ES256** shows a solid 8% improvement.
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/README.md)

> The **RSA** performance gains scale with key size: you'll see roughly 18–20% improvements with 2048-bit keys, 26–27% with 3072-bit keys, and around 30–31% with 4096-bit keys, regardless of the hash variant.
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/README.md)

> At +1000% token size, jwtiny’s **RS256** advantage narrows to ~5%, while **ES384** maintains its ~3x advantage
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/README.md)

> The throughput of **RS256** degrades ~35% from default token (60,203 ops/s at 550 bytes) to +1000% token size (39,173 ops/s at 7,830 bytes)
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/README.md)

> Naive performance benchmarks are available to measure validation throughput and latency:
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/README.md)

> use jsonwebtoken::{Algorithm, EncodingKey, Header, encode};
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/benches/validation/rsa_validation.rs)

> jsonwebtoken = "9.3"
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/crates/jwtiny/Cargo.toml)

> aws-lc-rs = "1.15.2"
>
> — [github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b…](https://github.com/sbstjn/jwtiny/blob/990715a168c17bb6b824c6310dfd73a4f188b7df/crates/jwtiny/Cargo.toml)

> ## 10.0.0 (2025-09-29)  - BREAKING: now using traits for crypto backends, you have to choose between `aws_lc_rs` and `rust_crypto`
>
> — [github.com/Keats/jsonwebtoken/blob/086698c51620fb4fe113e3e1c0e7825b…](https://github.com/Keats/jsonwebtoken/blob/086698c51620fb4fe113e3e1c0e7825b52108b25/CHANGELOG.md)

> - Update ring to 0.17
>
> — [github.com/Keats/jsonwebtoken/blob/086698c51620fb4fe113e3e1c0e7825b…](https://github.com/Keats/jsonwebtoken/blob/086698c51620fb4fe113e3e1c0e7825b52108b25/CHANGELOG.md)

</details>
