# S-two (stwo-cairo, the Cairo prover on stwo)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (nightly)` · `Apache-2.0` · 🟢 active

> StarkWare's Circle STARK prover for Cairo programs, 4-8x faster than the C++ Stone prover it replaces in an open harness, and able to prove sizes where Stone runs out of memory.

| | |
|---|---|
| **Beats** | StarkWare's previous C++ Stone prover (run through stone-cli with the dynamic layout) proving the same Cairo programs; RISC Zero, SP1, OpenVM and Jolt appear in the same tables |
| **Claimed result** | Fibonacci n=32768: 13.198 s vs Stone 56.325 s; n=65536: 11.372 s vs 95.468 s (4.3x and 8.4x, derived from page data); peak memory 11.08 GB vs 59.44 GB and 11.46 GB vs 118.54 GB; Stone runs out of memory from n=131072 while S-two proves n=4194304 in 60.939 s. SHA-256 of 256 bytes: 17.978 s vs Stone 10.835 s (Stone faster); 8192 bytes: 14.979 s vs 116.467 s |
| **Workload** | Prove Cairo programs computing n Fibonacci iterations and the SHA-256 of n bytes, CPU only, with zkSecurity's zkvm-benchmarks harness |
| **Metric** | prover wall time (s) and peak memory (GB) |
| **Hardware** | AMD EPYC-Rome, 48 vCPUs (24 cores, 2 threads per core), 184.25 GB RAM |
| **OS** | Ubuntu 24.04.2 LTS |
| **Toolchain** | Rust nightly-2025-04-06, RUSTFLAGS="-C target-cpu=native -C opt-level=3", cargo build --release |
| **Measured** | 2025-07-03 |
| **Last commit** | 2026-08-13 |
| **Platforms** | x86_64 and Apple Silicon CPUs; nightly Rust toolchain required |
| **Install** | Build from the repository (git dependency on starkware-libs/stwo-cairo); development continues in starkware-libs/proving |
| **Links** | [repository](https://github.com/starkware-libs/stwo-cairo) · [documentation](https://docs.starknet.io/learn/S-two-book/) · [benchmark](https://docs.starknet.io/learn/S-two-book/benchmarks) |

## Verdict

In the zkSecurity harness published in the S-two book, S-two proves Fibonacci 4.3x to 8.4x faster than Stone with about a fifth to a tenth of the memory, and Stone runs out of memory on every larger size that S-two completes. The one exception is the smallest SHA-256 input (256 bytes), where Stone is faster. The run is from July 2025, so both provers have moved on since.

**Why tier A:** Public harness (zksecurity/zkvm-benchmarks, pinned to the commit the report names) with the CPU, OS, Rust nightly and RUSTFLAGS stated; the results are hosted on StarkWare's own documentation.

## Use it when

- You prove Cairo programs and are still on the Stone prover
- Your traces are large enough that Stone's memory use is the limit

## Skip it when

- Proof size matters most: S-two's proofs in these tables are about 6x larger than Stone's (789.578 KB vs 125.608 KB at n=32768)
- You need a stable toolchain: the prover builds on Rust nightly

## How it is fast

Circle STARKs over the Mersenne-31 field keep every hot-path field operation in 32-bit integer multiplies and reductions, which vectorize with portable SIMD and parallelize with rayon, instead of Stone's larger-field arithmetic.

## What it costs

- Larger proofs than Stone
- Nightly Rust and a fast-moving codebase that has moved repositories

## Problems with the evidence

- Security levels differ: the report lists Stone at 100 bits and S-two at 96 bits
- Results are from July 2025 and published on StarkWare's own docs, though the harness belongs to zkSecurity
- Stone is slower to start on small inputs: at SHA-256 of 256 bytes it beats S-two
- Single run per point on one cloud VM; peak memory is measured with the harness's monitor

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | [Stone](https://github.com/starkware-libs/stone-prover) | Cairo VM | Cairo | STARK-based | 100 bits | | [S-two](https://github.com/starkware-libs/stwo) | Cairo VM | Cairo | STARK-based | 96 bits |
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> * **Commit Hash**: f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f * **Timestamp**: Thursday, July 03, 2025 20:52:50 UTC
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> Ubuntu 24.04.2 LTS
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> * **Model name**: AMD EPYC-Rome Processor
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> | n | jolt | sp1 | openvm | r0 | stone | stwo | | -: | -: | -: | -: | -: | -: | -: | | 32768 | 3.208 | 15.003 | 34.291 | 17.128 | 56.325 | 13.198 | | 65536 | 5.183 | 18.252 | 42.403 | 29.241 | 95.468 | 11.372 | | 131072 | 9.17 | 24.982 | 57.978 | 52.298 | 💾 | 12.886 |
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> | 4194304 | ❌ | 222.332 | 1042.58 | 1206.76 | 💾 | 60.939 |
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> | 32768 | 6.44 | 5.12 | 7 | 2.3 | 59.44 | 11.08 | | 65536 | 5.83 | 6.42 | 5.43 | 4.58 | 118.54 | 11.46 |
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> | 32768 | 187.615 | 1315.53 | 1708.31 | 223.234 | 125.608 | 789.578 |
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> | 256 | 1.657 | 12.71 | 28.943 | 11.196 | 10.835 | 17.978 | 34.019 | 8.316 | 44.301 |
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> | 8192 | ❌ | 24.037 | 50.539 | 86.688 | 116.467 | 14.979 | 35.564 | 52.48 | 48.995 |
>
> — [docs.starknet.io/learn/S-two-book/benchmarks.md](https://docs.starknet.io/learn/S-two-book/benchmarks.md)

> cd stwo && RUSTFLAGS="-C target-cpu=native -C opt-level=3" cargo build --release
>
> — [github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba…](https://github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f/justfile)

> channel = "nightly-2025-04-06"
>
> — [github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba…](https://github.com/zksecurity/zkvm-benchmarks/blob/f27856ec17fbd9e85ec31cba9c2cb9e96d8dd08f/stwo/rust-toolchain.toml)

> Starting from end of July 2026, all development on this repository is moved to
>
> — [github.com/starkware-libs/stwo-cairo/blob/2b1fb4ded5496fb2db4e8261c…](https://github.com/starkware-libs/stwo-cairo/blob/2b1fb4ded5496fb2db4e8261cd5ee5ef6b710839/README.md)

</details>
