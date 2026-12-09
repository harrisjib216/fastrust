# @kokuin/crypto-napi

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Strict Ed25519 and blake3 for Node.js through a Rust addon: about 25x faster verification and 100x faster 64 KiB blake3 than strict noble, with ES256 left to OpenSSL.

| | |
|---|---|
| **Beats** | Strict @noble Ed25519 and blake3 (pure JavaScript), and the project's node:crypto provider (OpenSSL for Ed25519 signing and ES256, noble for Ed25519 verify and blake3) |
| **Claimed result** | Shared 4-vCPU x86_64 container (Intel Xeon), Node 22.23.4, medians in µs: ed25519-verify 256 B 97.0 vs 2445.5 (node provider) and 2491.9 (noble); ed25519-sign 256 B 26.9 vs 60.3 and 459.3; blake3/32 on 65536 B 9.3 vs 915.0 and 925.3. README: signing about 18×, verification about 25×, blake3 on 64 KiB about 110× faster than strict noble |
| **Workload** | Ed25519 sign and verify of 256 B to 12 KiB messages, ES256 verify, blake3 of 36 B to 64 KiB, single calls and batches of 1, 4 and 17, matching the call shapes of the kokuin test suites |
| **Metric** | median µs per call across five runs |
| **Hardware** | Shared 4-vCPU x86_64 container (Intel Xeon); CI also on GitHub ubuntu-latest x86_64 and ubuntu-24.04-arm |
| **OS** | Linux |
| **Toolchain** | Node 22.23.4; napi-rs; ed25519-dalek and blake3 crates in kokuin-crypto |
| **Last commit** | 2026-12-09 |
| **Platforms** | Node.js 22+ addon (napi-rs) for Linux x64/arm64 (glibc 2.31+ and musl), macOS x64/arm64 and Windows x64/arm64, falling back to @kokuin/crypto-node |
| **Install** | npm install @kokuin/crypto-napi |
| **Links** | [repository](https://github.com/TairuFramework/kokuin) · [documentation](https://www.npmjs.com/package/@kokuin/crypto-napi) · [benchmark](https://github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4ca46189dde8/docs/reference/crypto-node-benchmark.md) |

## Verdict

Single calls on an x86_64 container: Ed25519 verification 97.0 µs against 2,445.5 µs for the node:crypto provider (which uses strict noble there, since OpenSSL accepts small-order points) and 2,491.9 µs for noble; blake3 on 64 KiB 9.3 µs against 915.0; Ed25519 signing 26.9 µs against 60.3 through OpenSSL and 459.3 through noble. The project measured its own losses too: Rust ES256 verification was about 3x slower than OpenSSL, so it routes ES256 to node:crypto.

**Why tier A:** Public benchmark script and CI workflow, stated container CPU class and Node.js version, five runs with rotated order and a pass/fail rule; first-party.

## Use it when

- You verify many Ed25519 signatures in Node.js and need strict (small-order rejecting) semantics that OpenSSL does not give
- You hash with blake3 in Node.js, which has no built-in blake3

## Skip it when

- You only need ES256: it is routed to node:crypto anyway
- Lenient Ed25519 verification is acceptable: node:crypto alone is far faster than noble

## How it is fast

Ed25519 runs on ed25519-dalek and blake3 on the blake3 crate with SIMD, called synchronously through Node-API, against noble's pure-JavaScript big-integer and hash code. Batches above measured thresholds move to the libuv pool; below them the hop costs more than it saves.

## What it costs

- A native addon per platform, with a slower pure-JS fallback
- Calls run on the calling thread unless batched

## Problems with the evidence

- The node:crypto column for Ed25519 verify and blake3 is noble underneath, so it is not an OpenSSL comparison
- One local run in a shared container; CI results are attached to workflow runs, not the repository
- No run date is given beside the local table

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> One run of the full gate in a shared 4-vCPU x86_64 container (Intel Xeon), Node 22.23.4: proceed, 64 of 64 cells.
>
> — [github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4…](https://github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4ca46189dde8/docs/reference/crypto-node-benchmark.md)

> | ed25519-sign | single | 256 | 26.9 | 60.3 | 459.3 | pass | | ed25519-verify | single | 256 | 97.0 | 2445.5 | 2491.9 | pass |
>
> — [github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4…](https://github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4ca46189dde8/docs/reference/crypto-node-benchmark.md)

> | blake3/32 | single | 65536 | 9.3 | 915.0 | 925.3 | pass |
>
> — [github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4…](https://github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4ca46189dde8/docs/reference/crypto-node-benchmark.md)

> | ES256 verify, single and batched | `nodeCrypto`. Native batches were about 3× slower, at about 360 µs per item against 107 µs. |
>
> — [github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4…](https://github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4ca46189dde8/docs/reference/crypto-node-benchmark.md)

> Ed25519 signing is about 18× faster, Ed25519 verification about 25×, and blake3 on 64 KiB about 110×.
>
> — [github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4…](https://github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4ca46189dde8/packages/crypto-napi/README.md)

> | Ed25519 verification | strict noble | OpenSSL accepts small-order and mixed-order points that the contract rejects. |
>
> — [github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4…](https://github.com/TairuFramework/kokuin/blob/a50cd5f48f005488ab7c233ce7aa4ca46189dde8/packages/crypto-node/README.md)

</details>
