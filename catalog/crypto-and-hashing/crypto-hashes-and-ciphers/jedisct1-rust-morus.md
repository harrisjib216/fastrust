# morus (MORUS-1280-128 AEAD, against RustCrypto aes-gcm and chacha20poly1305)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust MORUS-1280-128 AEAD: about 2x RustCrypto AES-GCM natively and 5x ChaCha20-Poly1305 under WebAssembly, using 2021 crate versions.

| | |
|---|---|
| **Beats** | RustCrypto aes-gcm 0.9.4 (AES-128-GCM) and chacha20poly1305 0.9.1 |
| **Claimed result** | 16 KB messages, native: aes128-gcm 1.91 G/s, chacha20-poly1305 1.48 G/s, morus 3.76 G/s. WebAssembly (Wasmtime): aes128-gcm 44.13 M/s, chacha20-poly1305 193.05 M/s, morus 1.07 G/s |
| **Workload** | Encrypt a 16,384-byte buffer in place with a fixed key and nonce, repeatedly |
| **Metric** | bytes per second |
| **Hardware** | MacBook Pro, 2.4 GHz Intel Core i9 |
| **OS** | macOS |
| **Toolchain** | RUSTFLAGS=-C target-cpu=native; aes-gcm 0.9.4, chacha20poly1305 0.9.1 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Any, including no_std and WebAssembly |
| **Install** | cargo add morus |
| **Links** | [repository](https://github.com/jedisct1/rust-morus) · [documentation](https://docs.rs/morus) · [benchmark](https://github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa140a5f6484/README.md) |

## Verdict

On 16 KB messages MORUS ran 3.76 G/s natively vs 1.91 G/s for aes-gcm and 1.48 G/s for chacha20-poly1305, and 1.07 G/s vs 193.05 M/s for chacha20-poly1305 under Wasmtime, so the speed claim holds for these crates. But the baselines are 2021 RustCrypto releases pinned in the bench (aes-gcm 0.9), the numbers are undated, and MORUS was not chosen for the CAESAR final portfolio and has published cryptanalysis; for speed on AES hardware the same author's AEGIS is the usual recommendation.

**Why tier C:** First-party; the bench (benchmark-simple, 16 KB in-place encryption) is in the repo with target-cpu=native and the laptop CPU named, but no date or Rust version, and the baseline crate versions are old.

## Use it when

- You need a fast AEAD on WebAssembly or CPUs without hardware AES and accept a non-standard cipher

## Skip it when

- You need a standardized, widely reviewed AEAD (AES-GCM, ChaCha20-Poly1305)
- Hardware AES is available: AEGIS-128L is faster and better analyzed

## How it is fast

MORUS updates a 1280-bit state with only XOR, AND and rotations on 256-bit words, which vectorize well and need no AES instructions, so it stays fast on WebAssembly and CPUs without AES-NI.

## What it costs

- MORUS was a CAESAR finalist but not selected for the final portfolio

## Problems with the evidence

- Baselines are aes-gcm 0.9.4 and chacha20poly1305 0.9.1; newer RustCrypto releases and ring/aws-lc-rs are faster
- Undated results on one laptop

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | aes128-gcm        | 1.91 G/s | | chacha20-poly1305 | 1.48 G/s | | morus             | 3.76 G/s |
>
> — [github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa1…](https://github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa140a5f6484/README.md)

> | aes128-gcm                   | 44.13 M/s  | | chacha20-poly1305            | 193.05 M/s |
>
> — [github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa1…](https://github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa140a5f6484/README.md)

> | morus                        | 1.07 G/s   |
>
> — [github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa1…](https://github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa140a5f6484/README.md)

> Benchmarks take a 16384 bytes input block. Results are in bytes per second.
>
> — [github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa1…](https://github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa140a5f6484/README.md)

> Macbook Pro - 2,4 GHz Intel Core i9.
>
> — [github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa1…](https://github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa140a5f6484/README.md)

> aes-gcm = "0.9.4"
>
> — [github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa1…](https://github.com/jedisct1/rust-morus/blob/726983e1a2e6d8cc88de1b8abc6aaa140a5f6484/Cargo.toml)

</details>
