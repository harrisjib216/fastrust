# InFormal (SystemVerilog formal property verifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust formal property verifier for SystemVerilog; its speed claim over SymbiYosys rests on totals over different sets of designs.

| | |
|---|---|
| **Beats** | SymbiYosys (the open Yosys-based formal flow) and EBMC, each timed on the designs it can read |
| **Claimed result** | SymbiYosys example set: InFormal 14.6 s total (13 designs) vs SymbiYosys 32.9 s (14) and EBMC 214.2 s (12, 17 timeouts); third-party designs: 176.5 s (12) vs 16.1 s (3); InFormal's own tests: 3.6 s (15) vs 2.0 s (1) |
| **Workload** | Proving and covering SVA properties on three design sets, median wall time of three runs per flow, summed over the designs each flow reads. |
| **Metric** | time (summed median wall-clock) |
| **Hardware** | AMD Ryzen 7 8745HS, 16 threads, 26 GB RAM |
| **OS** | Linux |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (x86-64) and macOS (Apple Silicon) |
| **Install** | Build from source with cargo (needs a C++ compiler and Tcl 8.6) |
| **Links** | [repository](https://github.com/mayurkubavat/informal) · [benchmark](https://arxiv.org/html/2612.05161v2) |

## Verdict

The paper says InFormal's 14.6 s total on the SymbiYosys example set beats SymbiYosys's 32.9 s, but the totals cover different designs (13 read by InFormal, 14 by SymbiYosys). On third-party designs InFormal's 176.5 s covers 12 designs against SymbiYosys's 16.1 s for the 3 it can read, so the table mostly measures coverage, not speed on shared work.

**Why tier C:** First-party; the host and pinned commits are stated and the comparison scripts are in the repository, but per-design times on common inputs are not given.

## Use it when

- You want an open formal flow that refuses unsupported SystemVerilog instead of guessing, with checked verdicts

## Skip it when

- You need a demonstrated speedup over SymbiYosys on the same designs: none is published

## How it is fast

Compiles SystemVerilog and SVA to word-level Btor2 and runs a parallel portfolio of in-house engines (BMC, k-induction, IC3) instead of SymbiYosys's per-task synthesis and solver invocations.

## What it costs

- Refuses unmodelled constructs, so some designs other tools accept are not read

## Problems with the evidence

- Totals are over different design subsets per tool
- First-party benchmark on one host

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> In the SymbiYosys set, divider takes 7.3 s and fib takes 4.7 s of the 14.6 s total, beating SymbiYosys’s 32.9 s total.
>
> — [arxiv.org/html/2612.05161v2](https://arxiv.org/html/2612.05161v2)

> Median Wall Time (Seconds) Over Three Idle-Machine Runs for Designs Read by Each Flow
>
> — [arxiv.org/html/2612.05161v2](https://arxiv.org/html/2612.05161v2)

> Design set InFormal SymbiYosys EBMC InFormal tests 3.6 (15) 2.0 (1) 11.9 (15; 2 timeouts) SymbiYosys examples 14.6 (13) 32.9 (14) 214.2 (12; 17 timeouts) Third-party designs 176.5 (12) 16.1 (3) not read (0)
>
> — [arxiv.org/html/2612.05161v2](https://arxiv.org/html/2612.05161v2)

> All measurements below come from local runs on one 16-core Linux host (AMD Ryzen 7 8745HS, 26 GB RAM) pinned to InFormal c6a4235 and svlang 9912654c
>
> — [arxiv.org/html/2612.05161v2](https://arxiv.org/html/2612.05161v2)

</details>
