# Regorus (Rego policy engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Authorization policy engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT AND Apache-2.0 AND BSD-3-Clause` · 🟢 active

> Microsoft's embeddable Rego interpreter; about 10x faster than the OPA CLI on a one-shot policy evaluation, and 1.35x-2.15x Cedar on Cedar's own benchmarks via its bytecode VM.

| | |
|---|---|
| **Beats** | Open Policy Agent (OPA, Go) evaluating the same Rego bundle from its CLI; separately the Cedar Rust engine on the Cedar paper's GDrive, GitHub and TinyTodo benchmarks |
| **Claimed result** | ACI policy, hyperfine mean per CLI run: regorus eval 4.6 ms ± 0.2 ms vs opa eval 45.2 ms ± 0.6 ms (about 9.8x, derived from page data). Cedar benchmarks, median authorization speedup of Regorus RVM over Cedar: 5-50 entities per type GDrive 2.15x, GitHub 2.02x, TinyTodo 1.86x; 100-500 entities 1.97x, 1.65x, 1.35x |
| **Workload** | Evaluate Azure Confidential Containers (ACI) Rego policies for one input from the command line; and steady-state authorization requests on the Cedar paper's GDrive, GitHub and TinyTodo models, 200 datastores with 500 requests each |
| **Metric** | mean wall time per CLI invocation; median authorization latency |
| **Hardware** | Cedar comparison: virtualized AMD Ryzen 9 8945HX, Linux; OPA comparison: not stated |
| **OS** | Linux (Cedar comparison) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target, including no_std and WebAssembly; bindings for C, C#, Go, Java, JavaScript and Python |
| **Install** | cargo add regorus |
| **Links** | [repository](https://github.com/microsoft/regorus) · [documentation](https://docs.rs/regorus) · [benchmark](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md) |

## Verdict

The OPA comparison is two hyperfine runs of whole CLI invocations (4.6 ms against 45.2 ms, about 10x), from December 2023 with no versions or hardware, so it mixes process start-up and bundle loading with evaluation. The Cedar comparison is careful (pinned revisions, 3.6 million matched decisions, reproduction repository) and shows 1.35x to 2.15x faster median authorization, but it uses Regorus's new RVM bytecode VM with setup excluded and Rego policies the Regorus team optimized, which the README says is not a direct RVM-versus-OPA comparison (derived from page data).

**Why tier C:** First-party. The Cedar numbers name hardware and pinned revisions and link a reproduction repository; the OPA numbers give only a command line.

## Use it when

- You embed Rego policy evaluation in a Rust, C or WebAssembly host and want no Go runtime
- Policies are evaluated many times and can be compiled to RVM once

## Skip it when

- You need OPA's full built-in library, bundles and management APIs; Regorus implements a subset
- Your benchmark is a long-running OPA server, which the CLI comparison does not measure

## How it is fast

Regorus is a small interpreter with no Go runtime to start, which dominates one-shot CLI evaluations. For repeated decisions its RVM compiles policies to bytecode ahead of time, so per-request work is a VM run over prepared data.

## What it costs

- RVM is a separate execution mode with its own compile step
- Not every OPA built-in or extension is available

## Problems with the evidence

- The OPA figure times whole CLI processes, so start-up and bundle loading are included; no OPA or Regorus version and no hardware are given, and it dates from December 2023
- The Cedar comparison uses RVM with setup excluded and Rego rewritten by the Regorus team to precompute permissions; the README says it is not a reproduction of the paper or an RVM-versus-OPA comparison
- Measured on a virtualized machine

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Benchmark 1: regorus eval -b tests/aci -d tests/aci/data.json -i tests/aci/input.json data.framework.mount_overlay=x   Time (mean ± σ):       4.6 ms ±   0.2 ms    [User: 4.1 ms, System: 0.4 ms]
>
> — [github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23…](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md)

> Benchmark 1: opa eval -b tests/aci -d tests/aci/data.json -i tests/aci/input.json data.framework.mount_overlay=x   Time (mean ± σ):      45.2 ms ±   0.6 ms    [User: 68.8 ms, System: 5.1 ms]
>
> — [github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23…](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md)

> **Regorus RVM achieved 1.35-2.15x faster median authorization than Cedar**
>
> — [github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23…](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md)

> | 5-50 | 2.15x | 2.02x | 1.86x | | 100-500 | 1.97x | 1.65x | 1.35x |
>
> — [github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23…](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md)

> **Setup costs are excluded**: policies and data are prepared before timing, including RVM compilation, loading, and warm-up.
>
> — [github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23…](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md)

> These are optimized steady-state measurements on different hardware, not an exact reproduction of the paper or a direct RVM-versus-OPA comparison.
>
> — [github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23…](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md)

> on a virtualized AMD Ryzen 9 8945HX Linux system.
>
> — [github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23…](https://github.com/microsoft/regorus/blob/d55cb5df6af6cca59b8ab2f989ba12d23710dce4/README.md)

</details>
