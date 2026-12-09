# Alloy core (alloy-primitives U256 and alloy-sol-types ABI encoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Alloy's primitives and sol! types: 12x faster static ABI encoding and 2.4-3x faster U256 math than ethers-rs in its own benchmarks; dynamic encoding only 1.17x.

| | |
|---|---|
| **Beats** | ethers-rs 2.0.14 (ethers-core's primitive-types U256 and its EthCall/ethabi ABI encoding), and Parity's rlp and ethabi crates, which ethers-rs used; ethers-rs itself is deprecated in favor of Alloy |
| **Claimed result** | ethers-rs vs Alloy, Uniswap V2 swap call: static ABI encoding 1.12 us vs 90.89 ns (12.32x faster), dynamic 2.20 us vs 1.88 us (1.17x faster); U256 getAmountIn 512.47 ns vs 216.32 ns (2.37x faster), getAmountOut 53.82 ns vs 18.19 ns (2.96x faster); RLP encode 86.70 ns vs 26.88 ns (3.23x faster), decode 88.79 ns vs 21.43 ns (4.14x faster) against Parity's rlp; JSON ABI deserialization of Seaport 209.43 us vs 210.67 us (1.01x slower). Announcement: up to 60% faster U256 arithmetic and 10x faster ABI encoding, 35–60% in common DeFi calculations, dynamic encoding around 10% improvement |
| **Workload** | Criterion benchmarks in alloy-rs/examples: ABI-encoding Uniswap V2's swap(uint,uint,address,bytes) call through generated types (static) and through a JSON ABI parsed at runtime (dynamic); computing getAmountIn and getAmountOut for a UniswapV2/SushiSwap arbitrage with identical code over each library's U256; deriving RLP encode and decode for a small struct; serializing and deserializing the JSON ABIs of Seaport, Uniswap V4's PoolManager and a Uniswap V3 pool. |
| **Metric** | latency per operation |
| **Toolchain** | alloy 0.14 and ethers 2.0.14 at the time of the run; rustc version and profile not stated |
| **Measured** | 2025-05 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any Rust target, including no_std and wasm |
| **Install** | cargo add alloy (or alloy-primitives and alloy-sol-types directly) |
| **Links** | [repository](https://github.com/alloy-rs/core) · [documentation](https://docs.rs/alloy-primitives) · [benchmark](https://github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30fedb8dc/benches/BENCHMARKS.md) |

## Verdict

The headline holds for statically typed ABI encoding (90.89 ns vs 1.12 us, 12.32x) and for RLP (3.2x to 4.1x), and Uniswap-style U256 math ran 2.37x to 2.96x faster. But dynamic, runtime-ABI encoding was only 1.17x faster and JSON ABI parsing and serialization were level or slightly slower than ethabi; the announcement's 35-60% U256 figure does not match the 2.4x to 3x in the published table; and the numbers are first-party, without hardware, against a library its authors have deprecated.

**Why tier C:** First-party (Alloy's own examples repository) with public Criterion benchmark code and the crate versions pinned, but no CPU, OS, rustc version or run date beyond the commit.

## Use it when

- New Rust Ethereum code: bots, indexers, simulators and anything else still on ethers-rs, which is deprecated
- Hot paths that encode calls whose ABI is known at compile time, or do heavy U256 math

## Skip it when

- Your ABIs are only known at runtime (wallets, ABI explorers): dynamic encoding was only 1.17x faster
- JSON ABI parsing is your bottleneck: Alloy was level with ethabi or up to 1.09x slower

## How it is fast

The sol! macro parses Solidity at compile time and generates a Rust type per call whose ABI encoding is straight-line code with sizes known up front, where ethers-rs built a vector of dynamic Token values and walked it at runtime. U256 is ruint's fixed four-limb integer with const-generic, inlined arithmetic and fast division, replacing primitive-types' macro-generated U256; alloy-rlp derives encoders that compute the length first and write into a single buffer.

## What it costs

- The sol! macro adds compile time for large ABIs
- API churn across Alloy's 0.x releases before 1.0

## Problems with the evidence

- First-party numbers with no hardware, OS or rustc version; the run used alloy 0.14 in April and May 2025, and Alloy is now at 1.x and 2.x
- The announcement's U256 figure (35-60% faster, up to 60%) does not match the 2.37x and 2.96x in the published table, and its charts are images
- ethers-rs is deprecated, so the comparison mostly matters for migration decisions

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | **`Static`**  | `1.12 us` (✅ **1.00x**) | `90.89 ns` (🚀 **12.32x faster**) | | **`Dynamic`** | `2.20 us` (✅ **1.00x**) | `1.88 us` (✅ **1.17x faster**)   |
>
> — [github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30…](https://github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30fedb8dc/benches/BENCHMARKS.md)

> | **`amountIn`**  | `512.47 ns` (✅ **1.00x**) | `216.32 ns` (🚀 **2.37x faster**) | | **`amountOut`** | `53.82 ns` (✅ **1.00x**)  | `18.19 ns` (🚀 **2.96x faster**)  |
>
> — [github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30…](https://github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30fedb8dc/benches/BENCHMARKS.md)

> | **`Encoding`** | `86.70 ns` (✅ **1.00x**) | `26.88 ns` (🚀 **3.23x faster**) | | **`Decoding`** | `88.79 ns` (✅ **1.00x**) | `21.43 ns` (🚀 **4.14x faster**) |
>
> — [github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30…](https://github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30fedb8dc/benches/BENCHMARKS.md)

> | **`Seaport`**       | `209.43 us` (✅ **1.00x**) | `210.67 us` (✅ **1.01x slower**) |
>
> — [github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30…](https://github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30fedb8dc/benches/BENCHMARKS.md)

> | **`Seaport`**       | `35.43 us` (✅ **1.00x**) | `38.68 us` (✅ **1.09x slower**) |
>
> — [github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30…](https://github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30fedb8dc/benches/BENCHMARKS.md)

> For this benchmark, we are abi-encoding the [`swap` function call](https://github.com/Uniswap/v2-core/blob/ee547b17853e71ed4e0101ccfd52e70d5acded58/contracts/UniswapV2Pair.sol#L159) from Uniswap V2, both statically and dynamically.
>
> — [github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30…](https://github.com/alloy-rs/examples/blob/d47258393f9c62e4fa9b7d9afe4eb0e30fedb8dc/benches/README.md)

> alloy = { version = "0.14", features = [
>
> — [github.com/alloy-rs/examples/blob/3c3f5e44346b9165b4712adc9673230e5…](https://github.com/alloy-rs/examples/blob/3c3f5e44346b9165b4712adc9673230e50656d0d/Cargo.toml)

> ethers = "2.0.14"
>
> — [github.com/alloy-rs/examples/blob/3c3f5e44346b9165b4712adc9673230e5…](https://github.com/alloy-rs/examples/blob/3c3f5e44346b9165b4712adc9673230e50656d0d/Cargo.toml)

> with up to 60% faster U256 arithmetic operations and 10x faster ABI encoding.
>
> — [paradigm.xyz/2025/05/introducing-alloy-v1-0](https://www.paradigm.xyz/2025/05/introducing-alloy-v1-0)

> Alloy’s U256 is built on top of the ruint crate, delivering 35–60% faster arithmetic in common DeFi calculations like AMM math and arbitrage.
>
> — [paradigm.xyz/2025/05/introducing-alloy-v1-0](https://www.paradigm.xyz/2025/05/introducing-alloy-v1-0)

> Static ABI encoding is up to 10x faster in Alloy, while dynamic ABI encoding sees around 10% improvement.
>
> — [paradigm.xyz/2025/05/introducing-alloy-v1-0](https://www.paradigm.xyz/2025/05/introducing-alloy-v1-0)

> `ethers-rs` has been deprecated for [alloy](https://github.com/alloy-rs).
>
> — [github.com/gakonst/ethers-rs/blob/6e2ff0ef8af8c0ee3c21b7e1960f8c025…](https://github.com/gakonst/ethers-rs/blob/6e2ff0ef8af8c0ee3c21b7e1960f8c025bcd5588/README.md)

</details>
