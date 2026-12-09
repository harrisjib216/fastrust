# Flowcat

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [AI agent frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust runtime for real-time voice agents, modelled on pipecat; far lower framework overhead and more calls per box, not lower conversational latency.

| | |
|---|---|
| **Beats** | pipecat (Python voice-agent framework) in its multiprocess deployment: 12 worker processes with SO_REUSEPORT on the same box |
| **Claimed result** | p99 round-trip, Flowcat (1 process) vs pipecat (12 workers): 250 calls 0.59 ms vs 51 ms; 500 calls 0.51 ms vs 843 ms (~1,650× lower); 1000 calls 0.47 ms vs 5,673 ms with pipecat at 77% throughput; 2000 calls 0.61 ms vs pipecat failing at 41% throughput. Per-frame routing ~0.20 µs vs ~106 µs (~525×); RAM per idle session ~19.6 KB vs up to ~1 MB. The author's blog puts the realistic end-to-end density win at single- to low-double-digit x, not 525x |
| **Workload** | Full-duplex μ-law audio echo over WebSocket, 50 frames/s per call, 10 s per data point, driven by the same Rust load generator; no STT, LLM or TTS providers in the loop |
| **Metric** | p99 round-trip latency (ms) and share of frames delivered, per number of concurrent calls |
| **Hardware** | Azure Standard_FX16mds_v2 (16 vCPU): 12 cores for the system under test, 4 pinned to the load generator |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | Docker image built FROM rust:1-bookworm (Rust version not pinned); pipecat with uvloop on python:3.12-slim |
| **Measured** | 2026-05-31 |
| **Last commit** | 2026-10-04 |
| **Platforms** | Linux servers; phone (SIP/telephony) and WebRTC transports; one self-contained binary |
| **Install** | Not on crates.io: build the Cargo workspace from git, or run flowcat-server with a YAML/JSON agent config |
| **Links** | [repository](https://github.com/AreevAI/flowcat) · [documentation](https://areevai.github.io/flowcat/) · [benchmark](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/bench/RESULTS.md) |

## Verdict

For what it measures, runtime overhead and calls per box, the claim holds on a reproducible kit. Flowcat's p99 stays at or below 0.61 ms from 10 to 2,000 calls in one process. pipecat with 12 workers reaches 843 ms at 500 calls and fails at 2,000. The README and the author's blog both say this is framework overhead, not the latency a caller hears, and the blog puts the realistic end-to-end density gain at single- to low-double-digit x, not the headline 525x or 1,650x.

**Why tier C:** First-party. Hardware, load shape and dates are stated, and a docker compose kit reproduces the run, but the Rust version is not pinned (rust:1 image) and the workload is an echo pipeline without STT, LLM or TTS.

## Use it when

- You run many concurrent voice calls per machine and pipecat's per-process GIL and GC tail limit density
- You want a single self-hosted binary for a voice-agent pipeline

## Skip it when

- End-to-end conversational latency is your problem: it is dominated by STT, LLM and TTS providers, which Flowcat does not change
- You depend on pipecat's Python ecosystem of processors and integrations

## How it is fast

Each call's pipeline runs as a handful of Tokio tasks in one multi-threaded process, so there is no GIL, no garbage-collection pause and no need to shard calls across worker processes. Frames are routed between processors in about 0.2 µs, and an idle session costs about 20 KB.

## What it costs

- Pipelines are written in Rust or a YAML/JSON graph, not in Python
- Young project (0.1.x)

## Problems with the evidence

- Echo benchmark: it measures framework and transport overhead only
- The headline ratios (~1,650x, ~525x) compare sub-millisecond overheads; the author's blog says the realistic end-to-end density win is single- to low-double-digit x
- One cloud machine, run by the authors; the Rust toolchain version is not pinned in the kit

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> A like-for-like benchmark on a single Azure `Standard_FX16mds_v2` box (16 vCPU):
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> one Flowcat process (12 cores) vs pipecat in its **real multiprocess deployment** (12 workers, `SO_REUSEPORT`, one per core — Python given every advantage).
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> Read the sub-millisecond figures below as framework/transport overhead — capacity and reliability headroom — not as the latency a caller hears.
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> | 250 | **0.59 ms** p99 | 51 ms p99 |
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> | 500 | **0.51 ms** p99 | 843 ms p99 |
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> | 1000 | **0.47 ms** p99 | 5,673 ms p99 · 77% throughput |
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> | 2000 | **0.61 ms** p99 | failing · 41% throughput (982 conns refused) |
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> | Tail at 500 calls (matched load) | **0.51 ms** | 843 ms | **~1,650× lower** |
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> | Per-frame routing (framework floor) | **~0.20 µs** | ~106 µs | ~525× |
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> | RAM per idle session | **~19.6 KB** | ≤ ~1 MB | ~50× tighter |
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/README.md)

> ## Azure VM run — AUTHORITATIVE (2026-05-31)
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/bench/RESULTS.md)

> Hardware: Azure **`Standard_FX16mds_v2`** (16 vCPU, compute-optimized), Ubuntu 24.04, one box.
>
> — [github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e…](https://github.com/AreevAI/flowcat/blob/9eb2999c3325859d0b9afd233b97f22774e577df/bench/RESULTS.md)

> That 0.6 ms is runtime/framework overhead, not end-to-end conversational latency.
>
> — [dev.to/iam_suriyan_b9078a5b3a553/building-a-real-time-voice-agent-r…](https://dev.to/iam_suriyan_b9078a5b3a553/building-a-real-time-voice-agent-runtime-in-rust-no-gil-one-binary-2000-calls-a-box-12ko)

> The realistic end-to-end density win is single- to low-double-digit x, not 525x.
>
> — [dev.to/iam_suriyan_b9078a5b3a553/building-a-real-time-voice-agent-r…](https://dev.to/iam_suriyan_b9078a5b3a553/building-a-real-time-voice-agent-runtime-in-rust-no-gil-one-binary-2000-calls-a-box-12ko)

</details>
