# bcrypt-rust (SIMD batch bcrypt, against the bcrypt crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> API-compatible bcrypt crate whose SIMD backends hash batches in parallel lanes: 4.3x the bcrypt crate's batch throughput on an M5 Max, 1.9x on Zen 4, about equal for one hash.

| | |
|---|---|
| **Beats** | The bcrypt crate 0.19.3 (pure Rust, one hash at a time), the default bcrypt implementation in Rust |
| **Claimed result** | Criterion, bcrypt 0.19.3 vs bcrypt-rust. Apple M5 Max: single hash cost 4 741 µs vs 662 µs (1.12×), cost 12 174.7 ms vs 161.2 ms (1.08×); batch of 16 at cost 4 1417 h/s vs 6118 h/s (4.32×), cost 12 5.79 vs 25.13 h/s (4.34×); verify 718 µs vs 666 µs (1.08×). AMD EPYC Zen 4, 4 vCPU: single hash 972 µs vs 899 µs (1.08×); batch 16 at cost 4 897 vs 1737 h/s (1.94×); verify 977 µs vs 998 µs (0.98×) |
| **Workload** | Hashing and verifying with bcrypt at costs 4 and 12, one password at a time and in batches of 16 on one thread (the bcrypt crate's batch arm is a sequential loop) |
| **Metric** | latency per hash (µs/ms) and hashes per second (Criterion) |
| **Hardware** | Apple M5 Max (aarch64); AMD EPYC Zen 4 Cloudflare sandbox with 4 vCPU |
| **OS** | macOS (M5 Max); Linux sandbox (Zen 4) |
| **Toolchain** | rustc 1.98.0 (M5 Max), rustc 1.99.0 (Zen 4); release builds via cargo bench |
| **Last commit** | 2026-10-05 |
| **Platforms** | Any Rust target, no_std-capable, zero dependencies; NEON, SSE4.1, AVX2, AVX-512 and wasm simd128 backends picked at run time; MSRV 1.89 |
| **Install** | cargo add bcrypt-rust |
| **Links** | [repository](https://github.com/Brooooooklyn/bcrypt-rust) · [documentation](https://docs.rs/bcrypt-rust) · [benchmark](https://github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82bb24c5e7837dfc/README.md) |

## Verdict

The README scopes its claim to batch throughput and the numbers hold as stated: 16 passwords hashed in SIMD lanes on one core gave 4.3x the bcrypt crate's sequential loop on an Apple M5 Max and 1.9x on a 4-vCPU Zen 4. It is explicit that a single hash or verify, the common per-request case, is about the same speed (0.98x-1.12x).

**Why tier A:** First-party, but the Criterion comparison (benches/vs_bcrypt.rs) checks both crates produce byte-identical hashes before timing, and the CPU, rustc version and cost are stated for each machine.

## Use it when

- You hash or verify many passwords at once (bulk migrations, rehashing, batch verification) and can call the batch API
- You want a no_std, dependency-free drop-in for the bcrypt crate's API

## Skip it when

- You hash one password per request: single-hash latency is within about 10% of the bcrypt crate
- You need a password hash for new systems; argon2 or scrypt are the usual recommendation over bcrypt

## How it is fast

One bcrypt hash is a strictly sequential Blowfish key schedule, so SIMD cannot shorten it; instead the backends interleave 4-16 independent hashes in lockstep, one per lane (on NEON an 8-lane interleave in general-purpose registers, as in John the Ripper). Width and S-box lookup strategy are chosen by a one-time run-time shootout on each CPU.

## What it costs

- unsafe SIMD kernels in security-sensitive code, verified byte-exact against scalar and crypt_blowfish but unaudited
- Throughput gains need callers to batch hashes

## Problems with the evidence

- The headline batch figures compare SIMD lanes against a sequential loop; spreading the bcrypt crate over threads is not compared
- Zen 4 figures come from a shared sandbox with about ±10% drift between windows
- The crate has not had an independent security audit, as its README says
- No benchmark date; the 1.0 release was published in early October 2026

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **Apple M5 Max** (aarch64), rustc 1.98.0, cost 5:
>
> — [github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82…](https://github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82bb24c5e7837dfc/README.md)

> **AMD EPYC Zen 4** (x86_64, Cloudflare sandbox, 4 vCPU), rustc 1.99.0, cost 5,
>
> — [github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82…](https://github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82bb24c5e7837dfc/README.md)

> Same machine runs of `benches/vs_bcrypt.rs` (criterion; the sanity gate asserts both crates produce byte-identical strings before timing). The incumbent has no batch API, so its batch arm is the sequential `hash` loop — the pattern real callers use today.
>
> — [github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82…](https://github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82bb24c5e7837dfc/README.md)

> | single hash, cost 4 | 741 µs | 662 µs | 1.12× | | single hash, cost 12 | 174.7 ms | 161.2 ms | 1.08× | | batch 16, cost 4 | 1417 h/s | 6118 h/s | **4.32×** | | batch 16, cost 12 | 5.79 h/s | 25.13 h/s | **4.34×** | | verify, cost 4 | 718 µs | 666 µs | 1.08× |
>
> — [github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82…](https://github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82bb24c5e7837dfc/README.md)

> | single hash, cost 4 | 972 µs | 899 µs | 1.08× | | single hash, cost 12 | 239.4 ms | 240.2 ms | 1.00× | | batch 16, cost 4 | 897 h/s | 1737 h/s | **1.94×** | | batch 16, cost 12 | 3.69 h/s | 7.27 h/s | **1.97×** | | verify, cost 4 | 977 µs | 998 µs | 0.98× |
>
> — [github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82…](https://github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82bb24c5e7837dfc/README.md)

> bcrypt's cost loop is strictly sequential: **one hash cannot be parallelized**. The SIMD backends therefore speed up **batch throughput only**
>
> — [github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82…](https://github.com/Brooooooklyn/bcrypt-rust/blob/1c9f749fac8f1e91b1511c7f82bb24c5e7837dfc/README.md)

</details>
