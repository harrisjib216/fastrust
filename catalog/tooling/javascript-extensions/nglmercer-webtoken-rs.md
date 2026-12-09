# webtoken-rs (Argon2id password hashing, PASETO v4 tokens and OPAQUE in Rust via NAPI, for Bun and Node)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (argon2, PASETO, OPAQUE crates) with napi-rs bindings` · `MIT` · 🟡 stale

> A Rust auth-primitives addon whose '4.3x faster' figure compares Argon2id with bcrypt, and whose token creation is slower than plain Node crypto in its own table.

| | |
|---|---|
| **Beats** | Bun's built-in bcrypt (cost 10) for passwords and hand-written JWT signing with Node crypto HMAC for tokens |
| **Claimed result** | README (Ryzen 7 3750H, Bun 1.3.12): Argon2id default hash ~55.47 ms/iter vs Bun bcrypt cost 10 ~87.88 ms/iter; Argon2id verify ~17.84 ms/iter ('~4.3x Faster') vs bcrypt verify ~77.47 ms/iter; PASETO v4.local creation ~18.58 µs/iter vs Node crypto manual-HMAC JWT ~13.63 µs/iter. |
| **Workload** | Hash and verify one password; create one token. |
| **Metric** | average time per iteration |
| **Hardware** | AMD Ryzen 7 3750H |
| **Toolchain** | Bun 1.3.12 |
| **Last commit** | 2026-05-11 |
| **Platforms** | Bun and Node.js |
| **Install** | npm install webtoken-rs |
| **Links** | [repository](https://github.com/nglmercer/webtoken-rs) · [benchmark](https://github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2b2d6f01e98f/README.md) |

## Verdict

The '~4.3x Faster' password row compares Argon2id verification with bcrypt verification, two different algorithms at unrelated cost settings, so the ratio says nothing about the Rust implementation; it is also inconsistent with the same table's Argon2id hashing time (55.47 ms per hash but 17.84 ms per verify, though verification recomputes the same hash). The token table shows the Rust PASETO path slower than manual JWT with Node crypto (18.58 vs 13.63 µs, about 1.36x slower, derived from page data), while the text beneath it says the Rust implementation is 'significantly faster at JWT creation'.

**Why tier D:** First-party README table with hardware (Ryzen 7 3750H) and Bun 1.3.12, but no benchmark script in the repository and comparisons across different algorithms.

## Use it when

- You want Argon2id, PASETO v4 or OPAQUE in Bun or Node from one native package

## Skip it when

- You are choosing it for speed: no same-algorithm comparison is published
- Plain HMAC JWTs suffice: Node crypto was faster in the README's table

## How it is fast

No like-for-like speedup is shown: password hashing time is set by each algorithm's cost parameters, and token creation pays an N-API crossing that Node's native HMAC does not.

## What it costs

- Native addon with per-platform builds

## Problems with the evidence

- Argon2id vs bcrypt is a cost-parameter comparison, not an implementation comparison
- Hash and verify timings for the same Argon2id parameters disagree by 3x

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Measured on **AMD Ryzen 7 3750H** with **Bun 1.3.12**.
>
> — [github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2…](https://github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2b2d6f01e98f/README.md)

> | **Rust (NAPI)** | **Argon2id (Default)** | **~55.47 ms/iter** (🚀 **Faster**) | | **Rust (NAPI)** | **Argon2id (High Mem)** | **~50.96 ms/iter** | | Bun (Native) | Bcrypt (Cost 10) | ~87.88 ms/iter |
>
> — [github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2…](https://github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2b2d6f01e98f/README.md)

> | **Rust (NAPI)** | **Argon2id** | **~17.84 ms/iter** (🚀 **~4.3x Faster**) | | Bun (Native) | Bcrypt | ~77.47 ms/iter |
>
> — [github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2…](https://github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2b2d6f01e98f/README.md)

> | **Rust (NAPI)** | **PASETO V4.Local** | **~18.58 µs/iter** | | Node Crypto | JWT (Manual HMAC) | ~13.63 µs/iter |
>
> — [github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2…](https://github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2b2d6f01e98f/README.md)

> Our Rust implementation is significantly faster at JWT creation because it performs JSON serialization, Base64Url encoding, and HMAC signing in a single high-performance native pass.
>
> — [github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2…](https://github.com/nglmercer/webtoken-rs/blob/cec165db4bc2fd22ef85d8bbd16b2b2d6f01e98f/README.md)

</details>
