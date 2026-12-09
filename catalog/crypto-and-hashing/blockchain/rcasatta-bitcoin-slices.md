# bitcoin_slices (zero-allocation Bitcoin block and transaction parsing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Read-only Bitcoin block and transaction parser over borrowed byte slices that parses a mainnet block about 11x faster than rust-bitcoin deserialization.

| | |
|---|---|
| **Beats** | rust-bitcoin 0.32 consensus deserialize into bitcoin::Block / bitcoin::Transaction |
| **Claimed result** | block_deserialize: 104902 vs 1177448 ns/iter (slices vs rust-bitcoin); block_sum_outputs: 109554 vs 1189417 ns; tx_deserialize: 13 vs 203 ns; find_tx: 327972 vs 1548186 ns; hash_block_txs: 742792 (650505 with sha2) vs 1976693 ns, or 797423 ns when the rust-bitcoin block is already deserialized; README: "almost 10 times faster", hashing "about 7%" and "30%" faster. Ratios are 11.2x, 10.9x, 15.6x, 4.7x, and 2.7x falling to 1.07x on hashing a ready block (derived from page data) |
| **Workload** | Parsing mainnet block 702861 (and one transaction) from bytes, summing all outputs via a visitor, finding a transaction, and hashing every transaction in the block |
| **Metric** | time (ns/iter, Criterion) |
| **Toolchain** | cargo bench --all-features (Criterion; rustc version not stated, MSRV 1.85.0) |
| **Measured** | 2025-01 |
| **Last commit** | 2026-10-28 |
| **Platforms** | Any Rust target; no_std, no mandatory dependencies |
| **Install** | cargo add bitcoin_slices |
| **Links** | [repository](https://github.com/RCasatta/bitcoin_slices) · [documentation](https://docs.rs/bitcoin_slices) · [benchmark](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md) |

## Verdict

The README's Criterion run (updated January 2025 against rust-bitcoin 0.32) shows block parsing 11x faster and transaction parsing 15x faster, and the gap holds when every output is actually visited (block_sum_outputs, 11x), which answers the obvious objection that the slice parser does less work. Hashing gains are small once rust-bitcoin already has a parsed block (797 vs 743 µs).

**Why tier C:** First-party; the Criterion benchmark is public and runs on a real mainnet block (702861) from bitcoin-test-data, but no CPU, OS or rustc version is stated, and the README notes some runs were on virtual CI machines.

## Use it when

- Indexers, block explorers or database loaders that scan many blocks and only need some fields
- You store raw transactions or blocks as database keys/values (it has a redb feature) and want free serialization

## Skip it when

- You need to modify transactions or build them, since the types are read-only
- You need streaming from a Read source; the whole block must be in memory
- You already hold a deserialized rust-bitcoin Block, where hashing is only about 7% faster

## How it is fast

Parsing only walks the bytes and records slice boundaries, so no Vec, Script or Transaction objects are allocated; a visitor callback sees each input, output or transaction in place, and hashing reuses the original bytes instead of re-serializing.

## What it costs

- Read-only types and a visitor API that needs user-written structs to collect data
- Results borrow the input buffer

## Problems with the evidence

- block_deserialize/slices produces a validated view rather than owned Rust objects, so the bare parse numbers compare different work; the visitor benchmarks (sum_outputs, find_tx) are the fairer comparison
- One block, first-party numbers with no hardware or toolchain stated; the README says sha2 results are not representative on virtual CI machines
- Measured against rust-bitcoin 0.32 in January 2025

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> test tx_deserialize/slices ... bench:                  13 ns/iter (+/- 0) test tx_deserialize/bitcoin ... bench:                203 ns/iter (+/- 4)
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> test block_deserialize/slices ... bench:           104902 ns/iter (+/- 4190) test block_deserialize/bitcoin ... bench:         1177448 ns/iter (+/- 64613)
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> test block_sum_outputs/slices ... bench:           109554 ns/iter (+/- 3753) test block_sum_outputs/bitcoin ... bench:         1189417 ns/iter (+/- 49148)
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> test hash_block_txs/slices ... bench:              742792 ns/iter (+/- 1269) test hash_block_txs/slices_sha2 ... bench:         650505 ns/iter (+/- 3008) test hash_block_txs/bitcoin ... bench:            1976693 ns/iter (+/- 12015) test hash_block_txs/bitcoin_block_ready ... bench: 797423 ns/iter (+/- 4884)
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> test find_tx/slices ... bench:                     327972 ns/iter (+/- 2049) test find_tx/bitcoin ... bench:                   1548186 ns/iter (+/- 60774)
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> `block_deserialize` is almost 10 times faster then `block_deserialize_bitcoin`. It may see unfair  comparison since you can't for example iterate transactions from the resulted object in case of  `block_deserialize`, but looking at the `sum_outputs` example where a visitor is used to access  every outputs in a block we se there isn't noticeable difference.
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> `block_hash` and `block_hash_bitcoin` use the same code to hash, however bitcoin_slice is about 7%  faster because use a slice already available instead of serializing back data.
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> The performance increase is more notable (30%) between `hash_block_txs` and `hash_block_txs_bitcoin`.
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> `*_sha2` are not really representative on virtual CI machines since they are not hardware-accellerated.
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/README.md)

> use bitcoin_test_data::blocks::mainnet_702861;
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/benches/benches.rs)

> bitcoin = { version = "0.32.0", features = ["rand"] }
>
> — [github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0…](https://github.com/RCasatta/bitcoin_slices/blob/9b6b2093e9918f1bb2feba161d0cf1f625f31a57/Cargo.toml)

</details>
