# Berith (ed25519-dalek and X25519 compiled to WebAssembly for JavaScript)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (ed25519-dalek, x25519-dalek) compiled to WebAssembly with a TypeScript wrapper` · `Unlicense` · 🔴 abandoned

> A WASM build of ed25519-dalek that beat 2023's @noble/curves 0.7.0 by about 6-7x but was slower than Node's built-in crypto and supercop.wasm in its own benchmark; now deprecated.

| | |
|---|---|
| **Beats** | @noble/curves 0.7.0 (pure JavaScript); also node:crypto and supercop.wasm in the Node run |
| **Claimed result** | Deno: berith (unserialized) 325.78 µs/iter vs @noble/curves 0.7.0 1.9 ms/iter, '5.85x faster'; Node: 281.68 µs vs noble 1.99 ms ('7.06x faster'), supercop.wasm 5.0.1 187.96 µs ('0.67x'), node:crypto unserialized 152.67 µs ('0.54x'), node:crypto serialized 555.61 µs ('1.97x faster'). |
| **Workload** | One Ed25519 round per iteration for every library: generate a key pair, sign a random message and verify the signature (1,000 samples). |
| **Metric** | time per iteration (lower is better) |
| **Hardware** | Apple M1 Max |
| **OS** | macOS (aarch64-apple-darwin) |
| **Toolchain** | Deno 1.30.3; Node v18.12.1 |
| **Measured** | 2023 |
| **Last commit** | 2025-05-25 |
| **Platforms** | Browsers, Node.js and Deno (WebAssembly) |
| **Install** | npm i @hazae41/berith (deprecated; the author points to @hazae41/ed25519 and @hazae41/x25519) |
| **Links** | [repository](https://github.com/hazae41/berith) · [documentation](https://www.npmjs.com/package/@hazae41/berith) · [benchmark](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md) |

## Verdict

The 5.85x (Deno) and 7.06x (Node) wins are against @noble/curves 0.7.0, an early-2023 release, for a keygen+sign+verify round. In the same Node table the platform default, node:crypto, is faster when keys stay as KeyObjects (152.67 µs vs 281.68 µs, so Berith is 0.54x) and supercop.wasm is faster too (187.96 µs, 0.67x); Berith only beats node:crypto when keys are serialized to bytes (555.61 µs). The numbers date from Deno 1.30 and Node 18, and the package is now deprecated.

**Why tier C:** First-party; runnable bench scripts in the repository with CPU and runtime versions stated (Apple M1 Max, Deno 1.30.3, Node v18.12.1), but old baselines and no rustc version.

## Use it when

- You need Ed25519/X25519 in browsers or Deno without a native crypto API and cannot use the author's successor packages

## Skip it when

- You run on Node.js: node:crypto Ed25519 was faster in the project's own table
- You want a maintained package: it is deprecated in favour of the author's split ed25519/x25519 packages
- You compare with a current @noble/curves, which has been sped up since 0.7.0

## How it is fast

Curve arithmetic runs in compiled Rust (64-bit limbs in WebAssembly) instead of JavaScript BigInt arithmetic, and results stay in WASM memory slices unless serialized.

## What it costs

- WASM module to load and initialise
- Keys and signatures live in WASM memory and must be freed or serialized

## Problems with the evidence

- Baseline @noble/curves 0.7.0 is an early-2023 release
- Deno 1.30.3 and Node 18 numbers from 2023

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> cpu: Apple M1 Max runtime: deno 1.30.3 (aarch64-apple-darwin)
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> @hazae41/berith (unserialized)  325.78 µs/iter
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> @noble/curves 0.7.0                1.9 ms/iter
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> 5.85x faster than @noble/curves 0.7.0
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> cpu: Apple M1 Max runtime: node v18.12.1 (aarch64-apple-darwin)
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> │ @hazae41/berith (unserialized) │ '281.68 μs/iter' │
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> │      @noble/curves 0.7.0       │  '1.99 ms/iter'  │
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> │      supercop.wasm 5.0.1       │ '187.96 μs/iter' │
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> │   node:crypto (unserialized)   │ '152.67 μs/iter' │
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> │    node:crypto (serialized)    │ '555.61 μs/iter' │
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> - @hazae41/berith (unserialized) is 7.06x faster than @noble/curves 0.7.0 - @hazae41/berith (unserialized) is 0.67x faster than supercop.wasm 5.0.1 - @hazae41/berith (unserialized) is 0.54x faster than node:crypto (unserialized) - @hazae41/berith (unserialized) is 1.97x faster than node:crypto (serialized)
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/README.md)

> const keypair = crypto.generateKeyPairSync("ed25519")
>
> — [github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da3283…](https://github.com/hazae41/berith/blob/14dbd2db51fa5bcc4bfd21b7b7e115da32838f6a/src/node/bench/index.bench.ts)

</details>
