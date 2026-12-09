# Foundry (forge build and test)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust Solidity toolkit on revm: faster than Hardhat 2 by several times, but Hardhat 3 runs on revm too and forge's lead is now 1-3x in legacy builds and about 1.1x on large via-IR ones.

| | |
|---|---|
| **Beats** | Hardhat: Hardhat 2 with JavaScript (ethers and mocha) tests in Chainstack's 2022 comparison; Hardhat 3, whose runtime (EDR) is now Rust on revm and which runs Solidity tests natively, with the same solc, in Nomic Foundation's September 2026 measurements |
| **Claimed result** | Foundry README (removed in February): Forge compilation faster than Hardhat by 2.1x to 5.2x. Chainstack (Hardhat 2 with JavaScript tests), compile plus tests: Foundry 1.44 seconds vs Hardhat 5.17 seconds cold, 0.45 seconds vs 3.98 seconds with caches; compiling GEB 8.53 seconds vs 14.56 seconds. Nomic Foundation (Hardhat 3 vs forge, both with solc), cold compile plus Solidity tests in legacy mode: openzeppelin-contracts subset 57s vs 23.8, Uniswap v4 26.4s vs 15.8, Solady 37.7s vs 25.1s, Aave v4 267s vs 246.5, graph-horizon 51.8s vs 52.5s; with via-IR: graph-horizon 289.7s vs 291.3s, Uniswap v4 83.6s vs 73.7s, Solady 154s vs 140.9. forge 2.4x, 1.7x and 1.5x faster on the first three legacy cases and 1.0x to 1.1x with via-IR (derived from page data) |
| **Workload** | Chainstack: one small contract with the same test scenarios written in Solidity for Foundry and in JavaScript for Hardhat, timed with and without cache folders, plus compiling GEB's 26 contracts. Nomic Foundation: wall-clock time over five runs of a cold compile of complete repositories plus running their Solidity tests, end to end, with solc in legacy and via-IR modes. |
| **Metric** | wall-clock build and test time |
| **Toolchain** | solc for both tools in every comparison; Hardhat 2 (2022) and Hardhat 3 (2026); forge and Hardhat versions not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows (x86_64 and aarch64) |
| **Install** | curl -L https://foundry.paradigm.xyz \| bash, then foundryup |
| **Links** | [repository](https://github.com/foundry-rs/foundry) · [documentation](https://getfoundry.sh) · [benchmark](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/) |

## Verdict

Foundry's README claimed compilation 2.1x to 5.2x faster than Hardhat, shown only as charts and removed in February 2026; an independent 2022 test found Forge 3.6x faster than Hardhat 2 on a small project (1.44 s vs 5.17 s cold). Hardhat has since moved to a Rust runtime built on revm and to Solidity tests, and in Nomic Foundation's 2026 measurements with solc in both, forge is still 1.5x to 3x faster on legacy-pipeline build plus test for most repositories (level on graph-horizon, 1.1x on Aave v4), but only 1.0x to 1.1x on the large via-IR builds (graph-horizon, Uniswap v4, Solady), where solc's compile time dominates.

**Why tier C:** The current comparison is published by Hardhat's maker (Nomic Foundation) with per-repository wall-clock times in text but no hardware or tool versions; the independent Chainstack test is from 2022, small and against Hardhat 2; Foundry's own Hardhat claim is chart-only.

## Use it when

- Solidity-first projects with many unit, fuzz and invariant tests, especially on the legacy (non-via-IR) pipeline, where forge's build-plus-test loop was 1.5x to 3x faster than Hardhat 3's on most repositories in Nomic's own table
- You want cheatcodes, forking, scripting with broadcast, and Anvil and Cast in one toolchain

## Skip it when

- Your build is large, via-IR and dominated by solc: Hardhat 3 and forge were within about 1.1x, and Hardhat's slang-solx plugin compiled such repositories 5x to 10x faster than either
- Your tests and deployment scripts are TypeScript-first; Hardhat 3 runs both Solidity and TypeScript tests

## How it is fast

Forge runs Solidity tests directly in revm inside one native process, in parallel across test contracts, instead of driving a JavaScript EVM over JSON-RPC from mocha; it compiles through solc with parallel invocations and an incremental cache, and fuzzing and invariant runs stay in-process. Since Hardhat 2.21 replaced its JavaScript EVM with EDR, a Rust runtime built on revm, and Hardhat 3 added Solidity tests, most of that architectural gap has closed; what remains is per-project overhead and test orchestration, while solc itself is the same in both.

## What it costs

- Tests are written in Solidity, which is awkward for off-chain integration flows
- Both tools share solc's compile time; neither changes it without a different compiler

## Problems with the evidence

- Foundry's 2.1x to 5.2x figure was against Hardhat 2 and only in charts; the README section was removed in February 2026
- Chainstack's 2022 test is a small project with Hardhat 2's JavaScript EVM and JavaScript tests, which Hardhat has since replaced
- The 2026 numbers are published by Nomic Foundation, Hardhat's maker, in a post promoting its own compiler, without hardware, tool versions or run dates
- Test-time differences also reflect different test styles and harnesses for each project; Aave v4's tests did not compile under Hardhat with via-IR

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> **Takeaway: Forge compilation is consistently faster than Hardhat by a factor of `2.1x` to `5.2x`, depending on the amount of caching involved.**
>
> — [github.com/foundry-rs/foundry/blob/8a2f5728c6c31e10344c7acbc520bf38…](https://github.com/foundry-rs/foundry/blob/8a2f5728c6c31e10344c7acbc520bf3822dd27ae/README.md)

> Blazing fast, portable and modular toolkit for Ethereum application development, written in Rust.
>
> — [github.com/foundry-rs/foundry/blob/292c1cc9fd70c00e4af3c1ca30fecaec…](https://github.com/foundry-rs/foundry/blob/292c1cc9fd70c00e4af3c1ca30fecaec43e69d38/README.md)

> Foundry took 1.44 seconds to compile the contract and run all the tests, while Hardhat took 5.17 seconds. Keeping the cache folders, the difference is huge as well: Foundry took 0.45 seconds (almost instant), while Hardhat took 3.98 seconds.
>
> — [chainstack.com/foundry-hardhat-differences-performance/](https://chainstack.com/foundry-hardhat-differences-performance/)

> With Hardhat, it took 14.56 seconds and with Foundry, it took 8.53 seconds
>
> — [chainstack.com/foundry-hardhat-differences-performance/](https://chainstack.com/foundry-hardhat-differences-performance/)

> the only difference was that I wrote the tests for the Hardhat project in JavaScript while I wrote them in Solidity for Foundry.
>
> — [chainstack.com/foundry-hardhat-differences-performance/](https://chainstack.com/foundry-hardhat-differences-performance/)

> Most projects using the EDR release of Hardhat (or newer) saw at least a 2x increase in test running speed, with some experiencing up to a 10x improvement.
>
> — [blog.nomic.foundation/rust-powered-hardhat-present-future/](https://blog.nomic.foundation/rust-powered-hardhat-present-future/)

> Additionally, migrating some dependencies and using revm gave us more control over the stack
>
> — [blog.nomic.foundation/rust-powered-hardhat-present-future/](https://blog.nomic.foundation/rust-powered-hardhat-present-future/)

> To measure performance we tracked wall-clock time across five runs of the cold compile of complete repositories.
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> graph-horizon 51.8s 31.1s 1.7x 52.5s 1.7x openzeppelin-contracts (entire repo) 97s 61s 1.6x - - openzeppelin-contracts (forge-compatiblesubset) 57s 45s 1.3x 23.8 0.5x Aave v4 267s 121s 2.2x 246.5 2.0x Uniswap v4 26.4s 18.7s 1.4x 15.8 0.8x Solady 37.7s 26s 1.5x 25.1s parity
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> graph-horizon 289.7s 30.9s 9.4x 291.3s 9.4x Uniswap v4 83.6s 18.8s 4.5x 73.7s 3.9x Solady 154s 26s 5.8x 140.9 5.3x
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> Aave v4 tests do not compile 121s - tests do not compile -
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

</details>
