# ramu_rs (Rust re-implementation of the Ramulator DRAM simulator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Early Rust port of the Ramulator DRAM simulator that its author timed at 13 s against Ramulator's 156 s on one DDR4 read trace.

| | |
|---|---|
| **Beats** | Ramulator (CMU SAFARI, C++), with the same DDR4 configuration, FCFS scheduler and no refresh |
| **Claimed result** | "12x faster than Ramulator": a 4000k-request real-application read trace took 13s with ramu_rs and 156s with Ramulator (same config: DDR4, FCFS scheduler, no refreshing) |
| **Workload** | Simulating a 4000k-instruction real-application read trace on a DDR4 memory system with an FCFS scheduler and refresh disabled |
| **Metric** | simulation time (s) |
| **Measured** | 2022-09 |
| **Last commit** | 2025-05-05 |
| **Platforms** | Any Rust target; C++ bindings in the repository |
| **Install** | cargo add ramu_rs |
| **Links** | [repository](https://github.com/shenjiangqiu/ramu_rs) · [documentation](https://docs.rs/ramu_rs) · [benchmark](https://static.crates.io/readmes/ramu_rs/ramu_rs-0.1.1.html) |

## Verdict

The 12x (13 s vs 156 s) is a single first-party run on an unnamed machine with no Ramulator build flags, and ramu_rs implements only a small subset of Ramulator (DDR4, FCFS, no refresh, no FR-FCFS or HBM), so the comparison cannot be generalised; the claim survives only in the 0.1.1 crate README from September 2022, and the repository README no longer makes it.

**Why tier C:** First-party; the trace, machine, compiler and Ramulator build settings are not given, and only one timing per side is reported.

## Use it when

- You need a cycle-level DDR4 FCFS memory model inside a Rust simulator and can validate it against Ramulator yourself

## Skip it when

- You need refresh, FR-FCFS scheduling, HBM or other DRAM standards, which it does not support
- You need a maintained simulator; Ramulator 2.0 is the current C++ reference

## How it is fast

Not explained by the author; a narrow port (one DRAM standard, one scheduler, no refresh) that skips the generic machinery of Ramulator's templated C++ model.

## What it costs

- Very limited feature set compared with Ramulator
- Early-stage code, per its own README

## Problems with the evidence

- One run per side with no hardware, compiler or Ramulator build settings
- Only a small subset of Ramulator's features is implemented, so the comparison covers one configuration
- The claim appears only in the 0.1.1 crates.io README; the repository README is now a bare title

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> a little faster: 12x faster than Ramulator,running a 4000k real-application read instructions, this crate costs 13s, and the Ramulator costs 156s (same config:DDR4, FCFS scheduler, No refreshing)
>
> — [static.crates.io/readmes/ramu_rs/ramu_rs-0.1.1.html](https://static.crates.io/readmes/ramu_rs/ramu_rs-0.1.1.html)

> currently it only support DDR4, FCFS scheduler,( no refreshing, no FRFCFS, no HBM...)
>
> — [static.crates.io/readmes/ramu_rs/ramu_rs-0.1.1.html](https://static.crates.io/readmes/ramu_rs/ramu_rs-0.1.1.html)

</details>
