# rpi (Rust port of the pi terminal coding agent)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of the pi coding agent that starts about 10x faster than the Node.js original and uses about a seventh of the memory at idle.

| | |
|---|---|
| **Beats** | pi 0.87.1, the upstream TypeScript coding agent, on Node v25.9.0 |
| **Claimed result** | rpi 0.3.6 vs pi 0.87.1, medians of 11 runs: --version 17.5 ms vs 169.5 ms (9.7× faster); cold start to a ready agent 17.7 ms vs 189.5 ms (10.7× faster); RSS at ready 12.0 MiB vs 91.5 MiB (7.6× smaller); install footprint 21.8 MiB vs ~476 MiB including Node (~22×) |
| **Workload** | Spawning each agent with an empty config directory, offline, until it answers a get_state request on its JSONL command channel; no LLM or tool work |
| **Metric** | Start-up wall time (ms), resident memory at ready (MiB), install size |
| **OS** | Windows 11 (build 26200), x86_64 |
| **Toolchain** | rustc 1.97.1 --release (lto = thin, codegen-units = 16); Node v25.9.0 for pi |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-12-10 |
| **Platforms** | Windows, Linux and macOS; MSRV 1.88 |
| **Install** | cargo install rpi-cli |
| **Links** | [repository](https://github.com/bigfish1913/pi-rust) · [benchmark](https://github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72381964222/docs/performance/benchmark-vs-pi.md) |

## Verdict

A documented harness that gives both tools the same isolation, offline mode and readiness endpoint found rpi ready in 17.7 ms vs pi's 189.5 ms (10.7x) with 12.0 vs 91.5 MiB resident, and publishes the raw per-run numbers and the harness bugs it fixed along the way. The authors limit the claim to start-up and idle memory: model latency and tool-loop throughput, which dominate a coding session, are not measured.

**Why tier C:** First-party; public harness (scripts/bench-vs-pi.mjs), raw runs, versions and rustc 1.97.1 stated, but the CPU is not named (only Windows 11 x86_64).

## Use it when

- You launch the agent many times (scripts, CI, editor integrations) and start-up time adds up
- You run many agent instances on a small machine and idle memory matters

## Skip it when

- Interactive sessions where model latency dominates: the speedup covers start-up only
- You rely on pi's npm extension ecosystem, which a port may not cover

## How it is fast

A single native binary has no Node.js runtime to boot and no npm module tree to load; config, session set-up and the built-in tools add nothing measurable over process creation.

## What it costs

- A third-party port that must track upstream pi's features

## Problems with the evidence

- Measured at rpi 0.3.6 (September 2026); the project is now at 2.0.0
- Only start-up and idle memory are measured; the authors warn against reading it as faster agent work
- CPU model not stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Last run: **2026-09-30**, `rpi 0.3.6` vs `pi 0.87.1`. 3 warmup runs discarded, 11 measured runs, medians reported.
>
> — [github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72…](https://github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72381964222/docs/performance/benchmark-vs-pi.md)

> Environment: Windows 11 (build 26200) / x86_64, rustc 1.97.1 `--release`, Node v25.9.0.
>
> — [github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72…](https://github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72381964222/docs/performance/benchmark-vs-pi.md)

> | `--version` | **17.5 ms** | 169.5 ms | **9.7× faster** | | Cold start | **17.7 ms** | 189.5 ms | **10.7× faster** | | RSS at ready | **12.0 MiB** | 91.5 MiB | **7.6× smaller** | | Install footprint | **21.8 MiB** (one binary) | ~385 MiB (npm tree) | **~18×** | | Install footprint incl. runtime | **21.8 MiB** | ~476 MiB (+ ~91 MiB Node) | **~22×** |
>
> — [github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72…](https://github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72381964222/docs/performance/benchmark-vs-pi.md)

> - **LLM latency or tool-loop throughput.** Those depend on the model and network,   not on the runtime.
>
> — [github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72…](https://github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72381964222/docs/performance/benchmark-vs-pi.md)

> - **pi:** `--version` is 169.5 ms; a fully-initialised agent is 189.5 ms. So   ~20 ms is pi's own agent initialisation on top of Node boot; the rest is Node.
>
> — [github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72…](https://github.com/bigfish1913/pi-rust/blob/2bf287ad706af2b8b13dd3472967c72381964222/docs/performance/benchmark-vs-pi.md)

</details>
