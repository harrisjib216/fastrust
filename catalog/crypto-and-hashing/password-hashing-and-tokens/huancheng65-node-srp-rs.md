# @ruc-cheese/node-srp-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> SRP-6a for Node.js in Rust (GMP on Linux): a full login 16x faster than jsbn-based secure-remote-password and 3.8x faster than a BigInt port.

| | |
|---|---|
| **Beats** | secure-remote-password 0.3 (SRP-6a on jsbn), and the author's BigInt rewrite of it |
| **Claimed result** | Complete authentication flow 5.273 ms vs jsbn 84.076 ms and BigInt 19.956 ms (15.95x vs jsbn); verifier generation 0.575 vs 8.890 ms; averages 12.77x vs jsbn and 3.75x vs BigInt |
| **Workload** | SRP-6a salt, private key, verifier, client/server ephemeral and session derivation, and the complete flow, 100 iterations each |
| **Metric** | mean ms per operation |
| **Toolchain** | napi-rs 2; rug 1.27 (GMP) on Linux, num-bigint 0.4 on macOS and MSVC |
| **Last commit** | 2025-03-29 |
| **Platforms** | Node.js native addon (napi-rs) with Linux glibc/musl, macOS and Windows builds |
| **Install** | npm install @ruc-cheese/node-srp-rs |
| **Links** | [repository](https://github.com/HuanCheng65/node-srp-rs) · [documentation](https://www.npmjs.com/package/@ruc-cheese/node-srp-rs) · [benchmark](https://github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516eea870607cb80/README.md) |

## Verdict

A complete SRP-6a login takes 5.273 ms against 84.076 ms with jsbn (15.95x) and 19.956 ms with native BigInt (3.78x); verifier and ephemeral generation are 12x-15x faster than jsbn. The machine is not stated, and the Rust side uses GMP (rug) on Linux but num-bigint on macOS and Windows, so the ratio depends on which build ran.

**Why tier C:** First-party script (benchmark.js) in the repository; no hardware, OS, Node.js version or date.

## Use it when

- You run SRP-6a servers in Node.js and login latency or CPU per login matters
- You are on Linux, where the GMP backend is used

## Skip it when

- You can switch to a modern PAKE or password hashing scheme instead of SRP
- You deploy on macOS or Windows and need the published ratio: those builds use num-bigint, which was not benchmarked separately

## How it is fast

SRP is dominated by 2048-4096-bit modular exponentiation. jsbn does it in JavaScript limbs; native BigInt is faster; the addon calls GMP through rug on Linux (num-bigint elsewhere), whose assembly-optimised modexp is faster still.

## What it costs

- A native addon; GMP is LGPL
- Smaller ecosystem than secure-remote-password

## Problems with the evidence

- No machine or Node.js version stated
- Backend differs by platform (GMP vs num-bigint)
- No commits since March 2025

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Verifier Generation | 8.890 ms | 2.217 ms | 0.575 ms | 4.01x | 15.45x |
>
> — [github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516…](https://github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516eea870607cb80/README.md)

> | Complete Authentication Flow | 84.076 ms | 19.956 ms | 5.273 ms | 4.21x | 15.95x |
>
> — [github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516…](https://github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516eea870607cb80/README.md)

> The Rust implementation is on average **12.77x faster** than the original JavaScript implementation and **3.75x faster** than the BigInt-based JavaScript implementation.
>
> — [github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516…](https://github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516eea870607cb80/README.md)

> # Use num-bigint on platforms where rug has issues (macOS and MSVC)
>
> — [github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516…](https://github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516eea870607cb80/Cargo.toml)

> rug = { version = "1.27", features = ["rand", "num-traits"] }
>
> — [github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516…](https://github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516eea870607cb80/Cargo.toml)

> function runBenchmark(iterations = 100) {
>
> — [github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516…](https://github.com/HuanCheng65/node-srp-rs/blob/17653b6d95dc0bb9ccf8d808516eea870607cb80/benchmark.js)

</details>
