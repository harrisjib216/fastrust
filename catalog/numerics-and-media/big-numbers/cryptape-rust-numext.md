# numext (numext-fixed-uint / numext-fixed-hash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🔴 abandoned

> Fixed-width U256/H256 types from Nervos CKB that divided 3x and shifted 5x faster than ethereum-types 0.8.

| | |
|---|---|
| **Beats** | ethereum-types 0.8 U256/H256 (the uint crate); num-bigint 0.2 for gcd |
| **Claimed result** | U256 div 25.826 ns vs 77.300 ns, rem 26.455 ns vs 72.902 ns, add 2.8020 ns vs 4.9152 ns, mul 13.788 ns vs 14.950 ns, shift left 7 2.5196 ns vs 12.426 ns; gcd 2.7444 us vs num_bigint 6.9683 us; U256 serde ser slower: 114.66 ns vs 102.55 ns |
| **Workload** | U256 arithmetic, bit operations and shifts on one operand pair; H256/U256 serde round trips |
| **Metric** | time per operation (criterion) |
| **Hardware** | Intel Core i7-6700 @ 3.40GHz |
| **Measured** | 2019-12 |
| **Last commit** | 2020-10-30 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add numext-fixed-uint numext-fixed-hash |
| **Links** | [repository](https://github.com/cryptape/rust-numext) · [documentation](https://docs.rs/crate/numext-fixed-uint) · [benchmark](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md) |

## Verdict

On an i7-6700, numext's U256 divided in 25.826 ns against 77.300 ns for ethereum-types (3.0x, derived from page data), shifted by 7 bits in 2.5196 ns against 12.426 ns and added in 2.8020 ns against 4.9152 ns, but U256 serialization was slower (114.66 ns vs 102.55 ns). Each op is measured on one operand pair, which matters for division. The baseline is ethereum-types 0.8 from 2019; the uint crate has since been reworked and ruint is now the common fast U256, while numext has had no commits since 2020.

**Why tier B:** First-party criterion output with the CPU stated and benches in the repository, plus an independent 2018-2019 microbenchmark (Crate Race) in which numext-fixed-uint 0.1.2 beat the uint crate 0.5 by 1.6x to 2.1x on factorial-and-divide loops; no rustc version or flags for the first-party run.

## Use it when

- You maintain code that already depends on numext types (for example older Nervos CKB crates)

## Skip it when

- You are choosing a U256 type today; compare against ruint and current uint first

## How it is fast

A procedural-macro constructor generates width-specific code for each type, so loops run over a known number of 64-bit limbs that the compiler can unroll, with dedicated division and shift routines; the README gives no further breakdown against the uint crate's macros.

## What it costs

- Unmaintained since 2020
- Heavy proc-macro code generation lengthens compile times

## Problems with the evidence

- One operand pair per operation
- Baseline is ethereum-types 0.8 from 2019
- U256 serialization was slower than ethereum-types
- Independent check: Crate Race, Veniamin Ilmer's automated cross-crate benchmark (unaffiliated with numext, uint or num-bigint), bencher on an Intel Core i5-6600 under Windows 7 with rustc 1.31.1, results committed in January 2019, compared numext-fixed-uint 0.1.2 with uint 0.5.0 (the crate behind ethereum-types): a 50! in U256 followed by 64 divisions by ten took 70.474 vs 116.127 us and a 95! in U512 with 148 divisions 423.588 vs 902.055 us (1.6x and 2.1x, derived from page data), and a 149-digit string round trip 91.044 vs 918.379 us; num-bigint 0.2 was far faster than both on these division-heavy loops (9.864 and 28.497 us).

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> ### Results on Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> +div/nfuint              time:   [25.820 ns 25.826 ns 25.832 ns] -div/etypes              time:   [77.297 ns 77.300 ns 77.304 ns] +rem/nfuint              time:   [26.454 ns 26.455 ns 26.458 ns] -rem/etypes              time:   [72.860 ns 72.902 ns 72.958 ns]
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> +add/nfuint              time:   [2.7960 ns 2.8020 ns 2.8067 ns] -add/etypes              time:   [4.9120 ns 4.9152 ns 4.9183 ns]
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> +mul/nfuint              time:   [13.786 ns 13.788 ns 13.790 ns] -mul/etypes              time:   [14.946 ns 14.950 ns 14.956 ns]
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> +shift/left/7/nfuint     time:   [2.5193 ns 2.5196 ns 2.5199 ns] -shift/left/7/etypes     time:   [12.425 ns 12.426 ns 12.428 ns]
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> +gcd/nfuint              time:   [2.7441 us 2.7444 us 2.7447 us] -gcd/num_bigint          time:   [6.9668 us 6.9683 us 6.9697 us]
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> -serde/ser/nfuint/u256   time:   [114.36 ns 114.66 ns 115.14 ns] +serde/ser/etypes/u256   time:   [102.49 ns 102.55 ns 102.59 ns]
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> `etypes` is short for [`ethereum-types`](https://crates.io/crates/ethereum-types).
>
> — [github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e…](https://github.com/cryptape/rust-numext/blob/93785e771fcc7d352064689556374e6131779ebd/README.md)

> | **[numext_fixed_uint](https://crates.io/crates/numext_fixed_uint)** | *0.008* | 70.474 | 423.588 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/bigint_arithmetic/README.md)

> | **[uint](https://crates.io/crates/uint)** | 0.016 | 116.127 | 902.055 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/bigint_arithmetic/README.md)

> | **[num_bigint](https://crates.io/crates/num_bigint)** | 0.114 | *9.864* | *28.497* |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/bigint_arithmetic/README.md)

> Speed units are in microseconds per iteration. Less is better.
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/bigint_arithmetic/README.md)

> | **[numext_fixed_uint](https://crates.io/crates/numext_fixed_uint)** | *0.155* | 91.044 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/bigint_parsestr/README.md)

> | **[uint](https://crates.io/crates/uint)** | 0.157 | 918.379 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/bigint_parsestr/README.md)

> for _ in 0..148 {    //Remove all other digits
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/bigint_arithmetic/_numext_fixed_uint.rs)

</details>
