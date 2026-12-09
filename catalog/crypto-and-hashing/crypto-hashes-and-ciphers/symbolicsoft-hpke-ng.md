# hpke-ng (RFC 9180 HPKE)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> An RFC 9180 HPKE crate that beat hpke-rs and rust-hpke in 103 of 126 benchmarks, mostly in KEM decap, setup and export; large-payload AEAD costs are the same.

| | |
|---|---|
| **Beats** | hpke-rs with its RustCrypto provider (Cryspen/CE Labs, the most widely deployed Rust HPKE crate) and rust-hpke (the hpke crate) |
| **Claimed result** | 126 head-to-head benchmarks: hpke-ng wins 103, ties 19, loses 4 (vs hpke-rs 62 wins, 10 tied, 4 losses; vs rust-hpke 41 wins, 9 tied, 0 losses). X25519 KEM (hpke-rs / rust-hpke / hpke-ng): encap 37.97 / 40.45 / 30.41 µs; decap 37.03 / 32.00 / 21.96 µs (-41% rs, -31% rh). Single-shot open, X25519 + ChaCha20-Poly1305: 64 B 38.19 / 35.52 / 23.21 µs; 16 KiB 61.20 / 58.12 / 45.32 µs. ML-KEM-768 (hpke-rs vs hpke-ng): encap 24.62 vs 14.70 µs, decap 40.86 vs 18.58 µs (-55%). Export, 16 B: 497.37 ns vs 117.09 ns (-76%). Losses: 64 KiB seal, hpke-rs 5% faster |
| **Workload** | criterion benchmarks of the HPKE API surface (key generation, encap/decap, setup, single-shot seal and open across payload sizes from 16 B to 256 KiB, context seal/open, secret export) for the X25519, P-256, ML-KEM-768/1024 and X-Wing KEMs with ChaCha20-Poly1305 and AES-GCM; medians of two runs, sample sizes 40-60, 2-3 s windows. |
| **Metric** | time per operation |
| **Hardware** | Apple Silicon M-series (model not stated) |
| **OS** | macOS |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native", lto = "thin", codegen-units = 1; rustc version not stated |
| **Measured** | 2026-05-08 |
| **Last commit** | 2026-08-23 |
| **Platforms** | Any Rust target supported by the RustCrypto primitive crates |
| **Install** | cargo add hpke-ng |
| **Links** | [repository](https://github.com/symbolicsoft/hpke-ng) · [documentation](https://docs.rs/hpke-ng) · [benchmark](https://symbolic.software/blog/2026-05-08-hpke-ng/) |

## Verdict

Across 126 criterion comparisons hpke-ng won 103, tied 19 and lost 4. The gains are in KEM and setup overhead, not the AEAD: X25519 decap 21.96 vs 37.03 µs (hpke-rs), single-shot open about 35-42% faster on small messages, ML-KEM-768 decap 18.58 vs 40.86 µs, and secret export about 4x; on large payloads all three libraries converge on the same primitive cost and hpke-rs is 5% faster at 64 KiB seal.

**Why tier C:** First-party, by a firm that also publishes audit findings against hpke-rs's vendor. The benchmark is in the repository (cargo bench --features comparative) with RUSTFLAGS, LTO and codegen-units stated, but the machine is only 'Apple Silicon M-series' and the rustc version is not given; encap/decap rows compare hpke-ng's raw KEM op against the competitors' full setup calls.

## Use it when

- Servers or relays that open many small HPKE messages, where setup and decap dominate
- Post-quantum HPKE with ML-KEM or X-Wing, where cached expanded keys halve decap time
- Protocols that call the HPKE export interface (MLS, OHTTP-style key derivation)

## Skip it when

- Messages are tens of KiB or larger: the AEAD primitive dominates and all three libraries reach the same speed
- You need to swap in the libcrux backend, which hpke-rs supports and hpke-ng deliberately does not

## How it is fast

The ciphersuite is a type parameter, so dispatch is monomorphized instead of going through hpke-rs's provider trait objects; private keys cache the recipient's serialized public key (saving a scalar multiplication on every decap) and ML-KEM keys keep the expanded decapsulation key instead of re-deriving it; AES-GCM contexts keep round keys and GHASH tables from the key schedule; nonces are built in stack arrays.

## What it costs

- RustCrypto backend only; no pluggable provider
- Public keys are larger in memory because parsed encapsulation keys are cached

## Problems with the evidence

- First-party benchmark from a security firm that is also positioning hpke-ng against hpke-rs on audit grounds
- The hpke-ng encap and decap rows time the raw KEM operation, while hpke-rs and rust-hpke are timed through setup_sender/setup_receiver (KEM plus key schedule plus context), which flatters those rows
- Hardware given only as 'Apple Silicon M-series'; no x86 numbers
- Post-quantum rows enable an experimental hpke-rs feature flag that upstream marks as broken pre-releases

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> across 126 head-to-head measurements, 76 against hpke-rs and 50 against rust-hpke
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> hpke-ng wins 103, ties 19, and loses 4
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> vs hpke-rs 76 benchmarks 62 wins 10 tied 4 losses vs rust-hpke 50 benchmarks 41 wins 9 tied 0 losses
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> encap † 37.97 µs 40.45 µs 30.41 µs −20% rs · −25% rh decap † 37.03 µs 32.00 µs 21.96 µs −41% rs · −31% rh
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> 64 B 38.19 µs 35.52 µs 23.21 µs −39% rs · −35% rh
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> 16 KiB 61.20 µs 58.12 µs 45.32 µs −26% rs · −22% rh
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> encap † 24.62 µs 14.70 µs −40% rs decap † 40.86 µs 18.58 µs −55% rs
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> 16 B 497.37 ns 117.09 ns −76% rs
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> at 64 KiB the AEAD primitive owns the wall time and hpke-rs's slightly tighter inner loop edges ahead by 5%, the only post-setup loss in the entire suite.
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> RUSTFLAGS="-C target-cpu=native" , lto = "thin" , codegen-units = 1 . Apple Silicon M-series, macOS.
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> Their nearest public API is setup_sender / setup_receiver, which performs the KEM operation plus the HPKE key schedule plus Context construction.
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> comparative = ["pq"]
>
> — [github.com/symbolicsoft/hpke-ng/blob/cf6d1dbb6f7c3dfd8ffd7671ff88de…](https://github.com/symbolicsoft/hpke-ng/blob/cf6d1dbb6f7c3dfd8ffd7671ff88dedd87242fbe/Cargo.toml)

> single-shot open · X25519 + HKDF-SHA-256 + ChaCha20-Poly1305 hpke-rs rust-hpke hpke-ng
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

> KEM operations · ML-KEM-768 (rust-hpke unsupported)
>
> — [symbolic.software/blog/2026-05-08-hpke-ng/](https://symbolic.software/blog/2026-05-08-hpke-ng/)

</details>
