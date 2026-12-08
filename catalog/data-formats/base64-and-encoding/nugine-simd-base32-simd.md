# base32-simd

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SIMD base32 codec measured 2-8.7x faster decoding and 1.8-5.1x faster encoding than data-encoding, but never published to crates.io.

| | |
|---|---|
| **Beats** | data-encoding 2.x (BASE32, the most-downloaded Rust crate with RFC 4648 base32; the benchmark requires 2.3.3 without a lockfile, so 2.6.0 was current at the run), with RustCrypto's constant-time base32ct 0.2 also measured |
| **Claimed result** | simd-benches, base32-decode in GiB/s of encoded input, runtime detection ('dynamic'): base32-simd 1.759 vs data-encoding 0.880 at 32 characters and 18.734 vs 2.154 at 104864 characters; base32ct 1.193 and 1.253. With target-cpu=native ('static'): 1.844 vs 0.859 and 18.882 vs 2.006. base32-encode in GiB/s, dynamic: 1.140 vs 0.628 at 16 bytes and 7.725 vs 1.528 at 65536 bytes. Scalar code only ('fallback'): decode 1.776 vs 0.881 and 2.183 vs 2.153, encode 1.236 vs 0.641 and 1.769 vs 1.529. Ratios: dynamic decode 2.0x to 8.7x and encode 1.8x to 5.1x over data-encoding, 15x over base32ct at the largest decode; static decode up to 9.4x; scalar 2.0x and 1.9x at the smallest sizes, falling to 1.0x and 1.2x at the largest (derived from page data) |
| **Workload** | Criterion throughput over one random buffer per size: encode of 16 B to 64 KiB and decode of the matching 32 to 104,864 base32 characters, RFC 4648 alphabet with padding, into preallocated output buffers. Three builds: runtime CPU detection (dynamic), -C target-cpu=native (static) and no SIMD (fallback). |
| **Metric** | throughput |
| **Hardware** | AMD EPYC 7763 64-Core Processor (GitHub Actions runner) |
| **OS** | Ubuntu 22.04 on Azure (Linux 6.5.0-1022-azure) |
| **Toolchain** | rustc 1.81.0-nightly (ed7e35f34 2024-07-06), LLVM 18.1.7; bench profile opt-level 3, lto = "fat", codegen-units = 1; cargo-criterion with 1 s warm-up and 1 s measurement; base32-simd at Nugine/simd 77703bee (2024-04-21); data-encoding resolved from "2.3.3" without a lockfile |
| **Measured** | 2024-07-07 |
| **Last commit** | 2026-08-30 |
| **Platforms** | AVX2, SSSE3/SSE4.1, NEON and wasm simd128 kernels, chosen at runtime with the default detect feature or at compile time with target features; scalar fallback elsewhere; no_std; MSRV 1.85 |
| **Install** | Not on crates.io: add base32-simd as a git dependency on https://github.com/Nugine/simd (crates/base32-simd, version 0.9.0-dev) |
| **Links** | [repository](https://github.com/Nugine/simd) · [benchmark](https://nugine.github.io/simd-benches/) |

## Verdict

In the simd-benches run of 2024-07-07, base32-simd with runtime CPU detection decoded 2.0x to 8.7x and encoded 1.8x to 5.1x faster than data-encoding, from 16-32 bytes up to 64 KiB. data-encoding's releases since then (2.7 to 2.11) list no performance changes, and base32-simd's code has had only lint and build fixes, so the gap should still stand. But base32-simd has never been released: crates.io holds only an empty 0.0.0 name reservation, so it can only be used as a git dependency.

**Why tier A:** Public criterion benchmarks in the simd-benches repository, run in GitHub Actions with the rustc nightly, kernel and CPU printed on the results page and the bench profile (opt-level 3, fat LTO, one codegen unit) in the repository. The benchmark and the crate have the same author.

## Use it when

- You encode or decode base32 in bulk (hundreds of bytes and up), where the SIMD path is 5x-9x faster than data-encoding
- A git dependency on an unreleased crate is acceptable in your build

## Skip it when

- You need a crates.io release: there is none, and a published crate cannot depend on a git-only crate
- Inputs are short tokens (TOTP secrets, IDs, onion addresses) of 10-40 bytes, where the measured gain is about 1.6x-2.8x
- You decode secrets and need constant-time code: base32ct is the RustCrypto crate for that
- You need Crockford, z-base-32 or a custom alphabet: base32-simd has only RFC 4648 Base32 and Base32Hex

## How it is fast

Works on 256-bit vectors (or 128-bit on SSSE3, NEON and wasm): decoding validates and maps 32 ASCII characters at a time with byte-shuffle lookup tables, then packs the 5-bit values into bytes with vector shifts and blends; encoding splits input bits into 5-bit groups with shifts and maps them to the alphabet through two 16-entry shuffle tables. The scalar fallback accumulates 8 characters at a time into a 40-bit word through a 256-entry table and writes the 5 bytes at once.

## What it costs

- The project README says it relies heavily on unsafe code
- Git-only dependency: no semver releases and no docs.rs page

## Problems with the evidence

- First-party: the benchmark suite and the crate share an author
- One CI run from 2024-07 on a shared cloud runner, with 1-second criterion measurements; the base32ct static encode row (0.877 GiB/s at 64 B, then 0.547 at 256 B) shows the noise
- The environment block on the page is printed by the job that renders the page, not by each benchmark job, so the CPU and rustc are what that job saw
- The widely used base32 crate is not in the comparison; data-encoding is
- Decode throughput is per encoded character, so per decoded byte it is 5/8 of the figures shown

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> base32-decode (GiB/s) dynamic 32 56 104 416 1640 6560 104864 base32-simd/auto 1.759 3.178 3.836 11.489 15.062 17.718 18.734 base32ct/fallback 1.193 1.179 1.200 1.260 1.244 1.210 1.253 data-encoding/fallback 0.880 1.141 1.435 1.863 2.070 2.124 2.154
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> static 32 56 104 416 1640 6560 104864 base32-simd/auto 1.844 3.359 3.931 11.814 15.441 17.901 18.882 base32ct/fallback 1.273 1.317 1.395 1.620 1.642 1.670 1.669 data-encoding/fallback 0.859 1.108 1.359 1.756 1.923 1.987 2.006
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> fallback 32 56 104 416 1640 6560 104864 base32-simd/auto 1.776 1.852 1.946 2.109 2.156 2.178 2.183 base32ct/fallback 1.198 1.219 1.199 1.260 1.244 1.253 1.254 data-encoding/fallback 0.881 1.147 1.425 1.856 2.065 2.137 2.153
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> base32-encode (GiB/s) dynamic 16 32 64 256 1024 4096 65536 base32-simd/auto 1.140 1.451 2.808 6.399 7.084 7.539 7.725 base32ct/fallback 0.516 0.583 0.669 1.408 1.478 1.592 1.602 data-encoding/fallback 0.628 0.892 1.116 1.426 1.513 1.539 1.528
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> static 16 32 64 256 1024 4096 65536 base32-simd/auto 1.206 1.433 2.915 6.302 7.184 7.801 7.865 base32ct/fallback 0.632 0.760 0.877 0.547 0.561 2.164 2.653
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> fallback 16 32 64 256 1024 4096 65536 base32-simd/auto 1.236 1.492 1.627 1.739 1.758 1.769 1.769 base32ct/fallback 0.513 0.584 0.667 1.408 1.481 1.589 1.603 data-encoding/fallback 0.641 0.897 1.125 1.426 1.516 1.540 1.529
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> 2024-07-07T01:27:22Z
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> rustc 1.81.0-nightly (ed7e35f34 2024-07-06)
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> model name : AMD EPYC 7763 64-Core Processor
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> [dependencies.base32-simd] git = "https://github.com/Nugine/simd.git" rev = "77703beeb183844a15620fa3c427be02534b44bf"
>
> — [github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8d…](https://github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8dca7ad27f6/Cargo.toml)

> data-encoding = "2.3.3"
>
> — [github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8d…](https://github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8dca7ad27f6/Cargo.toml)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8d…](https://github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8dca7ad27f6/Cargo.toml)

> ("data-encoding/fallback", |src, dst| {             data_encoding::BASE32.encode_mut(src, dst);         }),
>
> — [github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8d…](https://github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8dca7ad27f6/benches/base32.rs)

> --plotting-backend disabled -- --warm-up-time 1 --measurement-time 1
>
> — [github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8d…](https://github.com/Nugine/simd-benches/blob/d4ccd30ed2a6b5d3bed8c7ea050db8dca7ad27f6/.github/workflows/benchmark.yml)

> name = "base32-simd" version = "0.9.0-dev"
>
> — [github.com/Nugine/simd/blob/dff9585c080896a9ebdb8d6dcabce17bd69a087…](https://github.com/Nugine/simd/blob/dff9585c080896a9ebdb8d6dcabce17bd69a0874/crates/base32-simd/Cargo.toml)

> "max_version":"0.0.0"
>
> — [crates.io/api/v1/crates/base32-simd](https://crates.io/api/v1/crates/base32-simd)

> This project relies heavily on unsafe code.
>
> — [github.com/Nugine/simd/blob/dff9585c080896a9ebdb8d6dcabce17bd69a087…](https://github.com/Nugine/simd/blob/dff9585c080896a9ebdb8d6dcabce17bd69a0874/README.md)

</details>
