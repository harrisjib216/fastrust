# iets (Nix client and evaluator re-implemented in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `LGPL-2.1-or-later` · 🟢 active

> Rust re-implementation of the Nix client: evaluates NixOS configs 2x to 2.7x faster than Nix on one core, up to 6.3x on four.

| | |
|---|---|
| **Beats** | Nix 2.36.0 (CppNix, the reference evaluator); also Lix 2.95.2, fix 0.3.0 and brix |
| **Claimed result** | README: 2-2.7x faster than Nix 2.36.0 on one core and 3.7-6.3x on four. nixos-plasma, warm cache: Nix 3.467 s, iets 1 worker 1.284 s (2.7x), 4 workers 0.554 s (6.3x), Lix 3.688 s; cold cache: Nix 4.327 s, iets 2.140 s (2.0x) and 0.873 s (5.0x); nixos-minimal: Nix 1.654 s, iets 0.653 s (2.5x) and 0.374 s (4.4x) |
| **Workload** | Evaluate the toplevel derivation of three NixOS configurations (plasma desktop, server, minimal) from nixpkgs 26.11, warm and cold page cache. |
| **Metric** | mean wall time (hyperfine) |
| **Hardware** | AMD Ryzen 9 7950X3D (32 threads) |
| **OS** | Linux, kernel 6.18.58 |
| **Measured** | 2026-12-05 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and macOS (client only; builds go to a nix-daemon or remote builder) |
| **Install** | cargo install iets (or the Nix flake) |
| **Links** | [repository](https://github.com/numtide/iets) · [benchmark](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma.md) |

## Verdict

hyperfine runs evaluating three NixOS configurations show iets 2.0x to 2.7x faster than Nix 2.36.0 on one worker and 3.7x to 6.3x on four across warm and cold page cache (nixos-plasma, warm: 1.284 s and 0.554 s against 3.467 s; the smallest four-worker gain, 3.7x, is nixos-minimal with a cold cache). Two qualifiers: iets is only mostly compatible with Nix, and its library never frees memory, which helps a one-shot evaluation but rules out long-running use.

**Why tier C:** First-party, with the hyperfine scripts and raw results in the repository and the machine and tool versions recorded, but no compiler details; the project describes itself as LLM-written.

## Use it when

- Evaluating large NixOS or flake configurations in CI or locally, where Nix evaluation time dominates

## Skip it when

- Embedding the evaluator in a long-running program: the library never frees memory
- You rely on Nix features it lacks (remote flake refs, some fetchers, most nix subcommands)

## How it is fast

A new evaluator that runs on several worker threads, plus a library that never frees memory, which removes garbage-collection work from one-shot evaluations.

## What it costs

- Never freeing memory: unbounded growth in long-lived processes

## Problems with the evidence

- Mostly, not fully, compatible with Nix; unsupported operations fall back to the real nix
- Self-described LLM-ware: the maintainer says the internals are not fully understood
- First-party numbers on one machine

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> iets evaluates NixOS configs 2-2.7x faster than Nix 2.36.0 on one core, and 3.7-6.3x faster on four
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/README.md)

> The library never frees memory, so don't embed it in a long-running
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/README.md)

> This project is LLM-ware.
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/README.md)

> iets is mostly, but not fully compatible
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/README.md)

> | `nix` | 3.467 ± 0.030 |  |  |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma.md)

> | `lix` | 3.688 ± 0.015 | +6.4% |  |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma.md)

> | `iets w1` | 1.284 ± 0.006 | -63.0% | (2.7x faster) |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma.md)

> | `iets w4` | 0.554 ± 0.006 | -84.0% | (6.3x faster) |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma.md)

> | `nix` | 4.327 ± 0.009 |  |  |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma-cold.md)

> | `iets w1` | 2.140 ± 0.045 | -50.5% | (2.0x faster) |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma-cold.md)

> | `iets w4` | 0.873 ± 0.003 | -79.8% | (5.0x faster) |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-plasma-cold.md)

> | `nix` | 1.654 ± 0.012 |  |  |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-minimal.md)

> | `iets w1` | 0.653 ± 0.002 | -60.5% | (2.5x faster) |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-minimal.md)

> | `iets w4` | 0.374 ± 0.007 | -77.4% | (4.4x faster) |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-minimal.md)

> | `iets w4` | 0.580 ± 0.004 | -73.2% | (3.7x faster) |
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/nixos-minimal-cold.md)

> host: agents, 32 cores, AMD Ryzen 9 7950X3D 16-Core Processor, kernel 6.18.58
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/env.txt)

> date: 2026-12-05T15:58:51Z
>
> — [github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c66…](https://github.com/numtide/iets/blob/4d3d3385cadc95b4fc9f2409365b84a3e60c6626/bench/results/env.txt)

</details>
