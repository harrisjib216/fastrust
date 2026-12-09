# Blockchain clients, EVMs and Ethereum tooling

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md)</sub>

**The default:** geth and its EVM (evmone as the C++ reference), solc, Hardhat, ethers-rs, RISC Zero for zkVM proving.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ark-ff-optimized (Goldilocks prime field for arkworks)**](andrewmilson-optimized-fields.md) | Drop-in arkworks field for the Goldilocks prime 2^64 - 2^32 + 1, about 1.5x faster multiplication and 2x faster inversion than arkworks' generic Montgomery field. | C | ✅ Holds up |
| [**asmcrypto (8-lane AVX-512 secp256k1 ecrecover and Keccak-256)**](atomicincrement-asmcrypto.md) | AVX-512 IFMA batch ecrecover for Ethereum nodes: about 1.4x libsecp256k1's per-signature throughput on one Zen 5 core when eight signatures are processed together. | C | ✅ Holds up |
| [**bitcoin_slices (zero-allocation Bitcoin block and transaction parsing)**](rcasatta-bitcoin-slices.md) | Read-only Bitcoin block and transaction parser over borrowed byte slices that parses a mainnet block about 11x faster than rust-bitcoin deserialization. | C | ✅ Holds up |
| [**btc-vanity (vanity address search, CPU and Metal)**](emivvvvv-btc-vanity.md) | Bitcoin/Ethereum/Solana vanity-address searcher whose single CPU worker tests 15.5% more Bitcoin candidates per second than vgen. | C | ✅ Holds up |
| [**circom-witness-rs (Circom witness generator)**](philsippl-circom-witness-rs.md) | A drop-in Circom witness generator that runs a precompiled circuit graph: about 25x faster than Circom's WASM generator and 10x faster than its C++ one on Semaphore depth 30. | C | ✅ Holds up |
| [**solana-invoke (cross-program invocation for Solana programs)**](solana-foundation-solana-invoke.md) | Drop-in for solana_program's invoke that skips copies and allocations; a two-account CPI cost 392 or 197 compute units instead of 536. | C | ✅ Holds up |
| [**Reth (Ethereum and OP Stack execution client)**](paradigmxyz-reth.md) | Rust Ethereum client: Base measured 1.4x faster median and 3.3x faster p99 block building than Geth archive nodes on 6x less disk; independent mainnet replays are mixed. | B | 🟡 Holds up in part |
| [**revm (Rust Ethereum Virtual Machine)**](bluealloy-revm.md) | Rust EVM used by Reth, Foundry and Hardhat; an independent 2022 benchmark had it 2.8x faster than geth's EVM but 1.3x slower than evmone. | B | 🟡 Holds up in part |
| [**SP1 (RISC-V zkVM prover)**](succinctlabs-sp1.md) | RISC-V zkVM: a third-party CPU run proved large programs 5-9x faster than RISC Zero, but RISC Zero was faster on small ones and gave 6x smaller proofs. | B | 🟡 Holds up in part |
| [**Alloy core (alloy-primitives U256 and alloy-sol-types ABI encoding)**](alloy-rs-core.md) | Alloy's primitives and sol! types: 12x faster static ABI encoding and 2.4-3x faster U256 math than ethers-rs in its own benchmarks; dynamic encoding only 1.17x. | C | 🟡 Holds up in part |
| [**ark-msm (multi-scalar multiplication for arkworks)**](snarkify-arkmsm.md) | Pippenger MSM with batch-affine bucket accumulation, signed bucket indexes and GLV, about 2x faster than arkworks 0.3's MSM. | C | 🟡 Holds up in part |
| [**bulletproofs (Ristretto range proofs; zkcrypto fork of dalek-cryptography/bulletproofs)**](zkcrypto-bulletproofs.md) | Pure-Rust Bulletproofs over Ristretto255 whose 2018 benchmark verified 64-bit range proofs about 2x faster than libsecp256k1's implementation and 4.6x faster than Monero's. | C | 🟡 Holds up in part |
| [**Foundry (forge build and test)**](foundry-rs-foundry.md) | Rust Solidity toolkit on revm: faster than Hardhat 2 by several times, but Hardhat 3 runs on revm too and forge's lead is now 1-3x in legacy builds and about 1.1x on large via-IR ones. | C | 🟡 Holds up in part |
| [**Slang Solidity compiler (slang-solx LLVM backend, formerly Matter Labs' solx)**](nomicfoundation-solx.md) | Rust and LLVM Solidity compiler from Hardhat's maker: 8.7x faster than solc's legacy pipeline in its own tests (40x vs via-IR), but alpha and not for deployments. | C | 🟡 Holds up in part |
| [**SonicDB S6 / Carmen (Rust Verkle-trie state database for the Sonic blockchain)**](0xsoniclabs-carmen.md) | Sonic's Rust Verkle-trie state database; 3.2x faster block replay than an authors-extended Geth Verkle (2.85x elsewhere in the paper), BSL-licensed. | C | 🟡 Holds up in part |
| [**Spartan (libspartan zkSNARK)**](microsoft-spartan.md) | Transparent zkSNARK library whose CRYPTO 2020 paper reported provers 36-152x faster than other transparent SNARKs of the time. | C | 🟡 Holds up in part |
| [**ajsonrpc (WebSocket JSON-RPC router for Ethereum nodes)**](tennisbowling-ajsonrpc.md) | Multiplexed WebSocket JSON-RPC router for Ethereum nodes, about 2x the web3 crate on a million concurrent requests. | D | 🟡 Holds up in part |
| [**cita-vm**](cryptape-cita-vm.md) | EVM implementation for the CITA chain that claimed in 2018 to run up to 5x faster than Parity's EVM. | D | 🟡 Holds up in part |
| [**revmc (EVM bytecode to native code compiler for revm)**](paradigmxyz-revmc.md) | Ahead-of-time and JIT compiler from EVM bytecode to native code for revm: 1.85x-19x faster than the interpreter in microbenchmarks, 1-10% on real L1 sync. | D | 🟡 Holds up in part |
| [**tari_bulletproofs_plus (Bulletproofs+ range proofs)**](tari-project-bulletproofs-plus.md) | Audited Bulletproofs+ range proofs that are 96 bytes smaller and roughly 10 to 15% faster than dalek Bulletproofs for single proofs, but slower to verify aggregated ones. | D | 🟡 Holds up in part |
