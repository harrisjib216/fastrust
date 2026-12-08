# curve25519-dalek and ed25519-dalek (AVX2 and AVX-512 IFMA backends)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure-Rust Ed25519 and X25519: the AVX2 backend verifies 35% faster than the serial one and beats ring on x86_64, but aws-lc-rs signs 2.2x faster and dalek's X25519 trails ring.

| | |
|---|---|
| **Beats** | curve25519-dalek's own serial u64 backend (what aarch64 and other non-x86_64 targets, and x86_64 CPUs without AVX2, run), on an Intel i7-10700K; and ring 0.17.14 and aws-lc-rs 1.18.2 Ed25519 and X25519 in graviola's benchmark on a Ryzen 9 7940HS and an Apple M2 |
| **Claimed result** | Intel 10700K, serial u64 vs AVX2 backend: Ed25519 verification 40.144 vs 25.963 µs (-35.603%); signing 15.017 vs 13.906 µs (-7.3967%); key generation 13.973 vs 13.108 µs (-6.5062%); batch verification of 64 signatures 1.2136 ms vs 936.85 µs (-22.543%) and of 256 4.1868 vs 2.8864 ms (-31.061%). Ryzen 9 7940HS, ed25519-dalek 3.0.0 vs ring 0.17.14: signing 13.164 vs 16.717 µs, verification 25.634 vs 31.785 µs; aws-lc-rs signs in 6.0213 µs. X25519 there: dalek 19,580 kx/sec vs ring 22,866 and aws-lc-rs 42,906. Apple M2: signing 11.177 µs for dalek vs 10.171 µs for ring; X25519 dalek 24,530 vs ring 26,564 and aws-lc-rs 41,330 kx/sec. Ratios: AVX2 1.55x on verification; dalek 1.27x ring's signing and 1.24x its verification on x86_64; aws-lc-rs 2.2x dalek's signing and X25519 rate (derived from page data) |
| **Workload** | ed25519-dalek's criterion benches (sign, verify, verify_strict, verify_batch over 4 to 256 signatures, key generation) under each curve25519-dalek backend; graviola-bench: Ed25519 signing a 6-byte message and verifying a 4-byte one with the key parsed outside the loop (ring's UnparsedPublicKey is decoded inside it), and X25519 key generation plus key agreement. |
| **Metric** | latency |
| **Hardware** | Intel Core i7-10700K at stock (README table); Framework 16 laptop with AMD Ryzen 9 7940HS and MacBook Pro M2 (2022) (graviola) |
| **OS** | Not stated for the README table; Linux on the x86_64 laptop and macOS on the M2 (graviola) |
| **Toolchain** | README: cargo bench, and RUSTFLAGS='-C target_cpu=native' with cargo +nightly for the vector backends; no rustc version. graviola-bench: criterion, thin LTO in profile.bench, no rustc version or target-cpu stated |
| **Measured** | 2023-01 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Any target (32- and 64-bit serial backends, plus fiat-crypto); AVX2 backend on x86_64, chosen at runtime; AVX-512 IFMA backend only when built with avx512ifma and avx512vl target features (rustc 1.89 or nightly) |
| **Install** | cargo add ed25519-dalek (or x25519-dalek, or curve25519-dalek); the AVX2 backend is on by default on x86_64 |
| **Links** | [repository](https://github.com/dalek-cryptography/curve25519-dalek) · [documentation](https://docs.rs/curve25519-dalek) · [benchmark](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md) |

## Verdict

The ed25519-dalek README shows the AVX2 backend cutting a single verification from 40.144 to 25.963 µs (35.6%) and batch verification by 22-34% on an i7-10700K, but signing and key generation by only about 7%; the backend is already picked at runtime on x86_64, so there is nothing to switch on. In graviola's independent run, ed25519-dalek 3.0.0 signs and verifies faster than ring on a Ryzen 9 7940HS, but aws-lc-rs signs in less than half the time, ring signs faster on the M2 (no vector backend there), and x25519-dalek is the slowest Rust X25519 on both machines, because the Montgomery ladder does not use the vector backend.

**Why tier B:** The backend table is first-party, with the CPU and the bench commands stated but no rustc version; the library comparison is a third-party criterion run (graviola's author) with public benchmark code, CPUs and a Cargo.lock, but no rustc version or run date.

## Use it when

- Ed25519 verification or batch verification in pure Rust, with no C compiler in the build
- You need the group-level API (Ristretto, multiscalar multiplication, custom protocols) that ring and aws-lc-rs do not expose
- x86_64 servers verifying many Ed25519 signatures, where verify_batch cut per-signature cost further in the README table

## Skip it when

- Signing or key generation throughput matters: aws-lc-rs and graviola signed in under half dalek's time on both machines
- X25519 key exchange is the hot path: x25519-dalek was behind ring, aws-lc-rs and graviola on x86_64 and the M2
- Expecting the AVX-512 IFMA backend without target-cpu flags: it is compiled only when the target features are enabled, and no numbers for it are published

## How it is fast

The AVX2 and AVX-512 IFMA backends use a modified form of Hisil, Wong, Carter and Dawson's 4-way parallel Edwards formulas, packing the four coordinates of a point into the lanes of one vector so a point addition runs as a few vector multiplies. Only variable-base, double-base and multiscalar multiplication dispatch to them, which is why verification and batch verification gain a third while signing and key generation, dominated by fixed-base multiplication from precomputed tables and SHA-512, gain 7%. X25519's Montgomery ladder runs on the serial field arithmetic.

## What it costs

- Variable-time verification and multiscalar code paths (by design, on public data)
- The vector backends add unsafe SIMD code and code size; --cfg curve25519_dalek_backend="serial" removes them
- The precomputed-tables feature that speeds up mul_base about 4x adds about 400 KB to the binary

## Problems with the evidence

- The backend table dates from January 2023 (percentages corrected in March 2023) and predates curve25519-dalek 4's runtime AVX2 detection; it was run with target_cpu=native on nightly, and the rustc version is not stated
- The README's comment that AVX2 or IFMA is used 'only if compiled for an appropriate target' is out of date for AVX2, which the curve25519-dalek README says is selected at runtime on x86_64
- In graviola-bench the dalek verify loop starts from an already-decompressed VerifyingKey while ring decodes the public key on every call, which favours dalek's verification number
- graviola's report pages are overwritten when the author reruns them; the copies cited were served with Last-Modified 2026-11-06 and carry no run date
- Graviola's author maintains rustls and graviola, competitors in this comparison
- The fiat column's 256-signature row reads 4.6494 μs, apparently a typo for ms

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-08</summary>

> On an Intel 10700K running at stock comparing between the `curve25519-dalek` backends.
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md)

> | signing                         | 15.017 µs | 13.906 µs -7.3967% | 15.877 μs +5.7268% |
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md)

