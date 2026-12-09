# base-x-native (base-x with a Neon/Rust encoder, against the JavaScript base-x)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A 2017 Rust-backed fork of base-x whose only evidence is a screenshot: encoding about 5.5x faster, decoding about 1.26x.

| | |
|---|---|
| **Beats** | base-x (cryptocoinjs), the JavaScript Base58/base-N encoder used by bs58 and most bitcoin libraries |
| **Claimed result** | README section 'Benchmark: Rust version vs JS version', encode and decode ops/sec shown only in a screenshot |
| **Workload** | Base58 encode and decode of a seeded random buffer (size not stated) |
| **Metric** | operations per second (screenshot) |
| **Measured** | 2017-02-05 |
| **Last commit** | 2017-02-16 |
| **Platforms** | Node.js addon (Neon, 2017), built from source |
| **Install** | npm install base-x-native (needs a Rust toolchain) |
| **Links** | [repository](https://github.com/OrKoN/base-x-native) · [documentation](https://www.npmjs.com/package/base-x-native) · [benchmark](https://github.com/orkon/base-x-native/blob/bd0b2dbac2437c4b9728f094557c32673a87d29f/README.md) |

## Verdict

The only evidence is a 2017 terminal screenshot: about 691,355 against 125,049 ops/sec encoding (about 5.5x) but only 511,338 against 407,111 decoding (about 1.26x), read from the image. There is no input size, machine or Node.js version, and both base-x (rewritten since) and the Neon 0.1-era binding have moved on; the package was last updated in February 2017.

**Why tier D:** Numbers only in a screenshot; no code for the comparison, hardware or versions.

## Use it when

- Studying old Neon bindings; not for production

## Skip it when

- You need a maintained Base58 for Node: base-x and bs58 are current and pure JavaScript

## How it is fast

Base-N conversion is repeated big-number division over a byte array; the Rust module does it in native integer arithmetic instead of JavaScript number arrays, which helps encoding most.

## What it costs

- Source build of an abandoned native addon

## Problems with the evidence

- Screenshot only, from 2017
- No input size, machine or Node.js version

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> This is a fork of https://github.com/cryptocoinjs/base-x that uses a native module written in Rust to do computations
>
> — [github.com/orkon/base-x-native/blob/bd0b2dbac2437c4b9728f094557c326…](https://github.com/orkon/base-x-native/blob/bd0b2dbac2437c4b9728f094557c32673a87d29f/README.md)

> ## Benchmark: Rust version vs JS version  [!benchmark](benchmark.png)
>
> — [github.com/orkon/base-x-native/blob/bd0b2dbac2437c4b9728f094557c326…](https://github.com/orkon/base-x-native/blob/bd0b2dbac2437c4b9728f094557c32673a87d29f/README.md)

</details>
