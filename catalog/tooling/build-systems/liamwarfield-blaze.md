# Blaze (Rust port of Bazel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> LLM-assisted Rust port of Bazel 9.3.2 with no JVM; faster cold starts per its charts, but a full workerd build ran slower than Bazel.

| | |
|---|---|
| **Beats** | Bazel 9.3.2 (Java), whose source it ports file by file and whose binary it is checked against |
| **Claimed result** | README: cold starts "significantly faster", and below 400k targets faster and with less memory than Bazel (charts only). workerd full build (--jobs=10, 9713 total actions): Blaze 1,377 s vs Bazel 1,090 s on a shared machine. Above ~400,000 targets Blaze uses more memory than Bazel |
| **Workload** | Cold starts and cold analysis of generated projects of increasing size (charts); a clean full build of cloudflare/workerd (C++, Rust and V8). |
| **Metric** | time (cold start, analysis, build), peak RSS |
| **OS** | Linux x86-64 |
| **Toolchain** | Rust 1.97 (rust-toolchain.toml) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux x86-64 |
| **Install** | cargo build --release -p blaze (needs an extracted Bazel 9.3.2 install base at build time) |
| **Links** | [repository](https://github.com/liamwarfield/blaze) · [benchmark](https://github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0a55103e2/README.md) |

## Verdict

The README's cold-start, analysis-time and memory wins below 400k targets are shown only as charts. The one full build recorded in text, workerd (9713 actions), took 1,377 s under Blaze against 1,090 s under Bazel on a shared machine, and above about 400,000 targets Blaze uses more memory than Bazel.

**Why tier D:** Speed claims are charts in the README with no figures, machine or method in text; the only textual timing is an incidental note in a porting log.

## Use it when

- Small projects or CI on small VMs where Bazel's JVM server startup and memory dominate
- Experimenting with a Bazel-compatible tool without a JVM

## Skip it when

- Production builds: the port is about 95% complete by the author's estimate
- Very large projects (over about 400,000 targets), where it uses more memory than Bazel
- Long full builds, where the one recorded comparison was slower

## How it is fast

No JVM to start, so cold starts and short-lived invocations skip JVM spin-up and warm-up; Starlark runs on a patched starlark-rust.

## What it costs

- Keeps the full build graph and per-target Starlark heaps resident with 64-bit pointers
- Needs a Bazel install base embedded at build time

## Problems with the evidence

- Speed figures exist only in README chart images, without machine or method
- The workerd build comparison was on a shared machine and is a single data point
- Written largely by LLMs, per the README

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> 2. Below 400k targets, Blaze runs things significantly faster and with less memory    than Bazel.
>
> — [github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0…](https://github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0a55103e2/README.md)

> starts are significantly faster.
>
> — [github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0…](https://github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0a55103e2/README.md)

> As a result, projects with more than    ~400,000 targets use more memory than Bazel.
>
> — [github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0…](https://github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0a55103e2/README.md)

> `clean`, then `build //src/workerd/server:workerd --jobs=10`
>
> — [github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0…](https://github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0a55103e2/docs/workerd.md)

> `Build completed successfully, 9713 total actions` (the oracle's line and counts), 1,377 s on a shared machine (oracle 1,090 s).
>
> — [github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0…](https://github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0a55103e2/docs/workerd.md)

> 1. The port is not complete. I'm at about 95% on this port
>
> — [github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0…](https://github.com/liamwarfield/blaze/blob/aad6e1989607eeb25f7c976c345575a0a55103e2/README.md)

</details>