> | signature verification          | 40.144 µs | 25.963 µs -35.603% | 42.118 μs +4.9173% |
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md)

> | batch signature verification/64 | 1.2136 ms | 936.85 µs -22.543% | 1.3028 ms +7.3500% |
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md)

> | batch signature verification/256| 4.1868 ms | 2.8864 ms -31.061% | 4.6494 μs +11.049% |
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md)

> | keypair generation              | 13.973 µs | 13.108 µs -6.5062% | 15.099 μs +8.0584% |
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md)

> # Uses avx2 or ifma only if compiled for an appropriate target. export RUSTFLAGS='-C target_cpu=native' cargo +nightly bench --features "batch"
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/ed25519-dalek/README.md)

> For Intel x86-64 targets, unless otherwise specified, it will build itself with `simd` support, and default to `serial` at runtime if the appropriate CPU features aren't detected.
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/curve25519-dalek/README.md)

> This speeds up `EdwardsPoint::mul_base` and `RistrettoPoint::mul_base` by ~4x, at the cost of ~400KB added to the code size.
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/curve25519-dalek/README.md)

> && target_has_feature("avx512ifma")         && target_has_feature("avx512vl")
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/curve25519-dalek/build.rs)

> modification of the 4-way parallel formulas of Hisil, Wong, Carter, and Dawson.
>
> — [github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b…](https://github.com/dalek-cryptography/curve25519-dalek/blob/015e476fa92ae2b12e4f4e9879ad9942ad95f2b1/curve25519-dalek/docs/parallel-formulas.md)

> Slope 13.123 µs 13.164 µs 13.212 µs
>
> — [jbp.io/graviola/reports/x86_64/ed25519-sign/dalek/report/index.html](https://jbp.io/graviola/reports/x86_64/ed25519-sign/dalek/report/index.html)

> Slope 16.652 µs 16.717 µs 16.791 µs
>
> — [jbp.io/graviola/reports/x86_64/ed25519-sign/ring/report/index.html](https://jbp.io/graviola/reports/x86_64/ed25519-sign/ring/report/index.html)

> Slope 6.0085 µs 6.0213 µs 6.0383 µs
>
> — [jbp.io/graviola/reports/x86_64/ed25519-sign/aws-lc-rs/report/index.…](https://jbp.io/graviola/reports/x86_64/ed25519-sign/aws-lc-rs/report/index.html)

> Slope 25.315 µs 25.634 µs 25.913 µs
>
> — [jbp.io/graviola/reports/x86_64/ed25519-verify/dalek/report/index.html](https://jbp.io/graviola/reports/x86_64/ed25519-verify/dalek/report/index.html)

> Slope 31.673 µs 31.785 µs 31.912 µs
>
> — [jbp.io/graviola/reports/x86_64/ed25519-verify/ring/report/index.html](https://jbp.io/graviola/reports/x86_64/ed25519-verify/ring/report/index.html)

> Slope 11.161 µs 11.177 µs 11.198 µs
>
> — [jbp.io/graviola/reports/aarch64/ed25519-sign/dalek/report/index.html](https://jbp.io/graviola/reports/aarch64/ed25519-sign/dalek/report/index.html)

> Slope 10.164 µs 10.171 µs 10.177 µs
>
> — [jbp.io/graviola/reports/aarch64/ed25519-sign/ring/report/index.html](https://jbp.io/graviola/reports/aarch64/ed25519-sign/ring/report/index.html)

> X25519 key agreement
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> dalek 19,580 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> ring 22,866 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 42,906 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> dalek 24,530 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> ring 26,564 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs 41,330 kx/sec
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> dalek version: curve25519-dalek 5.0.0, x25519-dalek 3.0.0
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> ring version: ring 0.17.14
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> aws-lc-rs version: aws-lc-rs 1.18.2, aws-lc-sys 0.46.0
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Framework 16 with AMD Ryzen 9 7940HS CPU
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> Macbook Pro M2 (2022)
>
> — [jbp.io/graviola/](https://jbp.io/graviola/)

> name = "ed25519-dalek" version = "3.0.0"
>
> — [jbp.io/graviola/reports/x86_64/Cargo.lock](https://jbp.io/graviola/reports/x86_64/Cargo.lock)

> let public_key =             ring::signature::UnparsedPublicKey::new(&ring::signature::ED25519, public_key);
>
> — [github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f052…](https://github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f05293/graviola-bench/benches/ed25519.rs)

> let verifying_key = VerifyingKey::from_bytes(public_key).unwrap();
>
> — [github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f052…](https://github.com/ctz/graviola/blob/1ba360798c97d03fad541107cfe0aaecf9f05293/graviola-bench/benches/ed25519.rs)

</details>
