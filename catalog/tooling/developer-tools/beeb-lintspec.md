# lintspec (Solidity NatSpec linter, against natspec-smells)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> NatSpec linter for Solidity that checks Uniswap v4-core in 7 ms where natspec-smells takes 12 s.

| | |
|---|---|
| **Beats** | natspec-smells (@defi-wonderland/natspec-smells, Node.js) run through npx |
| **Claimed result** | Uniswap/v4-core src: natspec-smells 12.445 s vs lintspec 7.3 ms; 1708.61 ± 218.10 times faster (lintspec v0.11.3) |
| **Workload** | Linting NatSpec comments of all Solidity files in Uniswap/v4-core/src with equivalent rules (inheritdoc, constructor NatSpec) |
| **Metric** | mean wall time (hyperfine) |
| **Hardware** | 16-core laptop |
| **OS** | Linux |
| **Last commit** | 2026-11-02 |
| **Platforms** | Linux, macOS, Windows; GitHub Action |
| **Install** | cargo install lintspec |
| **Links** | [repository](https://github.com/beeb/lintspec) · [documentation](https://docs.rs/lintspec) · [benchmark](https://github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196264/README.md) |

## Verdict

Linting Uniswap v4-core's src folder, hyperfine measured lintspec at 7.3 ms against 12.445 s for natspec-smells, which the summary puts at 1708.61 times faster. A gap of that size is not explained by lintspec's multithreading (16.6 ms of user CPU against 14.510 s) or by npx start-up alone; the Node tool spends seconds per run. The comparison is end-to-end CLI time on one repository.

**Why tier C:** First-party hyperfine output with both command lines, the target repository and the lintspec version; hardware is only 'a regular laptop with 16 cores' and the natspec-smells version is not given.

## Use it when

- Checking NatSpec documentation in CI or pre-commit hooks on Solidity projects

## Skip it when

- You depend on a natspec-smells rule that lintspec does not implement

## How it is fast

Parses Solidity sources with the solar-parse crate (Slang optional) and checks files in parallel with rayon, with no Node.js runtime or TypeScript AST tooling.

## What it costs

- Different configuration format and rule names from natspec-smells

## Problems with the evidence

- Single repository and machine; natspec-smells version not stated
- Includes npx start-up in the Node timing

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> linux, lintspec v0.11.3 is about 1700x faster, or 0.06% of the execution time:
>
> — [github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196…](https://github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196264/README.md)

> Benchmark 1: npx @defi-wonderland/natspec-smells --include 'src/**/*.sol' --enforceInheritdoc --constructorNatspec   Time (mean ± σ):     12.445 s ±  0.204 s    [User: 14.510 s, System: 0.461 s]
>
> — [github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196…](https://github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196264/README.md)

> Benchmark 2: lintspec src --compact --param-required struct   Time (mean ± σ):       7.3 ms ±   0.9 ms    [User: 16.6 ms, System: 7.7 ms]
>
> — [github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196…](https://github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196264/README.md)

> 1708.61 ± 218.10 times faster than npx @defi-wonderland/natspec-smells
>
> — [github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196…](https://github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196264/README.md)

> On a regular laptop with 16 cores, linting the [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src` folder on
>
> — [github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196…](https://github.com/beeb/lintspec/blob/a9e8a9437c74d8d4fd30a39e3d25197b98196264/README.md)

</details>
