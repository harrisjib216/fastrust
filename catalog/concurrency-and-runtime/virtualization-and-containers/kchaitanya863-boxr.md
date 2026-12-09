# boxr (daemonless OCI container engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust OCI container engine with a Podman-compatible CLI; starts a trivial container in 134 ms vs Podman's 217 ms in one outside test.

| | |
|---|---|
| **Beats** | Podman 4.9.3 with crun 1.14.1 (Ubuntu packages), running rootful |
| **Claimed result** | Start a cached alpine container and run true, warm (n=20): boxr 0.1.44 median 134 ms (mean 150, p95 207) vs Podman 4.9.3 median 217 ms (mean 225, p95 288), ~38% faster; cold first five runs 128 ms vs 212 ms. boxr's default pasta networking adds roughly +45 ms |
| **Workload** | boxr run --rootless --rm --network none library/alpine:latest true against podman run --rm --network none of the same image digest, five cold then 20 warm runs each, alternating engines, wall-clock time around the full CLI invocation |
| **Metric** | container start-to-exit wall time (ms) |
| **Hardware** | 2 vCPU AMD EPYC 9D64 VM, 7.7 GiB RAM |
| **OS** | Ubuntu 24.04.5, kernel 7.0.0-38 |
| **Toolchain** | Prebuilt boxr v0.1.44 Linux x86_64 release binary |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-03 |
| **Platforms** | Linux (rootless via user namespaces, cgroups v2) |
| **Install** | Release binaries from GitHub |
| **Links** | [repository](https://github.com/kchaitanya863/boxr) · [benchmark](https://dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-startup-here-are-the-honest-numbers-4ikc) |

## Verdict

An outside benchmark found boxr starting a cached alpine container in 134 ms median against Podman's 217 ms (about 38% faster), with distributions that barely overlap. It is one VM, the trivial command true, networking disabled on both (boxr's default networking adds about 45 ms), and Podman ran rootful with storage and cgroup workarounds, so it measures CLI and setup overhead only.

**Why tier B:** Independent of the boxr authors, with environment, versions, commands and caveats stated; the timing script is described but not published, and n=20 on one VM.

## Use it when

- Many short-lived containers: CI steps, --rm helper containers in scripts, tight local restart loops

## Skip it when

- Long-running services, where 80 ms at start-up is noise
- Production use that needs Podman's maturity: boxr is in beta

## How it is fast

One Rust binary goes from CLI to runtime directly, without Podman's Go CLI, conmon and crun process chain and its per-invocation configuration plumbing, and uses hardlink copy-on-write trees over OverlayFS for container root filesystems.

## What it costs

- Beta software reimplementing a large surface (images, networks, compose, pods)

## Problems with the evidence

- Podman ran rootful (the VM could not use unprivileged user namespaces) while boxr ran in rootless mode
- Networking disabled on both; boxr's default pasta networking costs about +45 ms
- Podman needed storage on tmpfs and the cgroupfs manager in that environment
- boxr did not normalise the docker.io/ prefix, so the cache only hit with the library/alpine spelling
- One VM, one image, the command true

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> median mean min max p95 boxr 0.1.44 134 ms 150 ms 107 ms 262 ms 207 ms podman 4.9.3 217 ms 225 ms 181 ms 310 ms 288 ms
>
> — [dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-sta…](https://dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-startup-here-are-the-honest-numbers-4ikc)

> boxr was ~38% faster on median startup.
>
> — [dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-sta…](https://dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-startup-here-are-the-honest-numbers-4ikc)

> Cold runs (first 5 invocations, image already pulled): boxr median 128 ms, podman median 212 ms
>
> — [dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-sta…](https://dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-startup-here-are-the-honest-numbers-4ikc)

> Environment: 2 vCPU (AMD EPYC 9D64), 7.7 GiB RAM, Ubuntu 24.04.5, kernel 7.0.0-38-generic. boxr was the prebuilt v0.1.44 Linux x86_64 release binary (checksum-verified). Podman came from Ubuntu's packages with crun 1.14.1.
>
> — [dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-sta…](https://dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-startup-here-are-the-honest-numbers-4ikc)

> its default auto mode sets up pasta networking and I measured that at roughly +45 ms.
>
> — [dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-sta…](https://dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-startup-here-are-the-honest-numbers-4ikc)

> So both engines ran as root. boxr ran in its --rootless mode; podman ran rootful, without a container user namespace.
>
> — [dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-sta…](https://dev.to/ryo_tanaka_dev/i-benchmarked-boxr-vs-podman-on-container-startup-here-are-the-honest-numbers-4ikc)

> > **Note**: `boxr` is currently in **Beta**.
>
> — [github.com/kchaitanya863/boxr/blob/ae6543c396a37b0d5140e8a354f57e57…](https://github.com/kchaitanya863/boxr/blob/ae6543c396a37b0d5140e8a354f57e577287f6fe/README.md)

</details>
