# node-fast-sha (napi-rs binding of the RustCrypto sha2 crate, against node:crypto)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> A demo Rust SHA-256 for Node that beats node:crypto only on strings under about 500 characters and is 1.9x slower at 10,000.

| | |
|---|---|
| **Beats** | Node.js crypto.createHash('sha256') (OpenSSL) |
| **Claimed result** | sha256 of random hex strings, Node.js crypto vs Rust binding: length 10 348,308 vs 1,391,187 ops/sec (3.994x as fast); 100 351,557 vs 851,460 (2.422x); 500 244,832 vs 291,587 (1.191x); 1,000 188,432 vs 156,635 (JS 1.203x as fast); 10,000 33,106 vs 17,223 (JS 1.922x as fast) |
| **Workload** | SHA-256 hex digest of 500 random hex strings of each length, cycling through them |
| **Metric** | operations per second (Benchmark.js) |
| **OS** | Ubuntu |
| **Toolchain** | sha2 0.10 via napi-rs 2.12; Node.js version not stated |
| **Measured** | 2023-08-07 |
| **Last commit** | 2023-08-07 |
| **Platforms** | Node.js addon (napi-rs) downloaded per platform by an install script |
| **Install** | npm install node-fast-sha |
| **Links** | [repository](https://github.com/FormidableLabs/node-fast-sha) · [documentation](https://www.npmjs.com/package/node-fast-sha) · [benchmark](https://github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27ba8a2c2343313ee50a/README.md) |

## Verdict

The binding is 4.0x faster on 10-character strings, 2.4x at 100 and 1.2x at 500, but node:crypto wins by 1.2x at 1,000 characters and 1.9x at 10,000. The short-input wins come from avoiding createHash's per-call Hash object, not from faster hashing; for real payloads OpenSSL's SHA-256 (with SHA extensions where available) is faster. The README says as much and calls the package a demo.

**Why tier C:** First-party Benchmark.js run with the script in the repository; 'ran on Ubuntu' with no CPU or Node.js version.

## Use it when

- You hash very many short strings (identifiers, keys under a few hundred bytes) in a hot loop

## Skip it when

- Inputs are around 1 KB or larger: node:crypto was faster
- On Node 21.7+ crypto.hash() offers a one-shot API without the Hash object overhead

## How it is fast

For tiny inputs the work is dominated by per-call overhead: crypto.createHash allocates a Hash object, wraps an OpenSSL context and formats hex through several JavaScript calls, while the binding makes one Node-API call into sha2. As inputs grow, the string copy into Rust and the portable sha2 implementation lose to OpenSSL's optimised SHA-256.

## What it costs

- A downloaded native binary for something Node.js ships

## Problems with the evidence

- The README calls it 'primarily an exploration and demo'
- No CPU or Node.js version given; strings only, no Buffer input
- Predates crypto.hash(), Node's one-shot helper that removes most of createHash's per-call cost

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> An example of this benchmark (ran on Ubuntu) is shown below.
>
> — [github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27…](https://github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27ba8a2c2343313ee50a/README.md)

> | 10           | 348,308 ops/sec | 1,391,187 ops/sec | **🦀 Rust** (3.994x as fast) | | 100          | 351,557 ops/sec | 851,460 ops/sec   | **🦀 Rust** (2.422x as fast) | | 500          | 244,832 ops/sec | 291,587 ops/sec   | **🦀 Rust** (1.191x as fast) | | 1,000        | 188,432 ops/sec | 156,635 ops/sec   | **🟢 JS** (1.203x as fast)   | | 10,000       | 33,106 ops/sec  | 17,223 ops/sec    | **🟢 J…
>
> — [github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27…](https://github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27ba8a2c2343313ee50a/README.md)

> This package serves primarily as an exploration and demo.
>
> — [github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27…](https://github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27ba8a2c2343313ee50a/README.md)

> const hashJs = (val) => crypto.createHash("sha256").update(val).digest("hex");
>
> — [github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27…](https://github.com/FormidableLabs/node-fast-sha/blob/94986d520f87d5d8f3fc27ba8a2c2343313ee50a/benchmark/benchmark.mjs)

</details>
