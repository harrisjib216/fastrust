# revm (Rust Ethereum Virtual Machine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust EVM used by Reth, Foundry and Hardhat; an independent 2022 benchmark had it 2.8x faster than geth's EVM but 1.3x slower than evmone.

| | |
|---|---|
| **Beats** | go-ethereum's EVM (geth v1.10.25, called through vm.NewEVM and evm.Call on an in-memory StateDB), with evmone 0.9.1 (C++) in the same table; all measured in December 2022 by the independent evm-bench suite |
| **Claimed result** | Sum over five contracts, revm vs geth vs evmone: 84.8ms vs 235ms vs 66ms; relative to evmone, revm 1.285x and geth 3.561x; snailtracer 53ms vs 163ms (evmone 43ms); erc20.transfer 11.6ms vs 24.6ms; ten-thousand-hashes 4.2ms vs 13.2ms (evmone 2.4ms). revm about 2.8x faster than geth overall and 3.1x on snailtracer (derived from page data) |
| **Workload** | evm-bench: five Solidity contracts compiled with solc (an ERC-20 approve-and-transfer, mint and transfer loop, the snailtracer ray tracer, and 10,000 keccak256 hashes), each deployed once and then called repeatedly; runners time only the contract call, not deployment, and report milliseconds per call. |
| **Metric** | time per contract call |
| **Toolchain** | revm runner built with cargo run -r (revm 2.3.1 from git); geth v1.10.25 via Go modules; evmone 0.9.1 built with CMake in Release mode; compiler versions not stated |
| **Measured** | 2022-12-17 |
| **Last commit** | 2026-11-19 |
| **Platforms** | Any Rust target, including no_std and wasm (it runs inside RISC Zero and SP1 zkVM guests) |
| **Install** | cargo add revm |
| **Links** | [repository](https://github.com/bluealloy/revm) · [documentation](https://docs.rs/revm) · [benchmark](https://github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153b3f7b0d66d/README.md) |

## Verdict

Against geth's EVM it holds: in evm-bench revm (2.3.1 from git) needed 84.8 ms across the five contracts against geth's 235 ms, about 2.8x faster, and was faster on every contract. It was not the fastest EVM, though: evmone took 66 ms, so revm was 1.285x slower than the C++ interpreter, and the table has not been rerun since December 2022 even though both revm (now 43.x) and the suite's revm runner have changed since.

**Why tier B:** Independent of revm's and geth's authors, with public runner code and pinned runner versions in the repository, but the README states no CPU, OS or compiler versions, and the published table is from a single December 2022 run.

## Use it when

- You need an EVM inside a Rust program: a node, a simulator, a test framework, a block builder or a zkVM guest
- You need tracing or custom EVM variants (OP Stack, L2 precompiles) through its inspector and framework APIs

## Skip it when

- Raw interpreter speed is the only goal and C++ is acceptable: evmone was 1.285x faster in the same run
- You are making a decision on the 2022 numbers alone: rerun evm-bench or revm's own benches with current versions

## How it is fast

Today's revm analyzes bytecode once (jump destinations as a bit vector) and then dispatches opcodes through a table of instruction functions over a preallocated stack of 256-bit integers from ruint, which works on four 64-bit limbs without heap allocation; state goes through a journaled cache rather than geth's StateDB with its trie-backed objects and garbage-collected big.Int values. evmone goes further in C++ with precomputed per-block gas and stack checks in its advanced interpreter and intx arithmetic, which is why it stays ahead.

## What it costs

- Pure interpreter: compute-heavy contracts run several times slower than native code (revmc compiles bytecode to native code for that)
- Frequent major version bumps with breaking API changes

## Problems with the evidence

- The table dates from 17 December 2022 and was measured with revm 2.3.1, geth v1.10.25 and evmone 0.9.1; revm is now at 43.x and geth and evmone have had years of optimization since
- In January 2023 the suite's revm runner was switched to call revm-interpreter directly with a dummy host, which is no longer comparable with geth's full evm.Call, but the README table was not rerun with it
- No CPU, OS or compiler versions are stated, and runs are short (2 to 163 ms per call), so the absolute times are only indicative
- Interpreter speed is a small part of a node's block processing time; state access and Merkle trie work usually dominate (see the reth entry)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> |                         | evmone | revm   | pyrevm | geth   | py-evm.pypy | py-evm.cpython | ethereumjs |
>
> — [github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153…](https://github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153b3f7b0d66d/README.md)

> | **sum**                 | 66ms   | 84.8ms | 194ms  | 235ms  | 7.201s      | 19.0886s       | 146.3218s  | | **relative**            | 1.000x | 1.285x | 2.939x | 3.561x | 109.106x    | 289.221x       | 2216.997x  |
>
> — [github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153…](https://github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153b3f7b0d66d/README.md)

> | erc20.transfer          | 8.6ms  | 11.6ms | 22.8ms | 24.6ms | 449.2ms     | 1.6172s        | 3.6564s    | | snailtracer             | 43ms   | 53ms   | 128ms  | 163ms  | 5.664s      | 13.675s        | 135.059s   | | ten-thousand-hashes     | 2.4ms  | 4.2ms  | 12.2ms | 13.2ms | 328.6ms     | 1.511s         | 2.4706s    |
>
> — [github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153…](https://github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153b3f7b0d66d/README.md)

> Time _only_ the EVM interpreter loop.
>
> — [github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153…](https://github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153b3f7b0d66d/runners/README.md)

> Do not time the contract deployment.
>
> — [github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153…](https://github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153b3f7b0d66d/runners/README.md)

> name = "revm" version = "2.3.1"
>
> — [github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5…](https://github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5d8646ea1c5/runners/revm/Cargo.lock)

> let (res, _) = evm.transact();
>
> — [github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5…](https://github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5d8646ea1c5/runners/revm/src/main.rs)

> github.com/ethereum/go-ethereum v1.10.25
>
> — [github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5…](https://github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5d8646ea1c5/runners/geth/go.mod)

> _, _, err := evm.Call(vm.AccountRef(callerAddress), *msg.To(), msg.Data(), msg.Gas(), msg.Value())
>
> — [github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5…](https://github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5d8646ea1c5/runners/geth/runner.go)

> CPMAddPackage("gh:ethereum/evmone@0.9.1")
>
> — [github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5…](https://github.com/ziyadedher/evm-bench/blob/aad8de9d7de5a301f834c45a2983a5d8646ea1c5/runners/evmone/CMakeLists.txt)

> revm-interpreter = { git = "https://github.com/bluealloy/revm", rev="3fda52e", package="revm-interpreter"}
>
> — [github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153…](https://github.com/ziyadedher/evm-bench/blob/994942c07a6716fe6058ef23cef153b3f7b0d66d/runners/revm/Cargo.toml)

> Revm is a highly efficient and stable implementation of the Ethereum Virtual Machine (EVM) written in Rust.
>
> — [github.com/bluealloy/revm/blob/61eb0f231227db0a89f9cd2cd976cc372b6e…](https://github.com/bluealloy/revm/blob/61eb0f231227db0a89f9cd2cd976cc372b6e94d1/README.md)

</details>
