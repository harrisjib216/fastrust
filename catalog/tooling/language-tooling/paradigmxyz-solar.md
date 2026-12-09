# Solar (Solidity compiler)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Paradigm's Rust Solidity compiler: whole-project builds 34-44x faster than solc with projects' own settings and about 100x faster than via-IR solc; its codegen is still experimental.

| | |
|---|---|
| **Beats** | solc 0.8.38, the reference Solidity compiler (C++, single-threaded), forced onto its via-IR pipeline for the headline figure, and with each project's own settings (mostly the legacy pipeline) for the like-for-like one |
| **Claimed result** | Whole-project builds against solc 0.8.38 via-IR, median of five runs on an AMD EPYC 9254 with Solar on eight threads: about 100× faster on average over six projects, 159× on Morpho Blue, 76–159× across the six. With each project's own settings: 44× faster on average over the six and 34× over all nine; over 30× faster with about a third of solc's memory. On one thread: 19× faster than via-IR solc and 7× faster with the projects' own settings. Solar compiles Uniswap v4 core in 0.35 seconds; solc fails on it with via-IR. The 0.3.1 changelog's geometric means: 100.3× at the default thread count, 80.7× at -j8 and 16.5× at -j1 |
| **Workload** | Solar's heavy benchmark suite: archived Foundry Standard JSON inputs for whole projects (Morpho Blue, Solady, PRBMath, forge-std, OpenZeppelin, Tempo Zones, plus Solmate, Solarray and Seaport), passed unchanged to both compilers. The suite measures compile time and peak memory only, targeting Cancun. |
| **Metric** | time (whole-project build) and peak memory |
| **Hardware** | AMD EPYC 9254 (24 cores) |
| **Toolchain** | Solar main at commit 0303bb7d (Solar 0.3), --profile bench, eight threads; solc 0.8.38 (single-threaded); EVM target Cancun |
| **Measured** | 2026-11-02 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux, macOS and Windows binaries; also a Rust library (solar-compiler) and built into Foundry's forge |
| **Install** | foundryup, then forge build --use solar; or cargo install solar-compiler --locked, or a release binary |
| **Links** | [repository](https://github.com/paradigmxyz/solar) · [documentation](https://docs.rs/solar-compiler) · [benchmark](https://www.paradigm.xyz/writing/solar-100-faster-solidity) |

## Verdict

The speedup is large and well documented, but the headline needs two qualifiers. The "100x faster" figure (159x on Morpho Blue) forces solc onto its slow via-IR pipeline, which most of the six projects do not use, and runs Solar on eight threads against single-threaded solc. With each project's own settings Solar is 44x faster over the six projects and 34x over all nine. On one thread it is 19x faster than via-IR solc and 7x faster than solc with the projects' own settings. Solar's code generator is experimental: the project says not to deploy contracts it compiles to production yet, so today the speed is for development builds and tests.

**Why tier A:** First-party, but the benchmark harness and the archived project inputs are in the repository, and the Solar commit, solc version, EVM target, CPU, thread count and median-of-five method are stated. No independent measurement was found. Per-project times appear only in a chart, though the 0.3.1 changelog lists per-project multipliers as text.

## Use it when

- Local forge build and forge test loops on projects that use solc's via-IR pipeline, where solc builds take tens of seconds
- Editor tooling and linting (forge lsp, forge lint and forge fmt use Solar's frontend)
- Analysis tools that need a fast Solidity parser and type checker as a Rust library

## Skip it when

- Compiling contracts for deployment: the project says code generation is experimental and Solar-compiled contracts should not go to production yet
- You need bit-for-bit solc output or verification against solc-compiled bytecode on block explorers

## How it is fast

Solar runs on several threads by default, while solc compiles on one. Its frontend (lexer, parser and lowering to HIR) was built for speed from the start: before it had a backend, its parser benchmarks already beat solc's. Code generation goes through a typed MIR that still knows about Solidity types and operations, then an EVM IR, so redundant checks and storage accesses are removed before stack scheduling. solc's via-IR pipeline instead rewrites Yul and runs a slow optimizer over it. When too many values are live on the stack, Solar spills them to memory instead of failing with "stack too deep".

## What it costs

- Experimental code generator, separate from solc: its bytecode differs from solc's, and the project says not to deploy it yet
- Memory use rises with the thread count
- Compatibility is with Solidity 0.8.*; the project lists divergences from solc

## Problems with the evidence

- First-party; no independent measurement was found
- The headline 100x forces solc onto via-IR, which most of the six projects do not use by default; with their own settings the gap is 34-44x
- Thread counts differ: Solar ran on eight threads against single-threaded solc. On one thread the gap is 7x with the projects' own settings and 16.5-19x against via-IR
- The README says the headline used eight threads, while the 0.3.1 changelog gives 100.3x at the default thread count (now all logical cores) and 80.7x at -j8, so the two documents do not describe the same configuration
- Six of ten whole-project cases are charted; the project explains the omissions (v4-core has no solc via-IR result, and three projects are left off the chart)
- Per-project build times appear only in a chart (build-time.png)
- Solar 0.3 is the first release with code generation. Numbers for earlier releases measured the frontend only (parsing and lowering)

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> On six real-world projects, builds were **about 100× faster on average** than solc's via-IR pipeline, reaching **159×** on Morpho Blue.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/README.md)

> !Whole-project build times with solc forced to via-IR: 76–159× faster across six projects
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/README.md)

> We forced via-IR on every project for solc, though most of these projects build without it by default. We picked six of the ten whole-project cases in our benchmark suite: v4-core has no solc result, and Seaport, Solmate and Solarray are not shown. With each project's own settings, from the same CI run, we were **44× faster on average** over the six and **34×** over all nine.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/README.md)

> against solc 0.8.38, targeting Cancun. [Build from source](#binary-usage) to match it. Build times are the median of five runs on an AMD EPYC 9254 (24 cores), using eight threads (`-j8`); solc is single-threaded.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/README.md)

> Please do not use it in production environments.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/README.md)

> solc 0.8.38 and Solar at commit 0303bb7d. Solar uses its default eight threads, and solc uses one. With via-IR, solc fails on Uniswap v4 core and Seaport with "Stack too deep". Solar compiles Uniswap v4 in 0.35 seconds, and of the five compilers we tested, only Solar builds Seaport with via-IR.
>
> — [paradigm.xyz/writing/solar-100-faster-solidity](https://www.paradigm.xyz/writing/solar-100-faster-solidity)

> With each project's own settings, many of them on solc's quicker legacy pipeline, Solar is over 30× faster on average and needs about a third of solc's memory. On one thread instead of its default eight, Solar is still 19× faster than solc with via-IR, and 7× faster with each project's own settings.
>
> — [paradigm.xyz/writing/solar-100-faster-solidity](https://www.paradigm.xyz/writing/solar-100-faster-solidity)

> Solar: 100× faster Solidity 11.02.2026
>
> — [paradigm.xyz/writing/solar-100-faster-solidity](https://www.paradigm.xyz/writing/solar-100-faster-solidity)

> - **Compile speed.** At the default thread count, Solar compiles via-IR 100.3×   faster than solc (geometric mean over six projects; 80.7× at `-j8`, 16.5× at   `-j1`), and 74.8× faster over all eight projects that solc builds with via-IR.   With each project's own settings it is 42.1× faster over six projects and   31.2× over nine.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/CHANGELOG.md)

> - **All cores by default.** The default thread count is now the number of   logical cores (`-j0`) instead of 8. Pass `-j N` to cap it; memory use rises   with the thread count.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/CHANGELOG.md)

> > This is the first release with code generation, and it is experimental. Try it > locally and report bugs, but do not deploy contracts compiled by Solar to > production yet.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/CHANGELOG.md)

> A `heavy` suite additionally compiles ten vendored whole-project inputs end to end; they take from seconds to minutes on solc, participate only in the compilation-time table, and skip size, gas, and runtime comparisons.
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/benches/README.md)

> suite passes each archived Foundry Standard JSON input unchanged to both compilers, so it includes the project's test sources and build settings. It records compile time (and peak RSS) only
>
> — [github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dce…](https://github.com/paradigmxyz/solar/blob/da348ee48f7d33d6aae3a1703086d0dcee9eedae/benches/README.md)

</details>
