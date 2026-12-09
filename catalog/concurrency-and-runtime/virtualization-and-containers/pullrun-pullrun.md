# Pullrun (OCI image runner for containers, Firecracker and Apple Silicon microVMs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Ships with Rust · `Rust` · `Apache-2.0` · 🟢 active

> Rust runtime that runs OCI images as containers or microVMs; its 2x-faster-than-Docker table is not backed by the committed benchmark script.

| | |
|---|---|
| **Beats** | Docker Desktop 4.27 (dockerd with runc) |
| **Claimed result** | First alpine:3.18 pull 968 ms vs ~2 s; container run latency ~400 ms vs ~800 ms; idle daemon RSS 24.6 MiB vs ~90 MiB |
| **Workload** | Pulling alpine:3.18 with a cold cache and running a trivial command in it |
| **Metric** | latency (ms) and idle daemon RSS |
| **Hardware** | Apple M3 (as stated) |
| **OS** | "macOS 16" (as stated; no such release) |
| **Last commit** | 2026-12-06 |
| **Platforms** | macOS on Apple Silicon, Linux x86_64 and arm64, Windows via WSL2 |
| **Install** | brew tap pullrun/tap && brew install pullrun |
| **Links** | [repository](https://github.com/pullrun/pullrun) · [documentation](https://github.com/pullrun/pullrun#readme) · [benchmark](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/README.md) |

## Verdict

The README's 'By the Numbers' table puts Pullrun's first alpine:3.18 pull at 968 ms against Docker's ~2 s and run latency at ~400 ms against ~800 ms, and says the numbers come from hyperfine with at least 10 iterations, mean and stddev reported, reproducible with hack/bench.sh. The committed script only ever times pullrun commands, never Docker; it times the pull once (--runs 1); no stddev appears in the table; and the stated platform, 'Apple M3 (macOS 16)', names a macOS version that was never released. The Docker figures are approximate and have no traceable measurement, so the 2x claim is unsupported.

**Why tier D:** First-party table with rounded Docker figures; the published script cannot produce the comparison and the stated methodology and platform do not match it.

## Use it when

- You want to boot OCI images as Firecracker or Apple Virtualization microVMs for agent sandboxes from one CLI, and will measure start-up on your own hardware

## Skip it when

- You are choosing it for the published speedup over Docker: the Docker side was not measured by the published harness

## How it is fast

Image layers go into an rkyv-serialized, content-addressed store and are memory-mapped directly instead of being untarred onto overlayfs, and no central daemon is required.

## What it costs

- A young project; Docker's ecosystem (Compose, BuildKit) is not replicated

## Problems with the evidence

- hack/bench.sh benchmarks only pullrun; Docker numbers are rounded (~2 s, ~800 ms) with no source
- The pull timing in the script is a single run, contrary to the README's '≥10 iterations'
- Docker Desktop 4.27 dates from early 2024
- The stated OS, macOS 16, does not exist

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | First `alpine:3.18` pull | **968 ms** | ~2 s | | Container run latency | **~400 ms** | ~800 ms |
>
> — [github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2…](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/README.md)

> | Idle daemon RSS | **24.6 MiB** | ~90 MiB |
>
> — [github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2…](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/README.md)

> Benchmarks: single-node, cold cache, `alpine:3.18` on Apple M3 (macOS 16) for Pullrun vs Docker Desktop 4.27.
>
> — [github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2…](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/README.md)

> Benchmarked with [`hyperfine`](https://github.com/sharkdp/hyperfine) (≥10 iterations, mean ± stddev reported). The benchmark script lives at `hack/bench.sh` — run it yourself to reproduce the numbers.
>
> — [github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2…](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/README.md)

> hyperfine --warmup 0 --runs 1
>
> — [github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2…](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/hack/bench.sh)

> "pullrun run $IMAGE --backend $BACKEND --cmd echo --cmd done >/dev/null 2>&1"
>
> — [github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2…](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/hack/bench.sh)

> OCI layers are stored once, deduplicated by content hash, and `mmap()`'d directly — no tar extraction, no overlayfs
>
> — [github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2…](https://github.com/pullrun/pullrun/blob/a7406348527b62b24d7c45a0d98a0970ac2be5aa/README.md)

</details>
