# youki (OCI container runtime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust OCI runtime that halves runc's create-to-delete time in its own README, but only edged runc by about 6% through containerd in an independent test.

| | |
|---|---|
| **Beats** | runc, the default OCI runtime under Docker and containerd: runc 1.1.7 called directly in youki's README benchmark, runc 1.1.13 under containerd 1.7.18 and nerdctl in the independent run; crun (C) is measured alongside in both |
| **Claimed result** | youki README, create + start + delete of one container with hyperfine: youki 0.3.3 111.5 ms ± 11.6 ms, runc 1.1.7 224.6 ms ± 12.0 ms (200% of youki's time), crun 1.15 47.3 ms ± 2.8 ms (42%), so youki is 2.0x faster than runc and crun 2.4x faster than youki (derived from page data). Henrik Gerdes, 1000 serial busybox /usr/bin/true containers through nerdctl and containerd: mean 0.32s for youki 0.3.3, 0.34s for runc 1.1.13 and 0.28s for crun 1.15; total 354s, 362s and 306s; 36 errors for youki (3.6%) against 1 for runc and 0 for crun. youki is 1.06x faster than runc on the mean and 1.02x on total time, while crun is 1.14x faster than youki (derived from page data) |
| **Workload** | README: hyperfine with caches dropped before each run, 10 warm-ups and at least 100 runs of youki create, start and delete -f on the tutorial bundle, run as root. Gerdes: 1,000 serial container runs of busybox executing /usr/bin/true, created through nerdctl so containerd's overhead is included, timed with time after a short warm-up; image cached. |
| **Metric** | container create-to-delete time |
| **Hardware** | README: x86_64 machine with 16 cores and 64 GB (CPU not stated). Gerdes: Hetzner Cloud CCX33 dedicated-vCPU VM, 8 vCPU and 32 GB, repeated on a second instance |
| **OS** | README: Ubuntu 22.04.4 LTS, kernel 6.5.0-35-generic, cgroup v2. Gerdes: Debian 12, kernel 6.1.0-21-amd64 |
| **Toolchain** | Release binaries: youki 0.3.3 (commit 4f3c8307), runc 1.1.7 and 1.1.13, crun 1.15, containerd 1.7.18; rustc version not stated |
| **Measured** | 2024-07-01 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux only, and its docs say it expects systemd as the host init system; static musl release binaries for x86_64 and aarch64; libseccomp for seccomp support |
| **Install** | Download a release binary (or build with just build) and register it as a runtime in Docker, containerd or Podman; the container logic is also a library, cargo add libcontainer |
| **Links** | [repository](https://github.com/youki-dev/youki) · [documentation](https://youki-dev.github.io/youki/) · [benchmark](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/) |

## Verdict

youki's README shows it creating, starting and deleting a container in half runc's time, but that is one run of youki 0.3.3 against runc 1.1.7 calling the runtimes directly. An independent test a week later, with the same youki version through containerd, put youki only about 6% ahead of runc on the mean, with 36 failed starts out of 1,000, and crun was faster than youki in both (derived from page data).

**Why tier B:** The 2x figure is first-party: the hyperfine command and the machine's youki info output are in the README, but the runc and crun invocations are not shown. Henrik Gerdes's run is independent of all three projects and states versions, the cloud VM type, kernel and method; his raw output is in a gist, not a benchmark repository.

## Use it when

- You want a memory-safe OCI runtime in place of runc and can tolerate a younger project
- You start containers by calling the OCI runtime directly, where the README measured the 2x gap over runc
- You want to embed container creation in a Rust program: the libcontainer crate is what runwasi's Wasm shims build on

## Skip it when

- Start-up speed is the goal: crun was faster than youki in both published runs, 2.4x in youki's own README (derived from page data)
- Containers are started through containerd or CRI-O, where the independent test found about 6% between youki and runc (derived from page data)
- You need production reliability today on the version measured: youki 0.3.3 failed 3.6% of starts in the independent run

## How it is fast

runc is written in Go, whose multithreaded runtime cannot simply fork into new namespaces, so runc re-executes itself and does the namespace setup in a C helper before the Go runtime starts. youki makes the clone, namespace and mount system calls directly from Rust, with no garbage-collected runtime to start or work around, which shortens the create step. crun does the same from C with an even smaller binary and stays faster. Through containerd most of the per-container time is spent in containerd, snapshots and the shim, so the runtime's own saving shrinks to a few percent.

## What it costs

- Younger than runc, with fewer production deployments; the independent run hit a 3.6% error rate
- Linux only, and its docs say it currently expects a systemd host
- Optional Wasm support needs a custom build with a Wasm runtime feature enabled

## Problems with the evidence

- Both measurements are of youki 0.3.3 from mid-2024; youki is now at 0.8.0 and nobody has published newer numbers against runc
- The README shows only youki's hyperfine command; how runc and crun were invoked is not stated, and the Range column has a typo (± where … was meant)
- Gerdes calls his test not scientific; it runs containers serially and could not separate memory use between runtimes
- Each published run is a single machine; the README's machine CPU is not stated

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> youki has the potential to be faster and use less memory than runc, and therefore work in environments with tight memory usage requirements. Here is a simple benchmark of a container from creation to deletion.
>
> — [github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6…](https://github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6eb116/README.md)

> | youki     | 111.5 ms ± 11.6 ms  | 84.0 ms ± 142.5 ms   | 100% | 0.3.3 |   | runc     | 224.6 ms ± 12.0 ms  | 190.5 ms ± 255.4 ms   | 200% | 1.1.7 |   | crun     | 47.3 ms ± 2.8 ms  | 42.4 ms ± 56.2 ms   | 42% | 1.15 |
>
> — [github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6…](https://github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6eb116/README.md)

> hyperfine --prepare 'sudo sync; echo 3 | sudo tee /proc/sys/vm/drop_caches' --warmup 10 --min-runs 100 'sudo ./youki create -b tutorial a && sudo ./youki start a && sudo ./youki delete -f a'
>
> — [github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6…](https://github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6eb116/README.md)

> Kernel-Release    6.5.0-35-generic
>
> — [github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6…](https://github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6eb116/README.md)

> Operating System  Ubuntu 22.04.4 LTS     Cores             16     Total Memory      63870
>
> — [github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6…](https://github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6eb116/README.md)

> However, the container runtime requires the use of system calls, which requires a bit of special handling when implemented in Go. This is tricky (e.g. _namespaces(7)_, _fork(2)_); with Rust too, but it's not that tricky.
>
> — [github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6…](https://github.com/youki-dev/youki/blob/2e3d5649b2265d711db62b027122c6a79b6eb116/README.md)

> OCI Mean Min Max Errors Total Time Min Mem crun 0.28s 0.13s 0.41s 0 306s 160kb runc 0.34s 0.16s 0.44s 1 362s 8mb runsc 0.62s 0.44s 1.64s 0 642s 32mb youki 0.32s 0.16s 0.46s 36 354s 2mb
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

> My benchmark script uses the time tool to measure execution time and calculates min, max and mean for 1000 container creations for the busybox image running /usr/bin/true . I use nerdctl to create containers rather than calling the OCI implementation directly, since it mimics a more realistic use of an CRI.
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

> Surprisingly, the quiet new youki implementation is right up there head to head with runc when it comes to pure performance. Unfortunately, youki didn’t perform as consistent and errored out quite some times. I reported the error to the authors and hope it will be fixed soon, despite its good performance an error rate of 3.6% is not acceptable in a production environment.
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

> containerd version 1.7.18
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

> youki version 0.3.3
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

> runc version 1.1.13
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

> Disclaimer: This is NOT a scientific benchmark.
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

> Published: 01/07/2024
>
> — [henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/](https://henrikgerdes.me/blog/2024-07-kubernetes-cri-bench/)

</details>
