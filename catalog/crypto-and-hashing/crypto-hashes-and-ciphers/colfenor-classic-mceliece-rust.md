# classic-mceliece-rust (Classic McEliece KEM port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Pure-Rust port of the Classic McEliece post-quantum KEM; decapsulation beats the C reference, but key generation and encapsulation are mostly slower.

| | |
|---|---|
| **Beats** | The Classic McEliece C reference implementation (NIST round 3 ref code) |
| **Claimed result** | Cycles, Rust v2.0.0 vs C reference: mceliece348864 dec 42,046,357 vs 73,801,300 and complete KEM 460,062,191 vs 434,103,000; mceliece460896 complete KEM 1,326,425,784 vs 760,993,000; mceliece8192128 complete KEM 3,129,183,262 vs 1,635,550,000. Rust decapsulation faster in 9 of 10 variants, encapsulation slower in all 10, complete KEM slower in 6 of 10 (derived from page data) |
| **Workload** | Key generation, encapsulation, decapsulation and a complete KEM round for all ten Classic McEliece parameter sets |
| **Metric** | CPU clock cycles |
| **Hardware** | Lenovo ThinkPad x260, Intel Core i5-6200U @ 2.30GHz |
| **Toolchain** | criterion 0.3.5 (rustc version not stated); C measured with Google benchmark and PFM, frequency scaling disabled |
| **Measured** | 2022-09 |
| **Last commit** | 2025-02-21 |
| **Platforms** | Any (pure Rust; large stack use for some variants) |
| **Install** | cargo add classic-mceliece-rust (one variant feature at a time, default mceliece348864) |
| **Links** | [repository](https://github.com/Colfenor/classic-mceliece-rust) · [documentation](https://docs.rs/classic-mceliece-rust) · [benchmark](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md) |

## Verdict

The README's cycle counts show the Rust port decapsulating faster than the C reference in 9 of 10 parameter sets (42,046,357 vs 73,801,300 cycles for mceliece348864), but encapsulation is slower in all 10, key generation in 9 of 10, and the complete KEM in 6 of 10 (1,326,425,784 vs 760,993,000 for mceliece460896). The C table is also internally inconsistent (for mceliece6688128f the complete KEM takes fewer cycles than key generation alone), and the comparison is against the unoptimised reference code rather than the AVX2 implementations.

**Why tier C:** First-party; CPU and benchmark harnesses (criterion 0.3.5, Google benchmark) are stated and the bench code is public, but the rustc version and build flags used are not, and the C numbers look noisy.

## Use it when

- You need Classic McEliece in pure Rust without linking C
- Workloads dominated by decapsulation

## Skip it when

- Maximum speed: the optimised AVX2 C implementations are much faster than the reference code both are compared with
- Key generation-heavy use, where the port is mostly slower

## How it is fast

A close port of the C reference code to Rust, with an optional stack-only API for no_std; the README does not explain why decapsulation is faster and the other operations slower.

## What it costs

- Very large public keys (inherent to Classic McEliece)
- Only one parameter set can be enabled per build

## Problems with the evidence

- Compared with the unoptimised C reference, not the AVX2 versions
- C numbers are internally inconsistent in places
- Benchmark data from v2.0.0 (2022); README says later changes were insignificant

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> The rust implementation v2.0.0 yielded the following runtime results:
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> <tr><td>mceliece348864</td><td>460,062,191</td><td>439,682,143</td><td>222,424</td><td>42,046,357</td></tr>
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> <tr><td>mceliece460896</td><td>1,326,425,784</td><td>1,434,864,061</td><td>487,522</td><td>111,547,716</td></tr>
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> <tr><td>mceliece8192128</td><td>3,129,183,262</td><td>2,754,933,130</td><td>965,822</td><td>247,083,745</td></tr>
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> The C reference implementation yielded the following runtime results:
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> <tr><td>mceliece348864</td><td>434,103,000</td><td>437,187,000</td><td>187,557</td><td>73,801,300</td></tr>
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> <tr><td>mceliece460896</td><td>760,993,000</td><td>894,497,000</td><td>298,041</td><td>154,507,000</td></tr>
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> <tr><td>mceliece6688128f</td><td>109,471,000</td><td>760,298,000</td><td>414,358</td><td>298,173,000</td></tr>
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> <tr><td>mceliece8192128</td><td>1,635,550,000</td><td>760,619,000</td><td>428,112</td><td>361,999,000</td></tr>
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

> The tests were done on a Lenovo Thinkpad x260 (Intel Core i5-6200U CPU @ 2.30GHz). In the case of rust, [criterion 0.3.5](https://crates.io/crates/criterion) has been used
>
> — [github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b6…](https://github.com/Colfenor/classic-mceliece-rust/blob/6e5ce0cbba807e5288b677cee07224a8e30a0876/README.md)

</details>
