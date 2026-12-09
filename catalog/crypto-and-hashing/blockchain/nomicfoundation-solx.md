# Slang Solidity compiler (slang-solx LLVM backend, formerly Matter Labs' solx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (driver, frontend and MLIR lowering) with an LLVM and MLIR (C++) backend` · `GPL-3.0 for the slang binary crate; MIT OR Apache-2.0 for the other crates; LLVM fork under Apache-2.0 WITH LLVM-exception` · 🟢 active

> Rust and LLVM Solidity compiler from Hardhat's maker: 8.7x faster than solc's legacy pipeline in its own tests (40x vs via-IR), but alpha and not for deployments.

| | |
|---|---|
| **Beats** | solc, the C++ Solidity compiler, in legacy and via-IR modes, driven by Hardhat 3 (and by forge in the September 2026 tables), on the same nine or seven open-source repositories |
| **Claimed result** | slang alpha vs solc: legacy mode, seven repositories in 18s vs 154s (8.7x); via-IR, nine repositories in 23.6s vs 953s (40x), graph-horizon 79.3x. Earlier slang-solx release with solc's frontend: via-IR 151s vs 749s (5x), legacy 104s vs 174s (1.7x); via-IR per repository, Hardhat with solc vs slang-solx: graph-horizon 285s vs 27s, Solady 152s vs 25s, Uniswap v4 77s vs 13s, lido-core 40s vs 40s; legacy: graph-horizon 47s vs 27s, Uniswap v4 20s vs 13s, ens-verifiable-factory 3.6s vs 3.6s |
| **Workload** | Wall-clock time of a cold compile of complete open-source Solidity repositories (graph-horizon, Solady, Uniswap v4, OpenZeppelin Contracts, Aave v4, Lido, 1inch, ENS), five runs each, built one after another, with solc in legacy and via-IR modes; also compile plus Solidity test runs under Hardhat 3 and forge. |
| **Metric** | build time |
| **Hardware** | Custom GitHub Actions runner with a 32-core CPU at 3.75 GHz (November 2026 alpha post); not stated for the September 2026 post |
| **Toolchain** | Solidity 0.8.34 only for slang-solx in September 2026, 0.8.0 to 0.8.37 for the alpha; compiler build flags not stated |
| **Measured** | 2026-11-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Prebuilt binaries for Linux and macOS on x86_64 and arm64 and for Windows on x86_64; EVM targets Cancun and later |
| **Install** | npm add --save-dev @nomicfoundation/hardhat-slang, then build with a slang profile in Hardhat 3 |
| **Links** | [repository](https://github.com/NomicFoundation/solx) · [documentation](https://nomicfoundation.github.io/solx/latest/) · [benchmark](https://blog.nomic.foundation/announcing-slang-alpha-an-independent-solidity-compiler-that-is-up-to-79x-faster-than-solc/) |

## Verdict

Nomic Foundation reports the alpha end-to-end compiler building seven repositories in 18s against solc's 154s in legacy mode (8.7x) and nine in 23.6s against 953s with via-IR (40x, up to 79.3x on graph-horizon), and its earlier solc-frontend release 1.7x and 5x faster. These are the vendor's own numbers from a 32-core machine, and the via-IR headline compares solc's slow Yul optimizer pipeline with a compiler that ignores the viaIR setting; the like-for-like legacy figure is 8.7x. It is also an alpha that implements about half of solc's validation rules, produces different bytecode and gas use, and is not safe for mainnet deployments, so it is a development-loop accelerator rather than a solc replacement.

**Why tier C:** First-party blog posts with totals in text and per-repository tables for the earlier release; the CPU is described (32 cores at 3.75 GHz) but no OS, compiler versions or exact Hardhat and forge versions, and the alpha's per-repository results are only in images.

## Use it when

- Local build-test loops and CI test runs on large Solidity codebases, especially ones that otherwise need via-IR
- Projects on Solidity 0.8.x with an EVM target of Cancun or later, under Hardhat 3

## Skip it when

- Building bytecode you will deploy: the project says it is not ready for production and not safe for mainnet deployments
- Code whose behavior depends on exact gas, msize() or the free memory pointer, which LLVM code generation changes
- Small projects or older pinned Solidity versions: ens-verifiable-factory and lido-core compiled no faster in the September 2026 tables

## How it is fast

solc compiles on one thread, and its via-IR pipeline spends most of its time in the Yul optimizer. Slang parses and binds Solidity with a frontend rewritten for speed (the post reports 55.4x faster parsing and 234.8x faster binding than its previous version), lowers it to MLIR, and hands code generation to an LLVM backend with an EVM target that compiles in parallel across threads; LLVM's register and stack allocation also avoids solc's stack-too-deep errors without needing via-IR.

## What it costs

- Different bytecode from the reference compiler, so audits and verification against solc output do not carry over
- Depends on a forked LLVM with an EVM target

## Problems with the evidence

- Vendor benchmarks only, from Nomic Foundation, which also makes Hardhat; no independent reproduction yet
- The compiler ignores the viaIR setting (its MLIR pipeline mirrors solc's legacy pipeline), so the 40x and 79.3x via-IR figures compare against solc's slowest mode rather than an equivalent pipeline
- Measured on a 32-core runner; the speedup from parallel compilation shrinks on machines with fewer cores, and the post itself says ratios matter more than absolute seconds
- Only about half of solc's essential validation rules are implemented, so invalid code may be accepted or reported poorly
- Generated bytecode, code size and gas use differ from solc's

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> on average across our benchmarks it compiles 40x faster in via-IR mode and 8.7x faster than solc in legacy mode, with individual repositories up to 79x faster.
>
> — [blog.nomic.foundation/announcing-slang-alpha-an-independent-solidit…](https://blog.nomic.foundation/announcing-slang-alpha-an-independent-solidity-compiler-that-is-up-to-79x-faster-than-solc/)

> Building all 9 repositories below one after another takes solc 953s in total, and it takes slang just 23.6s, a 40x improvement. There are some strong outliers such as graph-horizon: 79.3x faster .
>
> — [blog.nomic.foundation/announcing-slang-alpha-an-independent-solidit…](https://blog.nomic.foundation/announcing-slang-alpha-an-independent-solidity-compiler-that-is-up-to-79x-faster-than-solc/)

> Building all 7 repositories below one after another takes solc 154s, and it takes slang just 18s, a 8.7x improvement .
>
> — [blog.nomic.foundation/announcing-slang-alpha-an-independent-solidit…](https://blog.nomic.foundation/announcing-slang-alpha-an-independent-solidity-compiler-that-is-up-to-79x-faster-than-solc/)

> The runs were done on a custom CI Github runner to ensure consistency, with a 32-core CPU at 3.75 GHz, so comparison ratios of each run are more relevant than the absolute values in seconds.
>
> — [blog.nomic.foundation/announcing-slang-alpha-an-independent-solidit…](https://blog.nomic.foundation/announcing-slang-alpha-an-independent-solidity-compiler-that-is-up-to-79x-faster-than-solc/)

> today only roughly half of the essential validation rules are implemented, so error messages on invalid Solidity are partial.
>
> — [blog.nomic.foundation/announcing-slang-alpha-an-independent-solidit…](https://blog.nomic.foundation/announcing-slang-alpha-an-independent-solidity-compiler-that-is-up-to-79x-faster-than-solc/)

> shows 55.4x faster parsing, and 234.8x faster binding.
>
> — [blog.nomic.foundation/announcing-slang-alpha-an-independent-solidit…](https://blog.nomic.foundation/announcing-slang-alpha-an-independent-solidity-compiler-that-is-up-to-79x-faster-than-solc/)

> Building all nine repos one after another takes solc 749s in total, and it takes slang-solx 151s. A 5x overall improvement.
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> Building all seven repos takes solc 174s in total and slang-solx 104s. A 1.7x overall improvement.
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> graph-horizon 285s 27s 10.6x 274.8 10.3x Solady 152s 25s 6.2x 140.0 5.7x Uniswap v4 77s 13s 6.0x 71.5 5.5x
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> ens-verifiable-factory 6s 3.8s 1.6x 3.6 parity lido-core 40s 40s parity 38.0 0.9x
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> graph-horizon 47s 27s 1.7x 35.3 1.3x Uniswap v4 20s 13s 1.5x 13.7 parity Solady 36s 24s 1.5x 24.1 parity Aave v4 4.7s 3.4s 1.4x 3.0 0.9x 1inch-aqua 4s 4s parity 1.9 0.4x ens-verifiable-factory 3.6s 3.6s parity 1.3s 0.4x
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> introduces a new LLVM-based backend that enables parallel multithreaded compilation, significantly reducing build times compared to solc.
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> But it is not safe for mainnet deployments.
>
> — [blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-tha…](https://blog.nomic.foundation/announcing-slang-solx-a-solidity-compiler-thats-up-to-5x-faster/)

> The project is in development and is not ready for production use.
>
> — [github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e6…](https://github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e615be776fc5/README.md)

> `viaIR` is accepted and ignored with a warning.
>
> — [github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e6…](https://github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e615be776fc5/docs/src/user-guide/04-limitations.md)

> Contracts whose functional behavior depends on exact gas consumption, `msize()`, or the free memory pointer value are not supported.
>
> — [github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e6…](https://github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e615be776fc5/docs/src/user-guide/04-limitations.md)

> Crate **slang** is licensed under GNU General Public License v3.0
>
> — [github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e6…](https://github.com/NomicFoundation/solx/blob/2372ff47bd40fbbaa6c90540ad60e615be776fc5/README.md)

</details>
