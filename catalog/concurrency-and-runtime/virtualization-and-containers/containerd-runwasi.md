# runwasi (containerd shims for Wasm workloads)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> containerd shims that run Wasm modules in-process; ran 1,000 hello-world tasks at 3.9x the rate of runc containers running wasmtime, in one first-party run.

| | |
|---|---|
| **Beats** | runc under containerd running the same hello-world Wasm module in a distroless container image that holds the wasmtime CLI |
| **Claimed result** | runwasi stress test, 1000 tasks each: runwasi wasmtime shim 3s 31ms (329.85 tasks/s) vs runc distroless wasmtime 11s 795ms (84.78 tasks/s), 3.9x the throughput (derived from page data) |
| **Workload** | runwasi's stress-test tool driving containerd to create, start and wait for 1,000 tasks of a hello-world WASI module (a parsed .wat file), once through the containerd-shim-wasmtime shim and once through the runc shim with a FROM scratch image containing a musl-built wasmtime CLI and the module. The number of concurrent tasks is not stated (the tool's default is 1). |
| **Metric** | task throughput (tasks per second) |
| **Toolchain** | wasmtime-cli installed with cargo install --target x86_64-unknown-linux-musl --profile fastest-runtime for the baseline image; shim, containerd and runc versions not stated |
| **Measured** | 2025-02 |
| **Last commit** | 2026-06-12 |
| **Platforms** | Linux (containerd); shims for Wasmtime, WasmEdge, Wasmer and WAMR |
| **Install** | Build or download a shim (for example containerd-shim-wasmtime-v1), put it on containerd's PATH and select it with a RuntimeClass or ctr --runtime io.containerd.wasmtime.v1; cargo add containerd-shim-wasm to write a shim for another Wasm runtime |
| **Links** | [repository](https://github.com/containerd/runwasi) · [documentation](https://docs.rs/containerd-shim-wasm) · [benchmark](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/docs/src/benchmarks.md) |

## Verdict

runwasi's docs show its Wasmtime shim finishing 1,000 hello-world tasks at 3.9x the rate of runc containers running the wasmtime CLI (derived from page data). That is one first-party run, from February 2025, with no hardware, concurrency setting or versions given, and a module that does almost nothing, so it measures per-task container overhead rather than how fast Wasm code runs. Nobody has published a check.

**Why tier C:** First-party documentation with the baseline's Dockerfile and the stress-test tool in the repository, but no hardware, OS, versions, parallelism or command line for the run, and a single result per side.

## Use it when

- You schedule many short-lived Wasm tasks through containerd or Kubernetes, where per-task startup overhead dominates
- You want Wasm workloads managed by the same containerd and CRI tooling as your containers, without wrapping a Wasm CLI in a Linux image

## Skip it when

- Your workloads are long-running services, where a few milliseconds of start-up per task disappear; the benchmark says nothing about how fast Wasm code runs
- You need the full Linux container ABI: Wasm modules see only WASI, not arbitrary syscalls or native binaries

## How it is fast

A runc task starts a container whose process is a separate wasmtime executable, which must load and compile the module before running it. A runwasi shim embeds the Wasm runtime in the shim itself: it still isolates the task with namespaces and cgroups through youki's libcontainer crate, but runs the module with the embedded engine, and can precompile modules and cache the compiled artifact in containerd's content store so later tasks skip compilation. For a module that does nothing, the per-task container and process setup is nearly the whole cost, which is where the gap comes from.

## What it costs

- Workloads must be compiled to WebAssembly and target WASI, with its narrower system interface
- Each Wasm runtime needs its own shim binary installed on every node and selected through a RuntimeClass
- Isolation still relies on Linux namespaces and cgroups (through libcontainer) plus the Wasm sandbox, not a VM boundary

## Problems with the evidence

- A single first-party run from February 2025 (the table has not changed since) with no hardware, OS or software versions, and no statement of how many tasks ran at once
- The workload is a hello-world module, so the result is per-task lifecycle overhead, not Wasm execution speed
- The baseline is a wasmtime CLI inside a runc container; whether the CLI's compilation cache was enabled, and whether the shim used precompiled modules, is not stated
- runwasi's daily benchmark site tracks runwasi's own shims against each other, not against runc

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> We built a distroless container image with `wasmtime` runtime installed. Then we run stress-test for `wasmtime` shim and the distroless container for the same workload. The result is shown below.
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/docs/src/benchmarks.md)

> | runwasi wasmtime | 1000 | 3s 31ms 663us 672ns | 329.85 tasks/s | | runc distroless wasmtime | 1000 | 11s 795ms 27us 285ns | 84.78 tasks/s |
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/docs/src/benchmarks.md)

> It allows us to deploy a large number of Wasm-based tasks to evaluate task throughput (number of tasks finished per second) under high-density environments.
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/docs/src/benchmarks.md)

> cargo install \     --target='x86_64-unknown-linux-musl' \     --profile='fastest-runtime' \
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/docs/src/benchmarks.md)

> RUN wasm-tools parse </hello.wat >/hello.wasm
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/docs/src/benchmarks.md)

> #[arg(short, long, default_value("1"))]     /// Number of tasks to create and start concurrently [0 = no limit]     parallel: usize,
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/crates/stress-test/src/main.rs)

> If the runtime supports pre-compilation the images will be precompiled and cached using the containerd content store.
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/docs/src/oci-decision-flow.md)

> libcontainer = { workspace = true, features = [
>
> — [github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a4…](https://github.com/containerd/runwasi/blob/f1401719a3e981956ced9cd685abb2a49190bd1c/crates/containerd-shim-wasm/Cargo.toml)

</details>
