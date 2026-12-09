# kern (daemonless rootless container runtime and AI-agent sandbox in Rust; kern-sandbox and kern-pi on npm, kern-sandbox on PyPI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A daemonless rootless container runtime that starts a box in about 3.6-4 ms, 80x faster than docker run but 3.6x faster than rootless runc and level with bubblewrap.

| | |
|---|---|
| **Beats** | docker run --rm and podman run --rm (full engines), rootless runc (the OCI runtime under them) and bubblewrap |
| **Claimed result** | docs/BENCHMARKS.md, one isolated /bin/true (one container / 200 in parallel): kern box --rootfs 2.7 ms / 0.10 s; kern box --image 3.6 ms / 0.12 s; bubblewrap 2.7 ms / 0.15 s; runc rootless 13.2 ms / 0.32 s; podman run --rm 288 ms / 43.6 s; docker run --rm 294 ms / 16.6 s. README: 80x faster than docker run (one), 130x (200 at once), 3.6x faster than rootless runc. Default network adds about 11 ms (14.7 ms against 4.0 ms). |
| **Workload** | Start one container running /bin/true and tear it down, caches warm and image already local; serially and 200 at once. Kern rows without network. |
| **Metric** | wall time per container start, ms (total time / runs, medians of medians) |
| **Hardware** | Intel i7-14700KF |
| **OS** | Linux 7.0.0 (powersave governor) |
| **Toolchain** | kern v0.9.35-77-g1ed9ebd static-pie musl build (parallel --image cell on v0.10.0-2-gdcb1d1a) |
| **Measured** | 2026-09-20 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Linux x86_64 and aarch64; Windows via WSL2; macOS inside a Linux VM; Python and Node SDKs |
| **Install** | install.sh from the repository, or pip install kern-sandbox / npm install kern-sandbox |
| **Links** | [repository](https://github.com/getkern/kern) · [benchmark](https://github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a86/docs/BENCHMARKS.md) |

## Verdict

The measurements are careful, but the headline '80x faster than docker run' and '130x' for 200 in parallel compare a bare runtime with full container engines whose daemon round trip and conmon/containerd stack dominate. Against the like-for-like runtimes the lead is smaller: 3.6x over rootless runc (3.6 vs 13.2 ms, derived from page data) and parity with bubblewrap (2.7 ms each), which the authors call 'inside each other's run-to-run noise'. The kern rows are also with --network none; the default NAT network adds about 11 ms (14.7 ms against 4.0 ms), and 3.6 ms is the fastest of 34 replicas (median 4.05).

**Why tier A:** Exact kern build, hardware (Intel i7-14700KF), kernel, governor and method (replicas of batches, medians of medians) stated, with a public script and a built-in kern bench command; first-party.

## Use it when

- You start many short-lived isolated sandboxes (agent tool calls, untrusted code) and engine overhead dominates
- You want rootless containers without running dockerd

## Skip it when

- You only need namespaces and a bind mount: bubblewrap starts just as fast
- Your containers need networking and long runtimes, where the ~11 ms NAT setup and start cost are irrelevant

## How it is fast

One static binary sets up namespaces, an overlay root, pivot_root, a seccomp allowlist and memory/PID caps directly, with no daemon round trip, containerd or conmon per start; parallel starts are not serialised through a daemon.

## What it costs

- Not a drop-in for every Docker feature despite compose and CLI compatibility layers

## Problems with the evidence

- Headline ratios compare against full engines, not the OCI runtime underneath
- Kern figures use --network none; 3.6 ms is the best of 34 replicas (median 4.05 ms)
- First runs are dominated by the registry pull (about 11 s for alpine:3.19)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> One isolated `/bin/true`, on kern **v0.9.35-77-g1ed9ebd** built exactly as it ships (static-pie musl), measured on 2026-09-20: Intel i7-14700KF, Linux 7.0.0, `powersave` governor, free scheduler.
>
> — [github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a…](https://github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a86/docs/BENCHMARKS.md)

> | **kern** `box --rootfs` | **2.7 ms** | **0.10 s** | namespaces, overlay, `pivot_root`, seccomp allowlist, memory and PID cap | | **kern** `box --image` | **3.6 ms** | **0.12 s** | the same, plus unpacking an OCI image into the overlay | | bubblewrap | 2.7 ms | 0.15 s | namespaces, bind mount, no seccomp and no cgroup cap | | runc, rootless | 13.2 ms | 0.32 s | OCI runtime, normally driven by an …
>
> — [github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a…](https://github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a86/docs/BENCHMARKS.md)

> a box now gets a NAT of its own by default, and that adds about 11 ms to a start (14.7 ms against 4.0 ms).
>
> — [github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a…](https://github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a86/docs/BENCHMARKS.md)

> It is the fastest of 34 replicas taken that day; their median is 4.05 ms and the slowest 4.31.
>
> — [github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a…](https://github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a86/docs/BENCHMARKS.md)

> kern and bubblewrap are inside each other's run-to-run noise
>
> — [github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a…](https://github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a86/docs/BENCHMARKS.md)

> | one container, against `docker run --rm` | **80x faster** | | 200 at once, against `docker run --rm` | **130x faster** | | one container, against rootless `runc` | **3.6x faster** |
>
> — [github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a…](https://github.com/getkern/kern/blob/f415fb09c213920282096cdb92a3e1fd82212a86/README.md)

</details>
